# DeerFlow 技能系统与任务节点分析

## 概述

本文档详细分析DeerFlow项目如何根据用户问题动态调用技能（Skill）工具并生成任务节点（Task Node）的完整机制。

## 一、技能系统架构

### 1.1 技能文件结构

技能以`SKILL.md`文件形式存储在`skills/`目录下，分为公共技能和自定义技能：

```
skills/
├── public/                        # 公共技能（已提交到代码库）
│   ├── research/
│   │   └── SKILL.md
│   ├── report-generation/
│   │   └── SKILL.md
│   └── ...
└── custom/                        # 自定义技能（git忽略）
    └── user-installed/
        └── SKILL.md
```

### 1.2 技能加载流程

技能系统的核心实现在以下几个关键文件中：

#### 1.2.1 技能加载器 ([loader.py](file:///workspace/backend/packages/harness/deerflow/skills/loader.py))

核心函数`load_skills()`负责扫描并加载所有技能：

```python
def load_skills(skills_path: Path | None = None, use_config: bool = True, enabled_only: bool = False) -> list[Skill]:
    # 1. 确定技能目录路径
    # 2. 扫描public和custom目录
    # 3. 解析每个SKILL.md文件
    # 4. 从extensions_config.json加载启用状态
    # 5. 返回排序后的技能列表
```

#### 1.2.2 技能解析器 ([parser.py](file:///workspace/backend/packages/harness/deerflow/skills/parser.py))

核心函数`parse_skill_file()`负责解析单个技能文件：

```python
def parse_skill_file(skill_file: Path, category: str, relative_path: Path | None = None) -> Skill | None:
    # 1. 读取SKILL.md文件内容
    # 2. 提取YAML front matter（包含name、description、license等）
    # 3. 返回Skill对象
```

#### 1.2.3 技能类型 ([types.py](file:///workspace/backend/packages/harness/deerflow/skills/types.py))

`Skill`数据类定义了技能的结构：

```python
@dataclass
class Skill:
    name: str                    # 技能名称
    description: str             # 技能描述
    license: str | None          # 许可证
    skill_dir: Path             # 技能目录路径
    skill_file: Path            # SKILL.md文件路径
    relative_path: Path         # 相对于分类根目录的路径
    category: str               # 分类：'public'或'custom'
    enabled: bool = False        # 是否启用
    
    # 重要方法：
    - get_container_path(): 获取在容器中的路径
    - get_container_file_path(): 获取SKILL.md在容器中的路径
```

## 二、技能在系统提示词中的注入

### 2.1 技能提示词生成 ([prompt.py](file:///workspace/backend/packages/harness/deerflow/agents/lead_agent/prompt.py#L383-L424))

`get_skills_prompt_section()`函数负责将技能信息格式化并注入到代理的系统提示词中：

```python
def get_skills_prompt_section(available_skills: set[str] | None = None) -> str:
    # 1. 加载所有启用的技能
    skills = load_skills(enabled_only=True)
    
    # 2. 过滤可用技能（如果指定了available_skills）
    if available_skills is not None:
        skills = [skill for skill in skills if skill.name in available_skills]
    
    # 3. 生成<available_skills>部分，包含每个技能的：
    #    - <name>: 技能名称
    #    - <description>: 技能描述
    #    - <location>: SKILL.md在容器中的路径
    
    # 4. 返回完整的<skill_system>部分
    return f"""<skill_system>
You have access to skills that provide optimized workflows for specific tasks...
{skills_list}
</skill_system>"""
```

### 2.2 完整的系统提示词应用 ([prompt.py](file:///workspace/backend/packages/harness/deerflow/agents/lead_agent/prompt.py#L502-L552))

`apply_prompt_template()`函数将各种动态内容（包括技能）整合到系统提示词中：

