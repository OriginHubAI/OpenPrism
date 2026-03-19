# OpenPrism 前后端整体代码与算法架构分析

## 1. 项目整体定位

OpenPrism 是一个面向学术写作的本地优先 LaTeX + AI 工作台，当前代码库采用 Monorepo 组织，但实际上是一个相对直接的双应用结构：

- 前端：`apps/frontend`
  - 基于 React + TypeScript + Vite
  - 负责项目管理、编辑器、PDF 预览、AI 交互、模板迁移控制台、协作连接
- 后端：`apps/backend`
  - 基于 Fastify + Node.js ESM
  - 负责项目文件管理、LaTeX 编译、LLM/VLM 调用代理、arXiv 检索、模板迁移、协作服务
- 共享类型：`packages/shared`
  - 类型文件很少，实际前后端协议更多仍然是“约定式”而不是严格共享 schema
- 模板目录：`templates`
  - 既是产品功能的一部分，也是后端运行时资源

从架构风格看，这不是典型的“数据库 + ORM + REST 业务系统”，而是一个“文件系统驱动的 AI 编辑器平台”：

- 核心数据是项目目录和 LaTeX 文件
- 后端大量逻辑围绕文件读写、路径安全、编译、AI 调度展开
- 没有引入数据库，项目元数据保存在 `project.json`
- 算法侧重点不是训练模型，而是把 LLM/VLM 组织成工作流执行引擎

## 2. 代码分层概览

### 2.1 前端分层

前端主要层次如下：

- 路由入口
  - `apps/frontend/src/app/App.tsx`
  - 页面非常清晰：`/`、`/projects`、`/editor/:projectId`、`/collab`
- 页面层
  - `LandingPage.tsx`：产品首页
  - `ProjectPage.tsx`：项目与模板管理页，也是模板迁移入口
  - `EditorPage.tsx`：核心编辑工作台
  - `CollabJoinPage.tsx`：协作邀请落地页
- API 访问层
  - `apps/frontend/src/api/client.ts`
  - 几乎所有后端 HTTP 接口都通过这里封装
- 协作层
  - `apps/frontend/src/collab/provider.ts`
  - 对 Yjs WebSocket 同步协议做前端封装
- 编辑与渲染层
  - CodeMirror 负责 LaTeX 编辑
  - pdf.js 负责 PDF 渲染与文本层

### 2.2 后端分层

后端分层相对统一：

- 启动与中间件
  - `apps/backend/src/index.js`
- 路由层
  - `apps/backend/src/routes/*.js`
  - 面向功能域拆分
- 服务层
  - `apps/backend/src/services/*.js`
  - 编译、LLM、arXiv、协作、模板、MinerU、迁移 Agent
- 工具层
  - `apps/backend/src/utils/*.js`
  - 路径安全、文件系统、LaTeX 文本处理、认证、diff 工具
- 配置层
  - `apps/backend/src/config/constants.js`

整体上是典型的：

`Fastify Route -> Service -> Utils/FileSystem/External API`

其中最关键的例外是 `transferAgent`，它不是单个 service，而是一个基于 LangGraph 的状态机子系统。

## 3. 前端架构分析

## 3.1 页面与职责

### `LandingPage`

作用更偏产品展示与跳转，不参与核心业务逻辑。

### `ProjectPage`

这是“项目管理中台”，承担很多系统入口职责：

- 项目创建、复制、重命名、归档、软删除、永久删除
- 标签管理
- ZIP 导入
- arXiv 导入
- 模板列表与上传
- 启动模板迁移任务

它本质上是“资源管理 + 配置入口 + 任务发起页”。

### `EditorPage`

这是前端绝对核心，也是当前复杂度最高的文件。

它集成了：

- 文件树浏览与操作
- 文本编辑
- PDF 预览
- 编译控制
- AI Chat / Agent / Tools 模式
- 视觉识别
- 表格转图表
- arXiv 搜索与 BibTeX 注入
- diff 预览
- 实时协作
- 审稿/诊断相关 UI

从架构角度看，`EditorPage.tsx` 是一个“超级页面组件”。优点是功能集成快，交互上下文集中；缺点是：

