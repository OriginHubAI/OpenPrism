# OpenPrism `transferAgent` 详细架构分析

## 1. `transferAgent` 是什么

`transferAgent` 是 OpenPrism 里负责“模板迁移/论文迁移”的后端工作流子系统。它不是单个函数，也不是单次 LLM 调用，而是一个基于 LangGraph 的状态机 Agent。

它要解决的问题是：

- 把一个已有论文迁移到新的 LaTeX 模板
- 既支持 `LaTeX -> LaTeX` 的 Legacy 模式
- 也支持 `PDF -> Markdown -> LaTeX` 的 MinerU 模式
- 在迁移后自动编译
- 编译失败时自动修复
- 可选做版面检查
- 版面有问题时再自动修复

所以它的本质不是“文本生成器”，而是“多阶段、自反馈的迁移执行引擎”。

## 2. 代码位置与模块结构

核心代码位于：

- `apps/backend/src/routes/transfer.js`
- `apps/backend/src/services/transferAgent/state.js`
- `apps/backend/src/services/transferAgent/graph.js`
- `apps/backend/src/services/transferAgent/graphMineru.js`
- `apps/backend/src/services/transferAgent/utils.js`
- `apps/backend/src/services/transferAgent/nodes/*.js`

可以分成四层：

### 2.1 接口层

由 `routes/transfer.js` 提供 HTTP 接口：

- 启动任务
- 推进任务
- 提交页面截图
- 查询任务状态
- 上传 PDF

### 2.2 状态层

由 `state.js` 定义整个任务运行期间的共享状态 `TransferState`。

### 2.3 图工作流层

由 `graph.js` 和 `graphMineru.js` 定义节点编排方式、循环方式、暂停恢复方式。

### 2.4 节点执行层

由 `nodes/*.js` 实现每个步骤的业务逻辑。

## 3. 总体架构图

下面这张图把 `transferAgent` 的主要对象关系和执行流放在一起。

```mermaid
flowchart TD
    A[Frontend TransferPanel] --> B[POST /api/transfer/start or start-mineru]
    B --> C[Create target project from template]
    C --> D[Build LangGraph workflow]
    D --> E[Store job in in-memory Map]
    A --> F[POST /api/transfer/step]
    F --> G[Graph invoke with thread_id = jobId]

    G --> H{Mode}
    H -->|legacy| I[Legacy Graph]
    H -->|mineru| J[MinerU Graph]

    I --> I1[analyzeSource]
    I1 --> I2[analyzeTarget]
    I2 --> I3[draftPlan]
    I3 --> I4[applyTransfer]
    I4 --> I5[copyAssets]
    I5 --> I6[compile]

    J --> J1[compileSource]
    J1 --> J2[parsePdfWithMineru]
    J2 --> J3[analyzeTarget]
    J3 --> J4[applyTransfer]
    J4 --> J5[copyAssets]
    J5 --> J6[compile]

    I6 --> K{Compile ok?}
    J6 --> K
    K -->|No and attempts left| L[fixCompile]
    L --> M[compile again]
    M --> K
    K -->|Yes and layoutCheck=false| N[finalize]
    K -->|Yes and layoutCheck=true| O[requestPageImages]

    O --> P[Frontend renders PDF pages]
    P --> Q[POST /api/transfer/submit-images]
    Q --> R[Resume graph before checkLayout]
    R --> S[checkLayout]
    S --> T{Layout ok?}
    T -->|No and attempts left| U[fixLayout]
    U --> V[compile again]
    V --> K
    T -->|Yes| N

    N --> W[Return success/failed + finalPdf + progressLog]
```

## 4. 接口层设计

`transferAgent` 的外部控制面基本都在 `routes/transfer.js`。

## 4.1 任务启动接口

### Legacy 模式

- `POST /api/transfer/start`

输入：

- `sourceProjectId`
- `sourceMainFile`
- `targetTemplateId`
- `targetMainFile`
- `engine`
- `layoutCheck`
- `llmConfig`

它会做三件事：

1. 校验目标模板是否存在
2. 基于目标模板新建一个项目目录
3. 初始化 `buildTransferGraph()` 对应的任务状态

输出：

- `jobId`
- `newProjectId`

### MinerU 模式

- `POST /api/transfer/start-mineru`

和 Legacy 相似，但多了：

- `mineruConfig`
- 可选 `sourceProjectId/sourceMainFile`

如果没有源项目，就走上传 PDF 的方式。

## 4.2 任务推进接口

