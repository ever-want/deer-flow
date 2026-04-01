# DeerFlow Code Wiki

## 1. 项目概述

DeerFlow (**D**eep **E**xploration and **E**fficient **R**esearch **Flow**) 是一个开源的**超级代理框架**，它编排**子代理**、**内存**和**沙箱**来执行几乎任何任务 — 由**可扩展的技能**提供支持。

### 核心价值
- **多代理协作**：主代理可以动态生成子代理，并行处理复杂任务
- **安全执行环境**：提供沙箱隔离，支持本地执行和Docker容器执行
- **可扩展技能系统**：内置多种技能，并支持自定义技能
- **长期记忆**：跨会话构建持久记忆，了解用户偏好和知识
- **上下文工程**：智能管理上下文，在长任务中保持高效

### 技术栈
- **后端**：Python 3.12+, LangGraph, LangChain
- **前端**：Node.js 22+, Next.js, React
- **容器化**：Docker, Docker Compose
- **API**：REST, SSE (Server-Sent Events)

## 2. 系统架构

DeerFlow采用分层架构，由多个协同工作的组件组成：

```
┌──────────────────────────────────────────────────────────────────────────┐
│                              Client (Browser)                             │
└─────────────────────────────────┬────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                          Nginx (Port 2026)                               │
│                    Unified Reverse Proxy Entry Point                      │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  /api/langgraph/*  →  LangGraph Server (2024)                      │  │
│  │  /api/*            →  Gateway API (8001)                           │  │
│  │  /*                →  Frontend (3000)                               │  │
│  └────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────┬────────────────────────────────────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
          ▼                       ▼                       ▼
┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────┐
│   LangGraph Server  │ │    Gateway API      │ │     Frontend        │
│     (Port 2024)     │ │    (Port 8001)      │ │    (Port 3000)      │
│                     │ │                     │ │                     │
│  - Agent Runtime    │ │  - Models API       │ │  - Next.js App      │
│  - Thread Mgmt      │ │  - MCP Config       │ │  - React UI         │
│  - SSE Streaming    │ │  - Skills Mgmt      │ │  - Chat Interface   │
│  - Checkpointing    │ │  - File Uploads     │ │                     │
│                     │ │  - Thread Cleanup   │ │                     │
│                     │ │  - Artifacts        │ │                     │
└─────────────────────┘ └─────────────────────┘ └─────────────────────┘
          │                       │
          │     ┌─────────────────┘
          │     │
          ▼     ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                         Shared Configuration                              │
│  ┌─────────────────────────┐  ┌────────────────────────────────────────┐ │
│  │      config.yaml        │  │      extensions_config.json            │ │
│  │  - Models               │  │  - MCP Servers                         │ │
│  │  - Tools                │  │  - Skills State                        │ │
│  │  - Sandbox              │  │                                        │ │
│  │  - Summarization        │  │                                        │ │
│  └─────────────────────────┘  └────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘
```

## 3. 主要模块

### 3.1 LangGraph Server

LangGraph服务器是核心代理运行时，基于LangGraph构建，用于强大的多代理工作流编排。

**入口点**：`packages/harness/deerflow/agents/lead_agent/agent.py:make_lead_agent`

**核心功能**：
- 代理创建和配置
- 线程状态管理
- 中间件链执行
- 工具执行编排
- SSE流实时响应

### 3.2 Gateway API

FastAPI应用程序，为非代理操作提供REST端点。

**入口点**：`app/gateway/app.py`

**路由**：
- `models.py` - `/api/models` - 模型列表和详情
- `mcp.py` - `/api/mcp` - MCP服务器配置
- `skills.py` - `/api/skills` - 技能管理
- `uploads.py` - `/api/threads/{id}/uploads` - 文件上传
- `threads.py` - `/api/threads/{id}` - LangGraph删除后本地DeerFlow线程数据清理
- `artifacts.py` - `/api/threads/{id}/artifacts` - 工件服务
- `suggestions.py` - `/api/threads/{id}/suggestions` - 后续建议生成