- 状态过多
- 职责混杂
- 后续维护和测试成本高
- 很难对单一功能做局部演进

如果后续持续扩展，建议拆成更明确的子域组件：

- `editor-shell`
- `compile-panel`
- `ai-panel`
- `file-tree`
- `pdf-preview`
- `collab-panel`

### `TransferPanel`

这是模板迁移的独立前端控制器，负责：

- 选择迁移模式
  - Legacy: LaTeX -> LaTeX
  - MinerU: PDF -> Markdown -> LaTeX
- 选择源文件 / 上传 PDF
- 选择目标模板与编译引擎
- 配置版面检查与 MinerU 参数
- 启动任务并轮询 `/api/transfer/step`

它不是单纯表单，而是迁移工作流的前端驱动器。

## 3.2 前端状态与数据流

前端没有使用 Redux / Zustand 等全局状态管理，整体是：

- 页面级 `useState/useEffect/useMemo/useCallback`
- 本地存储 `localStorage/sessionStorage`
- 协作状态由 Yjs 文档承载

典型状态存储策略：

- LLM 配置：`localStorage`
- 语言设置：`localStorage`
- 协作 token：`sessionStorage`
- 协作 server：`localStorage`

这种设计符合“本地优先工具软件”的产品定位，但也意味着：

- 状态分布在多个页面内部
- 配置共享主要靠 localStorage，而不是统一配置上下文
- 类型上虽然有 TS，但跨页面状态协议仍较松散

## 3.3 协作前端架构

`CollabProvider` 封装了 WebSocket + Yjs 同步细节：

- 建连后发送 `sync step 1`
- 文档更新用 `y-protocols/sync`
- 光标/在线状态用 `awareness`
- 断线重连采用指数退避

这说明协作层不是简单“文件保存广播”，而是标准 CRDT 协同编辑模型。

## 4. 后端架构分析

## 4.1 服务启动与全局中间件

后端入口在 `apps/backend/src/index.js`，关键行为：

- 注册 `cors`
- 注册 `multipart`
- 注册 `websocket`
- 对 `/api` 请求统一做鉴权判断
- 跳过 `/api/health` 与 `/api/collab` 的部分限制
- 注册所有功能路由
- 如果前端已构建，则托管静态资源并做 SPA fallback
- 启动可选隧道服务

认证策略比较特别：

- 本地访问可放行
- 远程访问默认依赖协作 token
- 所有 `/api` 基本共享同一认证入口

这不是企业级多租户权限系统，更像“本地应用远程共享模式”的安全设计。

## 4.2 后端核心设计原则

### 1. 文件系统是主存储

后端围绕 `DATA_DIR/<projectId>` 组织一切项目数据：

- `project.json`
- `.tex/.bib/.sty/.cls`
- 图片资源
- 编译临时目录
- Agent 运行快照

优点：

- 简单直接
- 便于导入导出
- 非常适合 LaTeX 工程

缺点：

- 不适合复杂查询
- 并发写入与事务能力有限
- job/task 状态缺乏持久化能力

### 2. Service 层负责“能力编排”

服务层大多数不是纯业务实体服务，而是能力封装：

- `compileService`：封装 TeX 编译器调用
- `llmService`：封装 OpenAI-compatible 调用
- `arxivService`：封装 arXiv 元数据与源码下载
- `mineruService`：封装 PDF 解析平台调用
- `agentService`：封装 LangChain 工具 Agent

### 3. 路由层相对薄

大部分路由只做：

- 参数读取
- 基础校验
- 调 service
- 返回结果

这是比较健康的。

## 5. 后端接口架构重点分析

下面按功能域梳理后端接口。

## 5.1 健康检查与模板接口

路由文件：`apps/backend/src/routes/health.js`

实际包含两类接口：

### 健康检查

- `GET /api/health`
  - 服务存活检查

### 模板管理

- `GET /api/templates`
  - 返回模板清单和分类
- `POST /api/templates/upload`
  - 上传 zip 模板
  - 解压到 `templates/<templateId>`
  - 更新 `templates/manifest.json`

这里命名上有一个小问题：模板接口被放在 `health.js` 中，职责不够纯。