- `POST /api/transfer/step`

这是整个子系统最关键的控制接口。

特点：

- 前端不是一次请求等到任务结束
- 而是循环调用 `/step`
- 每次调用都会触发 graph 的一次可恢复执行

内部关键逻辑：

- 用 `jobId` 找到进程内任务对象
- 使用 `thread_id = jobId` 调用 LangGraph
- 第一次传入初始 state
- 后续执行传入 `null`，让 graph 从 checkpoint 接着跑

这意味着：

- HTTP 层是无状态的
- 任务状态由 LangGraph checkpoint + 进程内 job store 保存

## 4.3 页面截图提交接口

- `POST /api/transfer/submit-images`

只有在任务状态为 `waiting_images` 时可调用。

作用：

- 前端把渲染后的 PDF 页面截图传回后端
- 后端把这些图片注入当前任务的 checkpoint state
- 下次 `/step` 时从 `checkLayout` 继续跑

这是整个工作流中“前端参与算法闭环”的关键设计。

## 4.4 PDF 上传接口

- `POST /api/transfer/upload-pdf`

只服务于 MinerU 模式。

作用：

- 当用户没有源 LaTeX 项目时，直接上传 PDF
- 后端保存 PDF 路径到 `sourcePdfPath`
- 让 `compileSource` 节点直接跳过编译

## 4.5 状态查询接口

- `GET /api/transfer/status/:jobId`

返回：

- `status`
- `progressLog`
- `error`

它更像是只读调试/恢复接口，真正驱动流程还是 `/step`。

## 5. 任务存储模型

任务存储采用非常轻量的内存结构：

```js
jobId -> {
  graph,
  state,
  status,
  progressLog,
  hasStarted
}
```

优点：

- 实现简单
- 单机本地场景足够直接

限制：

- 进程重启丢失任务
- 不能跨实例共享
- 不适合超长任务持久化

所以 `transferAgent` 当前更像“本地智能工作流引擎”，而不是“分布式任务平台”。

## 6. 状态模型 `TransferState`

`TransferState` 是整个系统的中心。每个节点不是直接彼此传参，而是读取和更新共享状态。

## 6.1 输入字段

这些字段由启动接口初始化：

- `sourceProjectId`
- `sourceMainFile`
- `targetProjectId`
- `targetMainFile`
- `engine`
- `maxCompileLoops`
- `maxLayoutLoops`
- `layoutCheck`
- `llmConfig`
- `jobId`

这说明图工作流是“参数化可执行”的。

## 6.2 源文档分析字段

- `sourceProjectRoot`
- `sourceOutline`
- `sourceFullContent`
- `sourceAssets`

这些字段主要服务于 Legacy 模式。

## 6.3 目标模板分析字段

- `targetProjectRoot`
- `targetOutline`
- `targetPreamble`
- `targetTemplateContent`

这些字段对两种模式都关键，因为最后都要落到目标模板上。

## 6.4 迁移计划字段

- `transferPlan`

这是 `draftPlan` 节点生成的中间结构化结果，核心价值是把“源结构 -> 目标结构”的映射显式化。

## 6.5 编译循环字段

- `compileResult`
- `compileAttempt`

这是自动修复能力的核心支点。

## 6.6 版面循环字段

- `pageImages`
- `layoutCheckResult`
- `layoutAttempt`

这些字段把“视觉检查”正式纳入状态机，而不是作为旁路功能。

## 6.7 MinerU 模式字段

- `transferMode`
- `mineruConfig`
- `sourcePdfPath`
- `sourceMarkdown`
- `sourceImages`
- `mineruOutputDir`

这组字段让 MinerU 模式能复用同一套状态机框架，只是在前半段换了输入源。

## 6.8 最终输出字段

- `finalPdf`
- `status`
- `error`
- `progressLog`

特别是 `progressLog` 使用 append reducer，意味着每个节点都可以追加日志，最终形成完整执行痕迹。

## 7. Legacy 模式工作流详解

Legacy 模式面向“已有 LaTeX 工程”的迁移。

```mermaid
flowchart TD
    A[analyzeSource] --> B[analyzeTarget]
    B --> C[draftPlan]
    C --> D[applyTransfer]
    D --> E[copyAssets]
    E --> F[compile]
    F --> G{Compile success?}
    G -->|No| H{compileAttempt < maxCompileLoops}
    H -->|Yes| I[fixCompile]
    I --> F
    H -->|No| N[finalize]
    G -->|Yes and no layout check| N
    G -->|Yes and layout check| J[requestPageImages]
    J --> K[checkLayout]
    K --> L{Layout ok?}
    L -->|Yes| N
    L -->|No| M{layoutAttempt < maxLayoutLoops}
    M -->|Yes| O[fixLayout]
    O --> F
    M -->|No| N
```