### 3.3 代理架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           make_lead_agent(config)                        │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                            Middleware Chain                              │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │ 1. ThreadDataMiddleware  - Initialize workspace/uploads/outputs  │   │
│  │ 2. UploadsMiddleware     - Process uploaded files               │   │
│  │ 3. SandboxMiddleware     - Acquire sandbox environment          │   │
│  │ 4. SummarizationMiddleware - Context reduction (if enabled)     │   │
│  │ 5. TitleMiddleware       - Auto-generate titles                 │   │
│  │ 6. TodoListMiddleware    - Task tracking (if plan_mode)         │   │
│  │ 7. ViewImageMiddleware   - Vision model support                 │   │
│  │ 8. ClarificationMiddleware - Handle clarifications              │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              Agent Core                                  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────┐   │
│  │      Model       │  │      Tools       │  │    System Prompt     │   │
│  │  (from factory)  │  │  (configured +   │  │  (with skills)       │   │
│  │                  │  │   MCP + builtin) │  │                      │   │
│  └──────────────────┘  └──────────────────┘  └──────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 沙箱系统

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Sandbox Architecture                           │
└─────────────────────────────────────────────────────────────────────────┘

                      ┌─────────────────────────┐
                      │    SandboxProvider      │ (Abstract)
                      │  - acquire()            │
                      │  - get()                │
                      │  - release()            │
                      └────────────┬────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                                         │
              ▼                                         ▼
┌─────────────────────────┐              ┌─────────────────────────┐
│  LocalSandboxProvider   │              │  AioSandboxProvider     │
│  (packages/harness/deerflow/sandbox/local.py) │              │  (packages/harness/deerflow/community/)       │
│                         │              │                         │
│  - Singleton instance   │              │  - Docker-based         │
│  - Direct execution     │              │  - Isolated containers  │
│  - Development use      │              │  - Production use       │
└─────────────────────────┘              └─────────────────────────┘

                      ┌─────────────────────────┐
                      │        Sandbox          │ (Abstract)
                      │  - execute_command()    │
                      │  - read_file()          │
                      │  - write_file()         │
                      │  - list_dir()           │
                      └─────────────────────────┘
```

**虚拟路径映射**：

| 虚拟路径 | 物理路径 |
|---------|---------------|
| `/mnt/user-data/workspace` | `backend/.deer-flow/threads/{thread_id}/user-data/workspace` |
| `/mnt/user-data/uploads` | `backend/.deer-flow/threads/{thread_id}/user-data/uploads` |
| `/mnt/user-data/outputs` | `backend/.deer-flow/threads/{thread_id}/user-data/outputs` |
| `/mnt/skills` | `deer-flow/skills/` |

### 3.5 工具系统

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            Tool Sources                                  │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│   Built-in Tools    │  │  Configured Tools   │  │     MCP Tools       │
│  (packages/harness/deerflow/tools/)       │  │  (config.yaml)      │  │  (extensions.json)  │
├─────────────────────┤  ├─────────────────────┤  ├─────────────────────┤
│ - present_file      │  │ - web_search        │  │ - github            │
│ - ask_clarification │  │ - web_fetch         │  │ - filesystem        │
│ - view_image        │  │ - bash              │  │ - postgres          │
│                     │  │ - read_file         │  │ - brave-search      │
│                     │  │ - write_file        │  │ - puppeteer         │
│                     │  │ - str_replace       │  │ - ...               │
│                     │  │ - ls                │  │                     │
└─────────────────────┘  └─────────────────────┘  └─────────────────────┘
           │                       │                       │
           └───────────────────────┴───────────────────────┘
                                   │
                                   ▼
                      ┌─────────────────────────┐
                      │   get_available_tools() │
                      │   (packages/harness/deerflow/tools/__init__)  │
                      └─────────────────────────┘
```

### 3.6 模型工厂

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          Model Factory                                   │
│                     (packages/harness/deerflow/models/factory.py)                              │
└─────────────────────────────────────────────────────────────────────────┘