## 5.2 项目管理与文件接口

路由文件：`apps/backend/src/routes/projects.js`

这是后端最基础、最核心的一组接口。

### 项目级接口

- `GET /api/projects`
  - 列出所有项目
- `POST /api/projects`
  - 创建项目，可基于模板复制
- `POST /api/projects/import-zip`
  - 从 zip 导入项目
- `GET /api/projects/import-arxiv-sse`
  - 从 arXiv 拉取源码并通过 SSE 返回进度
- `POST /api/projects/:id/rename-project`
  - 重命名项目
- `POST /api/projects/:id/copy`
  - 复制项目
- `DELETE /api/projects/:id`
  - 软删除，打 `trashed=true`
- `DELETE /api/projects/:id/permanent`
  - 物理删除项目目录
- `PATCH /api/projects/:id/tags`
  - 更新标签
- `PATCH /api/projects/:id/archive`
  - 归档/取消归档
- `PATCH /api/projects/:id/trash`
  - 放入/移出回收站

### 文件树与文件内容接口

- `GET /api/projects/:id/tree`
  - 返回文件树与排序信息
- `POST /api/projects/:id/file-order`
  - 更新文件夹下文件顺序
- `GET /api/projects/:id/file`
  - 读取文本文件
- `PUT /api/projects/:id/file`
  - 写文本文件
- `DELETE /api/projects/:id/file`
  - 删除文件
- `GET /api/projects/:id/files`
  - 获取整个项目的文件内容集合
- `GET /api/projects/:id/blob`
  - 二进制资源下载
- `POST /api/projects/:id/upload`
  - 上传文件
- `POST /api/projects/:id/folder`
  - 创建目录
- `POST /api/projects/:id/rename`
  - 文件/目录重命名

### 模板转换接口

- `POST /api/projects/:id/convert-template`
  - 从当前项目切换模板

这个接口组是整个产品的“资源层 API”。

特点：

- 强依赖文件系统
- 使用 `safeJoin` 保证路径不逃逸
- 没有数据库层，`project.json` 即元数据源

## 5.3 编译接口

路由文件：`apps/backend/src/routes/compile.js`

- `POST /api/compile`

输入：

- `projectId`
- `mainFile`
- `engine`

支持引擎：

- `pdflatex`
- `xelatex`
- `lualatex`
- `latexmk`
- `tectonic`

### 编译服务特点

`compileService.js` 是很关键的一层：

- 每次编译创建独立临时输出目录 `.compile/<runId>`
- 捕获 stdout/stderr
- 对传统引擎做多轮编译
- 自动判断 `bibtex` 还是 `biber`
- 最终把 PDF 以 base64 返回前端

优点：

- 适配多种 LaTeX 工作流
- 编译隔离做得比较干净
- 前端使用方便

局限：

- PDF 走 base64 返回，体积大时会放大 HTTP 压力
- 编译任务没有任务队列和资源调度
- 多用户并发大项目编译时可能存在资源竞争

## 5.4 LLM 与 Agent 接口

路由文件：

- `apps/backend/src/routes/llm.js`
- `apps/backend/src/routes/agent.js`

### 通用 LLM 代理

- `POST /api/llm`

作用：

- 直接透传 messages 给 OpenAI-compatible 接口
- 供前端做通用问答类调用

### Agent 接口

- `POST /api/agent/run`

这是编辑器 AI 的核心接口，内部根据参数走三条路径：

#### 1. Chat 模式

- 只读问答
- 不返回 patch
- 基于当前 selection/content/compileLog 回答

#### 2. Direct 模式

- 普通改写/润色/补全
- LLM 返回 JSON：
  - `reply`
  - `suggestion`

#### 3. Tools 模式

- 进入 `runToolAgent`
- 使用 LangChain Tools Agent
- 可多步读取文件、列文件、查 arXiv、构造 patch
- 但默认不直接落盘，只返回补丁等待前端确认

### Tool Agent 的工具设计

`agentService.js` 里定义的工具包括：

- `read_file`
- `list_files`
- `propose_patch`
- `apply_patch`
- `get_compile_log`
- `arxiv_search`
- `arxiv_bibtex`