## 7.1 `analyzeSource`

职责：

- 递归解析 `\input{}` 和 `\include{}`
- 得到完整论文文本
- 抽取章节结构
- 收集资产文件

这一步的重要性在于：很多 LaTeX 工程不是单文件，Agent 需要在逻辑上看到“展开后的完整论文”。

输出：

- `sourceFullContent`
- `sourceOutline`
- `sourceAssets`

### 算法特点

- 通过递归展开输入文件
- 使用 `visited` 避免循环 include
- 用正则抽取 section/subsection
- 用正则和文件遍历收集 bib/image/style

这是一个偏工程启发式的解析器，不是完整 LaTeX AST 解析器。

## 7.2 `analyzeTarget`

职责：

- 读取目标模板内容
- 递归展开输入文件
- 提取 preamble
- 提取目标结构 outline

它的关键价值是告诉后续节点：

- 目标模板长什么样
- 哪些章节占位存在
- preamble 必须保持不动

## 7.3 `draftPlan`

职责：

- 把源 outline、目标 outline、源资产、目标 preamble 摘要喂给 LLM
- 让 LLM 输出一个结构化 JSON 迁移计划

计划结构大致包含：

- `sectionMapping`
- `assetStrategy`
- `notes`

### 为什么这一步重要

没有这一步的话，`applyTransfer` 就只能做“端到端全文重写”，容易失控。  
有了 `draftPlan`，系统会先显式推导一份结构映射，再让后续节点执行。

### 鲁棒性设计

`draftPlan` 不是直接 `JSON.parse` 就结束，而是经过：

- 去 code fence
- 从杂文本中提 JSON
- schema 校验
- 出错后追加纠错提示重试

这是 `transferAgent` 稳定性的关键设计之一。

## 7.4 `applyTransfer`

职责：

- 在 Legacy 模式下，把源论文内容迁移到目标模板
- 输出完整 `.tex` 文件
- 覆盖目标项目中的主文件

Prompt 里的核心约束有：

- 目标 preamble 必须原样保留
- 只改 `\begin{document}` 到 `\end{document}` 之间
- 保留 citation / ref / label
- 保留 figure / table / algorithm
- 根据迁移计划映射章节

### 实现方式

- 用 `ChatOpenAI`
- 一次生成完整文件内容
- 通过 `writeFileWithSnapshot` 落盘

### 为什么有 snapshot

`writeFileWithSnapshot` 会把旧内容先写到：

- `.agent_runs/<jobId>/snapshots/...`

这样即使 LLM 生成有问题，至少有后端侧备份。

## 7.5 `copyAssets`

职责：

- 把源项目中引用到的 `.bib`、图片、样式文件复制到目标项目

处理策略：

- 优先按原路径复制
- 如果目标已有同名文件，则重定位到 `assets/source/`

这一步是迁移能否成功编译的关键保障，因为纯文本迁移不等于资源完整迁移。

## 7.6 `compile`

职责：

- 调用 `compileService.runCompile`
- 对目标项目进行真实 LaTeX 编译
- 累加 `compileAttempt`

这是第一个“客观验证节点”。

在 `transferAgent` 里，编译不是附属功能，而是流程决策条件。

## 7.7 `fixCompile`

职责：

- 读取当前主文件
- 截取编译日志尾部
- 让 LLM 根据报错修复完整 LaTeX 文件
- 再回到 `compile`

### 设计意义

它把编译器从“被动报错器”变成了 Agent 的反馈器。

这让系统形成第一层闭环：

- 生成
- 编译
- 报错
- 修复
- 再编译

## 7.8 `requestPageImages`

职责：

- 设置状态为 `waiting_images`
- 让图工作流在 `checkLayout` 前中断

这不是做版面检查本身，而是让前端参与后处理。

原因很现实：

- 编译出的 PDF 在后端是 base64
- 页面截图渲染能力主要在前端 pdf.js
- 所以前端更适合做页面 rasterization

## 7.9 `checkLayout`

职责：

- 接收前端提交的页面截图
- 把它们送给多模态模型
- 返回结构化版面问题列表

检查输出包含：