config.yaml:
┌─────────────────────────────────────────────────────────────────────────┐
│ models:                                                                  │
│   - name: gpt-4                                                         │
│     display_name: GPT-4                                                 │
│     use: langchain_openai:ChatOpenAI                                    │
│     model: gpt-4                                                        │
│     api_key: $OPENAI_API_KEY                                            │
│     max_tokens: 4096                                                    │
│     supports_thinking: false                                            │
│     supports_vision: true                                               │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
                      ┌─────────────────────────┐
                      │   create_chat_model()   │
                      │  - name: str            │
                      │  - thinking_enabled     │
                      └────────────┬────────────┘
                                   │
                                   ▼
                      ┌─────────────────────────┐
                      │   resolve_class()       │
                      │  (reflection system)    │
                      └────────────┬────────────┘
                                   │
                                   ▼
                      ┌─────────────────────────┐
                      │   BaseChatModel         │
                      │  (LangChain instance)   │
                      └─────────────────────────┘
```

**支持的提供商**：
- OpenAI (`langchain_openai:ChatOpenAI`)
- Anthropic (`langchain_anthropic:ChatAnthropic`)
- DeepSeek (`langchain_deepseek:ChatDeepSeek`)
- 通过LangChain集成的自定义提供商

### 3.7 MCP集成

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          MCP Integration                                 │
│                        (packages/harness/deerflow/mcp/manager.py)                              │
└─────────────────────────────────────────────────────────────────────────┘

extensions_config.json:
┌─────────────────────────────────────────────────────────────────────────┐
│ {                                                                        │
│   "mcpServers": {                                                       │
│     "github": {                                                         │
│       "enabled": true,                                                  │
│       "type": "stdio",                                                  │
│       "command": "npx",                                                 │
│       "args": ["-y", "@modelcontextprotocol/server-github"],           │
│       "env": {"GITHUB_TOKEN": "$GITHUB_TOKEN"}                          │
│     }                                                                   │
│   }                                                                     │
│ }                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
                      ┌─────────────────────────┐
                      │  MultiServerMCPClient   │
                      │  (langchain-mcp-adapters)│
                      └────────────┬────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
              ▼                    ▼                    ▼
       ┌───────────┐        ┌───────────┐        ┌───────────┐
       │  stdio    │        │   SSE     │        │   HTTP    │
       │ transport │        │ transport │        │ transport │
       └───────────┘        └───────────┘        └───────────┘
```

### 3.8 技能系统

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          Skills System                                   │
│                       (packages/harness/deerflow/skills/loader.py)                             │
└─────────────────────────────────────────────────────────────────────────┘

Directory Structure:
┌─────────────────────────────────────────────────────────────────────────┐
│ skills/                                                                  │
│ ├── public/                        # Public skills (committed)           │
│ │   ├── pdf-processing/                                                 │
│ │   │   └── SKILL.md                                                    │
│ │   ├── frontend-design/                                                │
│ │   │   └── SKILL.md                                                    │
│ │   └── ...                                                             │
│ └── custom/                        # Custom skills (gitignored)          │
│     └── user-installed/                                                 │
│         └── SKILL.md                                                    │
└─────────────────────────────────────────────────────────────────────────┘