这说明后端 AI 架构不是简单 prompt 拼接，而是“工具增强型编辑 Agent”。

优点：

- 可以处理多文件修改
- 可以结合编译日志和检索结果
- 风险相对可控，因为写入前仍需用户确认

局限：

- patch 仅在内存中组织，缺少更完整的任务审计与回滚机制
- 缺少结构化权限边界，例如哪些工具对哪些文件开放

## 5.5 视觉识别接口

路由文件：`apps/backend/src/routes/vision.js`

- `POST /api/vision/latex`

支持模式：

- `equation`
- `table`
- `figure`
- `algorithm`
- `ocr`

处理方式：

- 接收 multipart 图片
- 可将图片落到项目 `assets/`
- 把图像 base64 作为多模态消息送给 LLM/VLM
- 返回 LaTeX 片段或文本

本质上这是一个“视觉到 LaTeX”的转换代理层。

## 5.6 arXiv 接口

路由文件：`apps/backend/src/routes/arxiv.js`

- `POST /api/arxiv/search`
- `POST /api/arxiv/bibtex`

以及项目导入相关：

- `GET /api/projects/import-arxiv-sse`

特点：

- 元数据检索与 BibTeX 构造比较轻量
- 源码导入用了 SSE 上报下载/解压进度

这部分设计比较符合交互体验。

## 5.7 图表生成接口

路由文件：`apps/backend/src/routes/plot.js`

- `POST /api/plot/from-table`

处理流程：

1. 前端提交 LaTeX table
2. 后端用 LLM 生成 matplotlib 代码
3. Python 子进程执行绘图
4. 结果图片写回项目目录

这相当于一个“小型代码生成 + 沙盒执行”流程。

优点：

- 灵活度高
- 能根据错误做多轮重试

风险：

- Python 代码执行边界较宽
- 依赖运行时环境中 matplotlib/pandas/seaborn
- 缺少更严格的执行沙盒

## 5.8 协作接口

路由文件：`apps/backend/src/routes/collab.js`

### HTTP 接口

- `POST /api/projects/:id/collab/invite`
  - 生成邀请 token
- `GET /api/collab/resolve`
  - token 解析
- `POST /api/projects/:id/collab/flush`
  - 强制把 Yjs 文档刷回磁盘
- `GET /api/projects/:id/collab/status`
  - 查看文档连接状态

### WebSocket 接口

- `GET /api/collab` with websocket

能力：

- 基于 Yjs CRDT 做多人协作
- awareness 同步在线状态和光标
- 文档落盘采用 debounce

### token 机制

`tokenService.js` 使用 HMAC 签名，自定义 token 格式：

- 包含 projectId、role、过期时间
- 默认只接受 `admin` 角色

这套协作系统已经具备可用性，但仍偏轻量：

- 连接状态保存在内存
- 文档缓存保存在内存 `Map`
- 服务重启后协作态丢失

## 5.9 模板迁移接口

路由文件：`apps/backend/src/routes/transfer.js`

这是整个后端最像“算法系统”的部分。

接口包括：

- `POST /api/transfer/start`
  - 启动 Legacy 迁移任务
- `POST /api/transfer/step`
  - 推进一步图状态机
- `POST /api/transfer/submit-images`
  - 上传 PDF 页面截图给版面检查节点
- `GET /api/transfer/status/:jobId`
  - 查询任务状态
- `POST /api/transfer/start-mineru`
  - 启动 MinerU 模式迁移任务
- `POST /api/transfer/upload-pdf`
  - 为 MinerU 模式上传 PDF

### 任务管理特点

任务存储为进程内 `Map`：

- `jobId -> { graph, state, status, progressLog }`

优点：

- 实现简单
- 适合单机原型和本地部署

缺点：

- 重启即丢
- 多实例无法共享
- 不适合长任务持久化

## 6. 算法与工作流架构重点

这里的“算法”不是传统机器学习训练代码，而是“LLM/VLM 驱动的工作流算法”。

## 6.1 TransferState：状态机中心

`apps/backend/src/services/transferAgent/state.js`

这个文件定义了整个迁移工作流的共享状态，包括：