- `summary`
- `issues[]`
  - `page`
  - `severity`
  - `type`
  - `description`
  - `suggestion`

### 判定逻辑

只要存在 `severity === high` 的问题，就认为版面不合格，需要进入 `fixLayout`。

这说明这里不是做精细排版评分，而是做“严重问题门禁”。

## 7.10 `fixLayout`

职责：

- 根据视觉检查产出的 issues
- 再次让 LLM修改 LaTeX 文件
- 然后回到 `compile`

于是形成第二层闭环：

- 编译成功
- 视觉检查
- 布局修复
- 重新编译
- 再视觉检查

## 7.11 `finalize`

职责：

- 根据最终 `compileResult` 产出 `success` 或 `failed`
- 提取 `finalPdf`
- 汇总 attempts 信息

它不做复杂处理，更像图工作流的统一出口。

## 8. MinerU 模式工作流详解

MinerU 模式面向“只有 PDF，或希望先转 Markdown 再填模板”的场景。

```mermaid
flowchart TD
    A[compileSource] --> B[parsePdfWithMineru]
    B --> C[analyzeTarget]
    C --> D[applyTransfer]
    D --> E[copyAssets]
    E --> F[compile]
    F --> G{Compile success?}
    G -->|No and attempts left| H[fixCompile]
    H --> F
    G -->|Yes and layoutCheck=false| I[finalize]
    G -->|Yes and layoutCheck=true| J[requestPageImages]
    J --> K[checkLayout]
    K -->|Need fix| L[fixLayout]
    L --> F
    K -->|Acceptable| I
```

## 8.1 `compileSource`

职责：

- 如果用户传入了源项目，则先把源项目编译成 PDF
- 如果用户已上传 PDF，则直接使用 `sourcePdfPath`

这一步实际上把两类输入源统一成一个中间对象：

- `sourcePdfPath`

这是 MinerU 模式的统一入口。

## 8.2 `parsePdfWithMineru`

职责：

- 调用 `mineruService`
- 把 PDF 送到外部 MinerU API
- 等待异步解析完成
- 下载解析结果 zip
- 提取 Markdown 和图片

输出：

- `sourceMarkdown`
- `sourceImages`
- `mineruOutputDir`

### 这个节点的本质

它把“非结构化 PDF”转换成“半结构化 Markdown + image assets”，相当于把问题从 PDF 还原转成模板填充问题。

## 8.3 `applyTransfer` 在 MinerU 模式下的变化

此时 `applyTransfer` 不再使用：

- `sourceFullContent`
- `transferPlan`

而是使用：

- `sourceMarkdown`
- `targetTemplateContent`
- `sourceImages`

Prompt 的重点变成：

- Markdown 标题映射为 section/subsection
- Markdown 中公式尽量原样保留
- HTML 表格转换成 LaTeX tabular
- 图片转换成 `\includegraphics`

所以 MinerU 模式下的 `applyTransfer` 更像“模板填空器”，而不是“结构迁移器”。

## 8.4 `copyAssets` 在 MinerU 模式下的变化

会优先：

- 把 MinerU 提取出来的图片复制到目标项目 `images/`

如果源项目存在，还会额外：

- 尝试把 `.bib` 文件一起带过去

这说明 MinerU 模式虽然源内容来自 PDF，但仍然允许从原项目补资源。

## 9. 图工作流控制机制

## 9.1 条件边

两个 graph 都有两个核心条件分支：

### 编译后分支

- 编译失败且还没超过次数 -> `fixCompile`
- 编译成功且需要版面检查 -> `requestPageImages`
- 否则 -> `finalize`

### 版面检查后分支

- 版面合格 -> `finalize`
- 版面不合格且还没超过次数 -> `fixLayout`
- 否则 -> `finalize`

这种设计让工作流具备有限循环，不会无限重试。

## 9.2 中断恢复

图在编译时使用：

- `MemorySaver()`
- `interruptBefore: ['checkLayout']`

含义是：

- 状态在内存 checkpoint 中保存
- 在 `checkLayout` 前故意暂停
- 等前端准备好图片后再恢复

这是 `transferAgent` 非常关键的高级设计。  
它说明作者并没有把 HTTP 请求当成长连接任务跑到底，而是明确接受“图执行中途需要前端协作”。

## 9.3 `thread_id = jobId`

图恢复依赖：

- 每个任务都绑定一个 `thread_id`

这样 LangGraph 才能知道：

- 这是同一条执行链
- 应该从哪个 checkpoint 恢复