```python
def apply_prompt_template(
    subagent_enabled: bool = False,
    max_concurrent_subagents: int = 3,
    *,
    agent_name: str | None = None,
    available_skills: set[str] | None = None
) -> str:
    # 1. 获取技能部分
    skills_section = get_skills_prompt_section(available_skills)
    
    # 2. 整合所有部分到SYSTEM_PROMPT_TEMPLATE
    prompt = SYSTEM_PROMPT_TEMPLATE.format(
        skills_section=skills_section,
        # 其他部分...
    )
    
    return prompt
```

### 2.3 系统提示词中的技能使用指南

在`SYSTEM_PROMPT_TEMPLATE`中，`<skill_system>`部分包含了详细的使用指南：

```xml
<skill_system>
You have access to skills that provide optimized workflows for specific tasks...

**Progressive Loading Pattern:**
1. When a user query matches a skill's use case, immediately call `read_file` on the skill's main file
2. Read and understand the skill's workflow and instructions
3. The skill file contains references to external resources under the same folder
4. Load referenced resources only when needed during execution
5. Follow the skill's instructions precisely

<available_skills>
    <skill>
        <name>Research</name>
        <description>Comprehensive web research...</description>
        <location>/mnt/skills/public/research/SKILL.md</location>
    </skill>
    <!-- 更多技能... -->
</available_skills>
</skill_system>
```

## 三、代理如何识别并调用技能

### 3.1 技能识别流程

当用户发送问题时，代理的思考和决策流程如下：

1. **分析用户问题**：代理首先分析用户的查询内容
2. **匹配技能**：在思考过程中，代理判断是否有技能适用于当前任务
3. **加载技能**：如果匹配到技能，代理使用`read_file`工具读取`SKILL.md`文件
4. **理解技能**：代理阅读并理解技能的工作流程和最佳实践
5. **执行任务**：代理按照技能的指导执行任务
6. **渐进式加载**：在执行过程中，代理根据需要加载技能引用的其他资源

### 3.2 技能调用示例

假设用户问："帮我研究一下2026年的AI趋势"，代理的响应流程可能是：

```python
# 思考：用户需要深度研究，这匹配Research技能
# → 首先读取Research技能文件

read_file("/mnt/skills/public/research/SKILL.md")

# 然后按照Research技能的指导执行：
# 1. 使用web_search搜索相关信息
# 2. 使用web_fetch获取详细内容
# 3. 整理和综合信息
# 4. 生成完整的研究报告
```

## 四、任务工具与任务节点生成

### 4.1 任务工具定义 ([task_tool.py](file:///workspace/backend/packages/harness/deerflow/tools/builtins/task_tool.py))

`task_tool`是一个异步工具，用于将任务委托给专门的子代理：

```python
@tool("task", parse_docstring=True)
async def task_tool(
    runtime: ToolRuntime[ContextT, ThreadState],
    description: str,           # 简短的任务描述（3-5个词）
    prompt: str,                # 给子代理的详细任务提示
    subagent_type: str,         # 子代理类型："general-purpose"或"bash"
    tool_call_id: Annotated[str, InjectedToolCallId],
    max_turns: int | None = None,
) -> str:
    """Delegate a task to a specialized subagent that runs in its own context."""
    
    # 1. 验证子代理类型
    available_subagent_names = get_available_subagent_names()
    config = get_subagent_config(subagent_type)
    
    # 2. 构建配置覆盖（包括技能部分）
    skills_section = get_skills_prompt_section()
    if skills_section:
        overrides["system_prompt"] = config.system_prompt + "\n\n" + skills_section
    
    # 3. 创建子代理执行器
    executor = SubagentExecutor(
        config=config,
        tools=tools,  # 排除task工具以防止递归嵌套
        ...
    )
    
    # 4. 启动后台执行
    task_id = executor.execute_async(prompt, task_id=tool_call_id)
    
    # 5. 发送任务开始事件到前端
    writer = get_stream_writer()
    writer({"type": "task_started", "task_id": task_id, "description": description})
    
    # 6. 轮询任务完成情况
    while True:
        result = get_background_task_result(task_id)
        
        # 检查新消息并发送task_running事件
        if current_message_count > last_message_count:
            for message in new_messages:
                writer({
                    "type": "task_running",
                    "task_id": task_id,
                    "message": message,
                    ...
                })
        
        # 检查任务状态
        if result.status == SubagentStatus.COMPLETED:
            writer({"type": "task_completed", "task_id": task_id, "result": result.result})
            cleanup_background_task(task_id)
            return f"Task Succeeded. Result: {result.result}"
        # ... 其他状态处理
```