- 输入参数
- 源文档分析结果
- 目标模板分析结果
- 迁移计划
- 编译结果和重试次数
- 版面检查结果和重试次数
- MinerU 中间结果
- 最终输出与进度日志

这说明迁移系统采用的是：

- 显式状态
- 多节点变换
- 可中断恢复

这是比“一个超长函数串行调用”更成熟的组织方式。

## 6.2 Legacy 迁移算法链路

`graph.js` 定义的链路为：

1. `analyzeSource`
2. `analyzeTarget`
3. `draftPlan`
4. `applyTransfer`
5. `copyAssets`
6. `compile`
7. 条件分支
8. `fixCompile` 循环
9. `requestPageImages`
10. `checkLayout`
11. `fixLayout` 循环
12. `finalize`

### 每个节点的核心职责

#### `analyzeSource`

- 递归解析 `\input` / `\include`
- 拼接完整源文档
- 抽取 section outline
- 收集 bib / image / style 资源

#### `analyzeTarget`

- 读取目标模板完整内容
- 提取 preamble
- 提取模板 outline

#### `draftPlan`

- 用 LLM 生成结构化迁移计划 JSON
- 计划内容包括：
  - sectionMapping
  - assetStrategy
  - notes

#### `applyTransfer`

- 基于 source + target + transferPlan 让 LLM 生成完整 LaTeX
- 保留目标 preamble
- 只替换 document body

#### `copyAssets`

- 复制 bib、图片、style 文件
- 冲突文件可重定位到 `assets/source/`

#### `compile`

- 编译目标项目

#### `fixCompile`

- 把 compile log + 当前 tex 发给 LLM 让其修复
- 再进入 compile 循环

#### `requestPageImages` / `checkLayout`

- 编译成功后由前端把 PDF 渲染成页面截图
- VLM 判断是否存在高严重度版面问题

#### `fixLayout`

- 根据版面问题再让 LLM修改 LaTeX

#### `finalize`

- 输出最终状态和 PDF

### 这套算法的本质

本质上它是一个“多阶段、自反馈、自修复”的 Agent 工作流：

- 先结构分析
- 再内容迁移
- 再编译验证
- 再视觉验证
- 最后收敛输出

这是当前仓库里技术含量最高的子系统。

## 6.3 MinerU 迁移算法链路

`graphMineru.js` 对 Legacy 方案做了替换：

1. `compileSource`
2. `parsePdfWithMineru`
3. `analyzeTarget`
4. `applyTransfer`
5. `copyAssets`
6. `compile`
7. `fixCompile`
8. `requestPageImages`
9. `checkLayout`
10. `fixLayout`
11. `finalize`

核心差异：

- 输入源不再依赖结构化 LaTeX
- 先将 PDF 解析为 Markdown + 图片
- 再把 Markdown 填入目标模板

这是对“只有 PDF、没有源代码”场景的扩展。

### MinerU 模式优势

- 能覆盖更广来源
- 把 PDF 解析外包给专门服务
- 仍然复用后续模板填充、编译修复和版面修复链路

### MinerU 模式代价

- 对外部服务依赖更重
- Markdown 到 LaTeX 的语义损失可能更大
- 图片和表格的重构质量更依赖 LLM

## 6.4 LLM JSON 约束与鲁棒性设计

`transferAgent/utils.js` 做了几个很重要的稳定性设计：

- 去 Markdown code fence
- 从混杂文本中提取 JSON
- 简单 schema 校验
- 重试提示纠错

这说明作者已经意识到 LLM 输出不稳定，并加入了必要的鲁棒层。

这是整个 Agent 系统能工作的重要基础。

## 7. 数据与控制流总结

## 7.1 日常编辑主链路

1. 前端进入 `EditorPage`
2. 调项目树、文件内容接口读取项目
3. 用户编辑后通过文件接口落盘，或通过协作层同步
4. 编译时调用 `/api/compile`
5. PDF base64 返回前端，前端交给 pdf.js 渲染
6. AI 辅助通过 `/api/agent/run` 或 `/api/llm`

## 7.2 协作主链路