## 10. 前后端协作机制

`transferAgent` 不是纯后端系统，它和前端 `TransferPanel` 紧耦合。

## 10.1 前端控制方式

前端 `TransferPanel` 的基本控制流是：

1. 调 start/start-mineru
2. 拿到 `jobId`
3. 循环调用 `transferStep(jobId)`
4. 如果状态变成 `waiting_images`，暂停
5. 渲染 PDF 页面并截图
6. 调 `transferSubmitImages`
7. 再继续 `transferStep(jobId)`

这是一种“前端驱动的后端状态机推进模型”。

## 10.2 为什么不用后端自己截图

原因主要有三点：

1. 前端已有 pdf.js 渲染能力
2. 页面级截图更适合在浏览器端完成
3. 可以减少后端引入额外 PDF 渲染依赖

代价是：

- 工作流不再是纯后端闭环
- 前端必须参与一个算法阶段

## 11. 工程上的亮点

## 11.1 显式状态设计

很多 Agent 系统的问题是状态散落在 prompt 和局部变量里。  
`transferAgent` 的优点是：状态被正式建模了。

这带来几个好处：

- 可追踪
- 可恢复
- 易加节点
- 容易调试

## 11.2 双重反馈闭环

它有两层客观反馈：

- 编译器反馈
- 视觉布局反馈

这比纯依赖 LLM 自评可靠得多。

## 11.3 Legacy 与 MinerU 共用后半段流水线

两种模式虽然输入不同，但后半段复用：

- `analyzeTarget`
- `applyTransfer`
- `copyAssets`
- `compile`
- `fixCompile`
- `checkLayout`
- `fixLayout`
- `finalize`

这是一种很好的架构复用方式。

## 11.4 输出鲁棒性做得不错

体现在：

- JSON 抽取
- schema 校验
- 输出重试
- 文件 snapshot

这些都说明这个子系统已经不是“演示版 prompt 链”了。

## 12. 主要限制与风险

## 12.1 任务状态只在内存

最明显的限制：

- 服务重启后所有 transfer job 丢失

建议：

- 用 SQLite / JSON 文件持久化 job 元数据和状态摘要

## 12.2 节点结果可解释性仍有限

虽然有 `progressLog`，但目前更多是文本日志，不是结构化事件。

建议：

- 为每个节点记录：
  - 开始时间
  - 结束时间
  - 输入摘要
  - 输出摘要
  - 重试次数

## 12.3 `applyTransfer/fixCompile/fixLayout` 都是整文件覆盖

这很直接，但风险也高：

- 容易误删局部内容
- 不利于精准 diff

建议：

- 后续可演进为“结构化 patch + 验证”的模式

## 12.4 解析策略偏启发式

例如：

- section 提取靠正则
- `\input` 展开靠简单规则
- 资源识别靠正则和后缀

这对大多数论文够用，但对复杂宏命令和自定义结构不一定稳。

## 12.5 版面修复依赖截图质量和模型能力

`checkLayout` 能否有效，受以下因素影响：

- 页面截图清晰度
- PDF 渲染结果
- 多模态模型识别能力
- 提示词覆盖度

所以布局修复更像“高价值增强项”，不是绝对稳定核心。

## 13. 适合如何继续演进

如果要把 `transferAgent` 继续做强，建议按下面方向推进：

### 13.1 状态持久化

把 job 从进程内 `Map` 抽出来。

### 13.2 节点结构化观测

把 `progressLog` 升级成结构化 trace。

### 13.3 更细粒度补丁机制

让 LLM 返回 patch，而不是总是整文件重写。

### 13.4 更强的 LaTeX 结构分析

对复杂工程引入更稳的解析方式。

### 13.5 任务级并发控制

避免同一目标项目被多个迁移任务同时写入。

## 14. 总结

`transferAgent` 是 OpenPrism 里最接近“算法系统”的部分。  
它的核心不是某个模型，而是这套工作流控制思想：

1. 先把输入和中间状态显式化
2. 用图工作流组织多阶段执行
3. 让 LLM 负责规划、迁移、修复
4. 让编译器和视觉模型提供客观反馈
5. 在关键节点允许中断和恢复

从工程视角看，它已经具备一个成熟 Agent Pipeline 的几个关键特征：

- 状态机
- 可恢复
- 多阶段验证
- 外部工具反馈
- 前后端协同闭环

如果说 OpenPrism 的普通 AI 接口是“智能功能”，那 `transferAgent` 更像“智能生产流水线”。