### 4.2 子代理执行器 ([executor.py](file:///workspace/backend/packages/harness/deerflow/subagents/executor.py))

`SubagentExecutor`类负责在后台执行子代理：

#### 4.2.1 异步执行启动

```python
def execute_async(self, task: str, task_id: str | None = None) -> str:
    # 1. 创建初始待处理结果
    result = SubagentResult(
        task_id=task_id,
        trace_id=self.trace_id,
        status=SubagentStatus.PENDING,
    )
    
    # 2. 存储到全局任务字典
    with _background_tasks_lock:
        _background_tasks[task_id] = result
    
    # 3. 提交到调度线程池
    def run_task():
        # 更新状态为RUNNING
        # 提交到执行线程池并设置超时
        # 处理执行结果或超时
    _scheduler_pool.submit(run_task)
    
    return task_id
```

#### 4.2.2 子代理创建与执行

```python
def _create_agent(self):
    # 1. 创建聊天模型
    model_name = _get_model_name(self.config, self.parent_model)
    model = create_chat_model(name=model_name, thinking_enabled=False)
    
    # 2. 构建中间件
    middlewares = build_subagent_runtime_middlewares(lazy_init=True)
    
    # 3. 创建代理
    return create_agent(
        model=model,
        tools=self.tools,
        middleware=middlewares,
        system_prompt=self.config.system_prompt,
        state_schema=ThreadState,
    )

async def _aexecute(self, task: str, result_holder: SubagentResult | None = None) -> SubagentResult:
    # 1. 创建代理和初始状态
    agent = self._create_agent()
    state = self._build_initial_state(task)
    
    # 2. 使用stream而不是invoke获取实时更新
    final_state = None
    async for chunk in agent.astream(state, config=run_config, stream_mode="values"):
        final_state = chunk
        
        # 提取AI消息并添加到结果中
        messages = chunk.get("messages", [])
        if messages:
            last_message = messages[-1]
            if isinstance(last_message, AIMessage):
                # 转换为字典并避免重复
                message_dict = last_message.model_dump()
                if not is_duplicate:
                    result.ai_messages.append(message_dict)
    
    # 3. 提取最终结果
    # ... 处理最终消息
```

## 五、前端任务节点渲染与事件处理

### 5.1 任务组件 ([task.tsx](file:///workspace/frontend/src/components/ai-elements/task.tsx))

前端提供了一套任务相关的UI组件：

- `Task`: 可折叠的任务容器
- `TaskTrigger`: 任务标题触发器
- `TaskContent`: 任务内容区域
- `TaskItem`: 单个任务项
- `TaskItemFile`: 任务相关文件

```tsx
export const Task = ({ defaultOpen = true, className, ...props }: TaskProps) => (
  <Collapsible className={cn(className)} defaultOpen={defaultOpen} {...props} />
);

export const TaskTrigger = ({ children, className, title, ...props }: TaskTriggerProps) => (
  <CollapsibleTrigger asChild className={cn("group", className)} {...props}>
    {children ?? (
      <div className="text-muted-foreground hover:text-foreground flex w-full cursor-pointer items-center gap-2 text-sm transition-colors">
        <SearchIcon className="size-4" />
        <p className="text-sm">{title}</p>
        <ChevronDownIcon className="size-4 transition-transform group-data-[state=open]:rotate-180" />
      </div>
    )}
  </CollapsibleTrigger>
);
```

### 5.2 线程流钩子中的事件处理 ([hooks.ts](file:///workspace/frontend/src/core/threads/hooks.ts#L160-L174))