1. 创建邀请 token
2. 访问 `/collab?token=...`
3. 解析 token 获取 projectId
4. 前端 WebSocket 连接 `/api/collab`
5. Yjs 文档增量同步
6. debounce 刷盘到真实文件

## 7.3 模板迁移主链路

1. 前端选择模板迁移模式
2. 后端创建新目标项目
3. 初始化 LangGraph 状态
4. 前端循环调用 `/api/transfer/step`
5. 若需要版面检查，前端上传页面截图
6. 状态机收敛到 `success` 或 `failed`

## 8. 当前架构的优点

### 1. 产品导向非常明确

所有设计几乎都服务于“学术写作工作台”这个单一目标，没有明显的过度抽象。

### 2. 文件系统中心架构适合 LaTeX 场景

LaTeX 项目天然就是文件集合，这种设计比数据库建模更自然。

### 3. 后端接口边界清晰

项目管理、编译、AI、协作、迁移基本按功能域拆分，阅读成本可控。

### 4. Agent/迁移工作流设计成熟度高于一般原型

用了：

- 显式状态
- 图工作流
- 中断恢复
- 编译反馈
- 视觉反馈

这比单次 LLM 生成稳定得多。

### 5. 协作层选型合理

Yjs + awareness 是成熟方案，适合文本协同编辑。

## 9. 当前架构的主要风险与改进建议

## 9.1 前端 `EditorPage` 过于集中

问题：

- 单文件承担过多功能
- 未来非常容易变成维护瓶颈

建议：

- 按“文件树 / 编辑器 / 右侧预览 / AI 面板 / 协作面板 / 编译面板”拆组件
- 抽出项目级 hooks，如 `useProjectFiles`、`useCompile`、`useAgentChat`

## 9.2 后端任务状态全在内存中

问题：

- `transfer` job 重启丢失
- 协作文档缓存重启丢失
- 不能水平扩展

建议：

- `transfer jobs` 至少持久化到磁盘 JSON 或 SQLite
- 协作态可继续放内存，但任务状态建议脱离进程内 `Map`

## 9.3 API 协议缺少统一 schema

问题：

- 前后端虽有 TS，但未形成完整共享协议模型
- 大量 response shape 仍靠人工约定

建议：

- 用 `zod` 或 OpenAPI schema 统一接口定义
- 至少为 `transfer`、`agent`、`compile` 等核心接口建立共享类型

## 9.4 文件写操作和任务执行缺少更强隔离

问题：

- Python 绘图代码执行空间偏大
- LLM 生成内容直接覆盖文件
- 多任务并行时对同一项目缺少锁

建议：

- 对项目级任务增加互斥锁
- 对绘图执行增加更严格的沙盒和超时/资源限制
- 对 AI 覆盖写入建立更标准的 revision/rollback 机制

## 9.5 路由文件职责有个别混杂

例如：

- `health.js` 同时承载模板接口

建议：

- 拆出 `templates.js`
- 让 route 命名和文件职责一致

## 9.6 可观测性仍偏弱

问题：

- 有 `progressLog`，但缺少统一事件模型
- 缺少结构化任务审计

建议：

- 为 transfer job 增加节点级耗时、失败原因、重试次数记录
- 对 compile/agent/vision 增加 request id

## 10. 结论

OpenPrism 当前的代码架构，本质上是一个围绕 LaTeX 项目文件系统构建的 AI 写作平台。

如果从工程层次看，它有三个最核心的中轴：

1. 文件项目管理系统
2. 编译与预览闭环
3. 基于 LLM/VLM 的 Agent 工作流系统

其中最有特色、也最值得重点关注的是后端的 `transferAgent` 子系统。它已经不是简单接口调用，而是一个：

- 显式状态驱动
- 多节点图编排
- 编译反馈修复
- 视觉反馈修复
- 可中断继续

的工作流算法架构。

如果后续继续演进，建议优先投入在三件事上：

1. 拆分前端超级组件，降低维护复杂度
2. 持久化后端长任务状态，提升可靠性
3. 用统一 schema 强化前后端接口契约

这样可以在不改变产品方向的前提下，把当前“好用的原型系统”逐步推进到“稳定的工程系统”。