SKILL.md Format:
┌─────────────────────────────────────────────────────────────────────────┐
│ ---                                                                      │
│ name: PDF Processing                                                     │
│ description: Handle PDF documents efficiently                            │
│ license: MIT                                                            │
│ allowed-tools:                                                          │
│   - read_file                                                           │
│   - write_file                                                          │
│   - bash                                                                │
│ ---                                                                      │
│                                                                          │
│ # Skill Instructions                                                     │
│ Content injected into system prompt...                                   │
└─────────────────────────────────────────────────────────────────────────┘
```

## 4. 关键类与函数

### 4.1 核心代理类

#### `make_lead_agent(config: RunnableConfig)`

**功能**：创建主代理实例，是整个代理系统的核心入口点。

**参数**：
- `config`: 运行时配置，包含可配置选项如is_plan_mode、thinking_enabled等

**返回值**：配置好的代理实例

**重要性**：这是LangGraph服务器的核心函数，负责初始化代理、加载模型、配置工具和中间件链。

**位置**：[backend/packages/harness/deerflow/agents/lead_agent/agent.py](file:///workspace/backend/packages/harness/deerflow/agents/lead_agent/agent.py#L273)

#### `ThreadState`

**功能**：扩展LangGraph的`AgentState`，添加DeerFlow特定的状态字段。

**属性**：
- `messages`: 消息列表
- `sandbox`: 沙箱环境信息
- `artifacts`: 生成的文件路径列表
- `thread_data`: 工作区、上传和输出路径
- `title`: 自动生成的对话标题
- `todos`: 任务跟踪（计划模式）
- `viewed_images`: 视觉模型图像数据

**位置**：[backend/packages/harness/deerflow/agents/thread_state.py](file:///workspace/backend/packages/harness/deerflow/agents/thread_state.py)

### 4.2 中间件类

#### `ThreadDataMiddleware`

**功能**：初始化工作区、上传和输出目录。

**重要性**：确保每个线程有独立的数据目录，是其他中间件的基础。

#### `SandboxMiddleware`

**功能**：获取沙箱环境，为代理提供安全的执行环境。

**重要性**：确保代理操作在隔离环境中执行，提高安全性。

#### `SummarizationMiddleware`

**功能**：在接近token限制时减少上下文，保持代理高效运行。

**重要性**：使代理能够处理长对话和复杂任务，避免token限制问题。

#### `TodoMiddleware`

**功能**：在计划模式下跟踪任务进度。

**重要性**：为复杂任务提供结构化的任务管理，提高透明度和可追踪性。

### 4.3 工具函数

#### `get_available_tools(model_name: str, groups: list[str], subagent_enabled: bool)`

**功能**：获取可用工具列表，包括内置工具、配置工具和MCP工具。

**参数**：
- `model_name`: 模型名称
- `groups`: 工具组列表
- `subagent_enabled`: 是否启用子代理

**返回值**：工具列表

**重要性**：为代理提供执行各种操作的能力。

**位置**：[backend/packages/harness/deerflow/tools/__init__.py](file:///workspace/backend/packages/harness/deerflow/tools/__init__.py)

#### `create_chat_model(name: str, thinking_enabled: bool, reasoning_effort: str)`

**功能**：创建聊天模型实例。

**参数**：
- `name`: 模型名称
- `thinking_enabled`: 是否启用思考模式
- `reasoning_effort`: 推理努力程度

**返回值**：聊天模型实例

**重要性**：为代理提供LLM能力，是代理的核心组件。

**位置**：[backend/packages/harness/deerflow/models/factory.py](file:///workspace/backend/packages/harness/deerflow/models/factory.py)

### 4.4 沙箱类

#### `SandboxProvider` (抽象基类)

**功能**：定义沙箱提供者接口。

**方法**：
- `acquire()`: 获取沙箱
- `get()`: 获取当前沙箱
- `release()`: 释放沙箱

**重要性**：为沙箱系统提供统一接口，支持不同的沙箱实现。

#### `LocalSandboxProvider`

**功能**：本地沙箱提供者，直接在主机上执行操作。

**特点**：单例实例，直接执行，适合开发使用。

**位置**：[backend/packages/harness/deerflow/sandbox/local.py](file:///workspace/backend/packages/harness/deerflow/sandbox/local.py)

#### `AioSandboxProvider`

**功能**：基于Docker的沙箱提供者，在隔离容器中执行操作。

**特点**：Docker-based，隔离容器，适合生产使用。

**位置**：[backend/packages/harness/deerflow/community/aio_sandbox/aio_sandbox_provider.py](file:///workspace/backend/packages/harness/deerflow/community/aio_sandbox/aio_sandbox_provider.py)

## 5. 依赖关系

### 5.1 核心依赖

| 依赖 | 版本/说明 | 用途 | 位置 |
|------|-----------|------|------|
| Python | 3.12+ | 后端运行环境 | [backend/pyproject.toml](file:///workspace/backend/pyproject.toml) |
| Node.js | 22+ | 前端运行环境 | [Makefile](file:///workspace/Makefile) |
| LangGraph | 最新版 | 多代理工作流编排 | [backend/pyproject.toml](file:///workspace/backend/pyproject.toml) |
| LangChain | 最新版 | LLM交互和链 | [backend/pyproject.toml](file:///workspace/backend/pyproject.toml) |
| FastAPI | 最新版 | Gateway API | [backend/pyproject.toml](file:///workspace/backend/pyproject.toml) |
| Next.js | 最新版 | 前端框架 | [frontend/package.json](file:///workspace/frontend/package.json) |
| Docker | 最新版 | 容器化运行 | [docker/docker-compose.yaml](file:///workspace/docker/docker-compose.yaml) |

### 5.2 模型依赖

| 模型提供商 | 配置方式 | 用途 |
|-----------|----------|------|
| OpenAI | langchain_openai:ChatOpenAI | GPT系列模型 |
| Anthropic | langchain_anthropic:ChatAnthropic | Claude系列模型 |
| DeepSeek | langchain_deepseek:ChatDeepSeek | DeepSeek系列模型 |
| Codex CLI | deerflow.models.openai_codex_provider:CodexChatModel | Codex模型 |
| Claude Code | deerflow.models.claude_provider:ClaudeChatModel | Claude Code模型 |

## 6. 项目运行方式

### 6.1 配置

1. **克隆DeerFlow仓库**

   ```bash
   git clone https://github.com/bytedance/deer-flow.git
   cd deer-flow
   ```

2. **生成本地配置文件**

   从项目根目录运行：

   ```bash
   make config
   ```

   此命令基于提供的示例模板创建本地配置文件。

3. **配置首选模型**

   编辑`config.yaml`并定义至少一个模型：

   ```yaml
   models:
     - name: gpt-4                       # 内部标识符
       display_name: GPT-4               # 人类可读名称
       use: langchain_openai:ChatOpenAI  # LangChain类路径
       model: gpt-4                      # API的模型标识符
       api_key: $OPENAI_API_KEY          # API密钥（推荐：使用环境变量）
       max_tokens: 4096                  # 每个请求的最大token数
       temperature: 0.7                  # 采样温度
   ```

4. **设置API密钥**

   选择以下方法之一：

   - 选项A：编辑项目根目录中的`.env`文件（推荐）

     ```bash
     TAVILY_API_KEY=your-tavily-api-key
     OPENAI_API_KEY=your-openai-api-key
     # OpenRouter也使用OPENAI_API_KEY
     INFOQUEST_API_KEY=your-infoquest-api-key
     ```

   - 选项B：在shell中导出环境变量

     ```bash
     export OPENAI_API_KEY=your-openai-api-key
     ```

   - 选项C：直接编辑`config.yaml`（不推荐用于生产环境）

### 6.2 运行应用程序

#### 选项1：Docker（推荐）

**开发**（热重载，源代码挂载）：

```bash
make docker-init    # 拉取沙箱镜像（仅一次或镜像更新时）
make docker-start   # 启动服务（从config.yaml自动检测沙箱模式）
```

**生产**（本地构建镜像，挂载运行时配置和数据）：

```bash
make up     # 构建镜像并启动所有生产服务
make down   # 停止并移除容器
```

访问：http://localhost:2026

#### 选项2：本地开发

如果您更喜欢在本地运行服务：

1. **检查先决条件**：
   ```bash
   make check  # 验证Node.js 22+，pnpm，uv，nginx
   ```

2. **安装依赖**：
   ```bash
   make install  # 安装后端+前端依赖
   ```

3. **（可选）预拉取沙箱镜像**：
   ```bash
   # 如果使用Docker/基于容器的沙箱，推荐执行
   make setup-sandbox
   ```

4. **（可选）加载示例内存数据供本地查看**：
   ```bash
   python scripts/load_memory_sample.py
   ```

5. **启动服务**：
   ```bash
   make dev
   ```

6. **访问**：http://localhost:2026

### 6.3 高级配置

#### 沙箱模式

DeerFlow支持多种沙箱执行模式：
- **本地执行**（直接在主机上运行沙箱代码）
- **Docker执行**（在隔离的Docker容器中运行沙箱代码）
- **Kubernetes Docker执行**（通过provisioner服务在Kubernetes pod中运行沙箱代码）

#### MCP服务器

DeerFlow支持可配置的MCP服务器和技能来扩展其功能。对于HTTP/SSE MCP服务器，支持OAuth令牌流（`client_credentials`，`refresh_token`）。

#### IM通道

DeerFlow支持从消息应用接收任务。配置后通道会自动启动 - 不需要任何公共IP。

支持的通道：
- Telegram（Bot API，长轮询）
- Slack（Socket Mode）
- Feishu / Lark（WebSocket）

## 7. 安全注意事项

### 部署不当可能带来安全风险

DeerFlow具有关键的高权限功能，包括**系统命令执行、资源操作和业务逻辑调用**，默认设计为**部署在本地可信环境中（仅通过127.0.0.1环回接口访问）**。如果在不受信任的环境中部署代理，可能会引入安全风险，包括：

- **未授权的非法调用**：代理功能可能被未授权的第三方或恶意互联网扫描器发现，触发批量未授权请求，执行高风险操作，如系统命令和文件读写，可能导致严重的安全后果。
- **合规和法律风险**：如果代理被非法调用来进行网络攻击、数据盗窃或其他非法活动，可能导致法律责任和合规风险。

### 安全建议

**注意：我们强烈建议在本地可信网络环境中部署DeerFlow。** 如果需要跨设备或跨网络部署，必须实施严格的安全措施，例如：

- **IP白名单**：使用`iptables`，或部署具有访问控制列表（ACL）的硬件防火墙/交换机，**配置IP白名单规则**，拒绝来自所有其他IP地址的访问。
- **认证网关**：配置反向代理（如nginx）并**启用强预认证**，阻止任何未认证的访问。
- **网络隔离**：在可能的情况下，将代理和可信设备放在**同一专用VLAN**中，与其他网络设备隔离。
- **保持更新**：继续关注DeerFlow的安全功能更新。

## 8. 项目维护与贡献

### 贡献指南

我们欢迎贡献！请参阅[CONTRIBUTING.md](file:///workspace/CONTRIBUTING.md)了解开发设置、工作流程和指南。

### 回归测试

回归测试包括Docker沙箱模式检测和provisioner kubeconfig路径处理测试，位于`backend/tests/`中。

### 安全更新

Gateway工件服务现在强制将活动Web内容类型（`text/html`，`application/xhtml+xml`，`image/svg+xml`）作为附件下载，而不是内联渲染，减少了生成工件的XSS风险。

## 9. 许可证

此项目是开源的，可在[MIT许可证](file:///workspace/LICENSE)下使用。

## 10. 致谢

DeerFlow建立在开源社区的出色工作之上。我们深深感谢所有项目和贡献者，他们的努力使DeerFlow成为可能。

我们要特别感谢以下项目的宝贵贡献：

- **[LangChain](https://github.com/langchain-ai/langchain)**：他们出色的框架为我们的LLM交互和链提供动力，实现了无缝集成和功能。
- **[LangGraph](https://github.com/langchain-ai/langgraph)**：他们对多代理编排的创新方法在实现DeerFlow复杂工作流方面发挥了重要作用。

这些项目展示了开源协作的变革力量，我们很自豪能在它们的基础上构建。

### 主要贡献者

由衷感谢`DeerFlow`的核心作者，他们的愿景、热情和奉献精神使这个项目得以实现：

- **[Daniel Walnut](https://github.com/hetaoBackend/)**
- **[Henry Li](https://github.com/magiccube/)**

你们坚定不移的承诺和专业知识是DeerFlow成功的驱动力。我们很荣幸能与你们一起踏上这段旅程。