前端通过`useThreadStream`钩子处理来自后端的自定义事件：

```tsx
const thread = useStream<AgentThreadState>({
  // ... 其他配置
  onCustomEvent(event: unknown) {
    if (
      typeof event === "object" &&
      event !== null &&
      "type" in event &&
      event.type === "task_running"
    ) {
      const e = event as {
        type: "task_running";
        task_id: string;
        message: AIMessage;
      };
      // 更新子任务的最新消息
      updateSubtask({ id: e.task_id, latestMessage: e.message });
    }
  },
});
```

## 六、完整的端到端流程

让我们通过一个具体示例来展示整个流程：

### 6.1 用户请求

用户在前端输入："帮我创建一个现代化的个人网站，包括响应式设计和动画效果"。

### 6.2 后端处理流程

1. **LangGraph Server接收请求**
   - 创建或加载线程状态
   - 执行中间件链

2. **代理思考与决策**
   - 分析：这是一个复杂的网页设计任务
   - 匹配：发现有"web-page"技能可用
   - 决定：使用技能 + 子代理模式

3. **技能加载**
   ```python
   read_file("/mnt/skills/public/web-page/SKILL.md")
   ```

4. **任务委托**
   ```python
   task(
       description="Create personal website",
       prompt="Create a modern personal website...",
       subagent_type="general-purpose"
   )
   ```

5. **任务启动**
   - 后端发送`task_started`事件到前端
   - 前端显示任务开始的UI

6. **子代理执行**
   - 子代理按照技能指导工作
   - 子代理发送AI消息
   - 后端发送`task_running`事件
   - 前端更新任务节点内容

7. **任务完成**
   - 后端发送`task_completed`事件
   - 前端显示任务完成状态
   - 主代理合成最终结果

### 6.3 前端渲染流程

1. **接收事件**：`useThreadStream`捕获`task_started`、`task_running`、`task_completed`事件
2. **更新状态**：`updateSubtask`更新任务的最新消息
3. **渲染UI**：使用`Task`、`TaskTrigger`、`TaskContent`等组件渲染任务节点
4. **用户交互**：用户可以展开/折叠任务节点查看详情

## 七、关键设计特点

### 7.1 渐进式技能加载

- 技能不会一次性全部加载到上下文窗口
- 代理只在需要时才读取特定技能文件
- 技能引用的资源也是按需加载
- 这种设计减少了token消耗，提高了效率

### 7.2 任务节点的实时更新

- 使用SSE（Server-Sent Events）进行实时通信
- `task_running`事件包含子代理的每条AI消息
- 前端可以实时显示子代理的工作进度
- 用户体验流畅，不需要轮询

### 7.3 子代理的隔离执行

- 子代理在自己的上下文中运行
- 防止主对话被子代理的探索过程污染
- 子代理完成后，主代理可以干净地合成结果
- 支持并行执行多个子代理

### 7.4 技能与子代理的结合

- 子代理也可以访问技能系统
- 技能提示词会被注入到子代理的系统提示词中
- 这种组合提供了强大的分层能力

## 八、代码引用

以下是关键文件的链接，供进一步参考：

- [技能加载器](file:///workspace/backend/packages/harness/deerflow/skills/loader.py)
- [技能解析器](file:///workspace/backend/packages/harness/deerflow/skills/parser.py)
- [技能类型](file:///workspace/backend/packages/harness/deerflow/skills/types.py)
- [系统提示词生成](file:///workspace/backend/packages/harness/deerflow/agents/lead_agent/prompt.py)
- [任务工具](file:///workspace/backend/packages/harness/deerflow/tools/builtins/task_tool.py)
- [子代理执行器](file:///workspace/backend/packages/harness/deerflow/subagents/executor.py)
- [前端任务组件](file:///workspace/frontend/src/components/ai-elements/task.tsx)
- [前端线程流钩子](file:///workspace/frontend/src/core/threads/hooks.ts)
