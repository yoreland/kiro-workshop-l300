# Lab 08: Kiro Crew Agent Teams

> **主题：** 安装 Crew CLI、Chat 对话、Subagents 并行、Task Runner 自动执行、Schedule 定时任务、Memory/Lessons  
> **预计时间：** 30-40 分钟

---

## 前置条件

在开始之前，请确认以下环境已就绪：

| 项目 | 要求 | 检查命令 |
|------|------|----------|
| macOS | 最新稳定版 | `sw_vers` |
| Node.js | >= 20 | `node --version` |
| curl | 已安装 | `command -v curl` |
| 浏览器 | Chrome / Safari | - |
| 端口 5476 | 未被占用 | `lsof -i :5476` |

### 核心概念

Kiro Crew 是独立于 Kiro IDE 的 Agent 编排平台，提供：

| 能力 | 说明 |
|------|------|
| Chat | 独立会话，完整工具访问（文件、命令、Web、MCP） |
| Subagents | 并行执行多个隔离任务 |
| Task Runner | 长时间无人值守的自动化任务 |
| Schedule | 自然语言创建定时任务 |
| Memory | 自动积累经验（Lessons + Skills） |

---

## Lab 8.1: 安装 Crew

### 目标

完成 Kiro Crew CLI 的安装、初始化配置，并启动 Gateway 服务。

### 步骤

**第 1 步：一键安装 Crew CLI**

```bash
curl -fsSL https://download.crew.kiro.dev/cli.sh | sh
```

安装完成后，你应该看到类似：

```
✓ kirocrew installed to ~/.local/bin/kirocrew
```

> 💡 如果 `~/.local/bin` 不在 PATH 中，请按照安装脚本末尾的提示将其加入 shell 配置。

📸 **截图点 1：** 截取安装完成后的终端输出。

**第 2 步：运行交互式配置向导**

```bash
kirocrew setup
```

按照提示完成配置：

| 提示 | 建议选择 |
|------|----------|
| Authentication | 使用默认（AWS SSO 或 API Key） |
| Model provider | 使用默认 |
| Workspace path | 使用默认或指定 `~/workshop-demo` |

📸 **截图点 2：** 截取 `kirocrew setup` 的交互过程。

**第 3 步：验证安装健康状态**

```bash
kirocrew doctor
```

你应该看到所有检查项通过：

```
✓ CLI version: x.x.x
✓ Configuration: valid
✓ Authentication: connected
✓ Model access: available
✓ All checks passed
```

📸 **截图点 3：** 截取 `kirocrew doctor` 的输出，确认全部通过。

**第 4 步：启动 Gateway 服务**

```bash
kirocrew gateway
```

你应该看到类似：

```
Kiro Crew Gateway started
→ http://localhost:5476
```

> 💡 Gateway 启动后终端会被占用。保持此窗口运行，后续操作在新的终端 Tab 或浏览器中进行。

📸 **截图点 4：** 截取 Gateway 启动成功的输出。

**第 5 步：验证 Gateway 可访问**

在浏览器中打开：

```
http://localhost:5476
```

你应该看到 Kiro Crew 的 Web 界面。

📸 **截图点 5：** 截取浏览器中 Kiro Crew 的主界面。

### 验证清单

- [ ] `kirocrew` 命令可用
- [ ] `kirocrew setup` 配置完成无报错
- [ ] `kirocrew doctor` 所有检查项通过
- [ ] `kirocrew gateway` 启动成功
- [ ] 浏览器访问 `http://localhost:5476` 显示 Crew 界面

---

## Lab 8.2: 基础 Chat

### 目标

在 Crew Web 界面中创建 Chat 会话，发送任务并观察 Agent 的工具调用过程。

### 背景知识

- 每个 Chat Tab 是独立会话
- Agent 可访问文件系统、执行命令、浏览网页、调用 MCP 工具
- Prompt Optimizer（Cmd+Shift+Enter）可优化提示词质量

### 步骤

**第 1 步：创建新 Chat 会话**

在浏览器中打开 `http://localhost:5476`，点击 **New Chat** 或 `+` 按钮创建新会话。

📸 **截图点 6：** 截取新 Chat 界面。

**第 2 步：发送一个文件操作任务**

在 Chat 输入框中输入：

```
请在 ~/workshop-demo 目录下创建一个 hello-crew.md 文件，内容包括：
1. 当前系统时间
2. 当前目录结构
3. Node.js 版本信息
```

按 Enter 发送。

**第 3 步：观察工具调用**

观察 Agent 的执行过程，你应该能看到：

- Agent 自动调用 `execute_command` 获取系统信息
- Agent 调用 `write_file` 创建文件
- 每个工具调用前会有权限确认（或自动批准，取决于配置）

📸 **截图点 7：** 截取 Agent 执行工具调用的过程，注意工具名称和参数。

**第 4 步：验证结果**

在终端中确认文件已创建：

```bash
cat ~/workshop-demo/hello-crew.md
```

📸 **截图点 8：** 截取生成文件的内容。

**第 5 步：使用 Prompt Optimizer（可选）**

在输入框中输入一段简短的描述：

```
帮我写个脚本统计代码行数
```

按 **Cmd+Shift+Enter**（而非普通 Enter），观察提示词被优化后的效果。

📸 **截图点 9：** 截取 Prompt Optimizer 优化前后的对比。

### 验证清单

- [ ] 成功创建了新 Chat 会话
- [ ] Agent 正确调用了工具（execute_command、write_file 等）
- [ ] 文件 `~/workshop-demo/hello-crew.md` 已成功创建
- [ ] 文件内容包含系统时间、目录结构和 Node.js 版本
- [ ] 工具调用过程可见（非黑盒）

---

## Lab 8.3: Subagents 并行

### 目标

在 Chat 中请求并行研究多个主题，观察 Crew 自动生成 Subagents 并行执行。

### 背景知识

- 在 Chat 中要求"并行"或"同时"执行多个任务，Crew 会自动拆分为 Subagents
- 每个 Subagent 是隔离的执行单元
- Activity 面板实时显示每个 Subagent 的状态和耗时
- CLI 等效命令：`kirocrew spawn run "..."` / `kirocrew spawn run --async "..."`
- 默认并发 3-32 个 Subagent，30 分钟超时，2 分钟 stall 检测

### 步骤

**第 1 步：发送并行研究请求**

在 Chat 中输入：

```
请并行帮我研究以下三个主题，每个主题给出简要总结和优缺点对比：
1. Express.js vs Fastify vs Hono - Node.js Web 框架对比
2. PostgreSQL vs MySQL vs SQLite - 数据库选型对比
3. Docker vs Podman vs containerd - 容器运行时对比
```

按 Enter 发送。

**第 2 步：观察 Subagents 生成**

发送后，Crew 应自动将任务拆分为 3 个 Subagents。观察界面变化：

- 主 Chat 中会显示"正在创建并行任务"的提示
- 每个 Subagent 独立执行，互不影响

📸 **截图点 10：** 截取 Subagents 创建的提示信息。

**第 3 步：查看 Activity 面板**

在界面中找到 **Activity** 面板（通常在左侧或顶部导航），你应该看到：

| 任务 | 状态 | 耗时 |
|------|------|------|
| Web 框架对比 | running | 0:12 |
| 数据库选型对比 | running | 0:08 |
| 容器运行时对比 | running | 0:15 |

📸 **截图点 11：** 截取 Activity 面板，显示 3 个并行任务的实时状态。

**第 4 步：等待全部完成**

所有 Subagents 完成后，结果会汇总回主 Chat。你应该看到三个主题的对比分析。

📸 **截图点 12：** 截取汇总后的并行研究结果。

**第 5 步：CLI 方式验证（可选）**

在终端中尝试 CLI 方式：

```bash
kirocrew spawn run "列出当前目录下所有 .md 文件的文件名和行数"
```

查看正在运行的 spawn 列表：

```bash
kirocrew spawn list
```

📸 **截图点 13：** 截取 `kirocrew spawn list` 的输出。

### 验证清单

- [ ] 发送并行请求后 Crew 自动拆分为多个 Subagents
- [ ] Activity 面板显示了各 Subagent 的任务名、状态和耗时
- [ ] 所有 Subagents 完成后结果汇总回主 Chat
- [ ] 三个主题的研究结果内容独立且完整
- [ ] （可选）CLI `kirocrew spawn run` 和 `kirocrew spawn list` 正常工作

---

## Lab 8.4: Task Runner

### 目标

使用 Task Runner 创建一个 Markdown Spec，让 Crew 自动分解、执行、测试并设置 checkpoint。

### 背景知识

- Task Runner 设计用于 10+ 小时的无人值守任务
- 工作流：描述需求 → 生成 Spec → Run → 自动分解子任务 → 执行 → 测试 → 重试 → Checkpoint
- 单次运行最多 50 个子任务（MAX_TOTAL_TASKS=50）
- 最多 2 次 replan，自动检测循环
- 支持断点恢复

### 步骤

**第 1 步：打开 Projects 面板**

在 Crew Web 界面中找到 **Projects** 面板。

📸 **截图点 14：** 截取 Projects 面板的界面。

**第 2 步：创建任务描述**

点击创建新任务（或使用 Chat 发起），输入以下需求描述：

```
在 ~/workshop-demo/todo-api 目录中：
1. 为现有的 Express todo API 添加完整的单元测试
2. 使用 Jest 作为测试框架
3. 测试覆盖 GET /todos 和 POST /todos 两个端点
4. 包含正常情况和边界情况的测试用例
5. 确保所有测试通过
```

**第 3 步：查看生成的 Spec**

Task Runner 会先生成一个 Markdown Spec 文件，包含：

- 任务目标
- 分解后的子任务列表
- 成功标准
- 约束条件

📸 **截图点 15：** 截取自动生成的任务 Spec。

**第 4 步：确认并执行**

确认 Spec 内容合理后，点击 **Run** 开始执行。

**第 5 步：观察自动执行过程**

Task Runner 开始后，观察以下行为：

- 子任务逐个执行
- 每完成一个子任务设置 checkpoint
- 如果某步失败，自动重试（最多 2 次 replan）
- 进度条或百分比显示总体进展

📸 **截图点 16：** 截取 Task Runner 执行过程中的进度展示。

**第 6 步：查看 Checkpoint**

在执行过程中或完成后，查看 Checkpoint 列表。每个 Checkpoint 代表一个可恢复的状态点。

📸 **截图点 17：** 截取 Checkpoint 列表。

**第 7 步：验证执行结果**

任务完成后，在终端验证：

```bash
cd ~/workshop-demo/todo-api
ls __tests__/ 2>/dev/null || ls *.test.ts 2>/dev/null || ls *.spec.ts 2>/dev/null
npx jest --passWithNoTests 2>/dev/null || echo "查看生成的测试文件"
```

📸 **截图点 18：** 截取测试执行结果。

### 验证清单

- [ ] 成功在 Projects 面板中创建任务
- [ ] Task Runner 自动生成了 Markdown Spec
- [ ] 点击 Run 后任务开始自动分解执行
- [ ] 执行过程中可看到子任务进度和 Checkpoint
- [ ] 任务完成后测试文件已生成
- [ ] （加分）测试全部通过

---

## Lab 8.5: Schedule 定时任务

### 目标

用自然语言创建定时任务，观察 Schedule 面板中的任务配置。

### 背景知识

- 支持自然语言描述定时规则（如"每天早上 9 点"、"每周一下午 2 点"）
- 结果可以推送到 Dashboard、Slack 或 Telegram
- 可在 Chat 中直接创建，也可在 Schedule 面板中管理

### 步骤

**第 1 步：在 Chat 中创建定时任务**

在 Chat 中输入：

```
请帮我创建一个定时任务：每天早上 9 点检查 ~/workshop-demo 目录下所有项目的 git status，
汇总哪些项目有未提交的更改，生成报告保存到 ~/workshop-demo/daily-report.md
```

📸 **截图点 19：** 截取创建定时任务的 Chat 交互。

**第 2 步：确认任务创建**

Agent 应该回复确认信息，包含：

- 任务名称
- 执行频率（每天 09:00）
- 执行内容摘要

📸 **截图点 20：** 截取任务创建确认信息。

**第 3 步：查看 Schedule 面板**

在 Crew Web 界面中打开 **Schedule** 面板，确认刚创建的任务出现在列表中。

你应该看到类似：

| 任务名 | 频率 | 下次执行 | 状态 |
|--------|------|----------|------|
| Git Status 日报 | 每天 09:00 | 明天 09:00 | active |

📸 **截图点 21：** 截取 Schedule 面板中的任务列表。

**第 4 步：手动触发一次执行（测试）**

在 Schedule 面板中找到刚创建的任务，点击 **Run Now** 或在 Chat 中说：

```
请立即执行一次刚才创建的 git status 日报任务
```

📸 **截图点 22：** 截取手动触发执行后的结果。

**第 5 步：查看执行结果**

```bash
cat ~/workshop-demo/daily-report.md 2>/dev/null || echo "等待任务执行完成后检查"
```

📸 **截图点 23：** 截取生成的日报内容。

### 验证清单

- [ ] 通过自然语言成功创建了定时任务
- [ ] Schedule 面板中显示了新任务
- [ ] 任务频率和执行内容正确
- [ ] 手动触发执行成功
- [ ] 执行结果符合预期（生成了报告文件）

---

## Lab 8.6: Memory/Lessons

### 目标

通过纠正 Crew 的行为，验证 Lesson 被自动保存，并在新 Session 中生效。

### 背景知识

- **Lessons**：当你纠正 Agent 时，Crew 自动将修正记录为 Lesson（Markdown 文件）
- **Skills**：当 Agent 发现可复用的模式时，自动保存为 Skill
- Memory 跨会话和重启持久化
- 语义记忆使用进程内 Embedding 实现
- Lessons 和 Skills 文件可直接检查和编辑

### 步骤

**第 1 步：在 Chat 中触发一个可纠正的行为**

创建一个新 Chat 会话，输入：

```
请帮我写一个 TypeScript 函数，读取 JSON 文件并返回解析后的对象。
```

等待 Agent 回复。Agent 可能会生成一个没有错误处理的简单实现。

📸 **截图点 24：** 截取 Agent 的初始回复。

**第 2 步：纠正 Agent**

对 Agent 的回复提出修正：

```
不对，我们团队的规范要求：
1. 所有文件操作必须用 try-catch 包裹
2. 错误信息必须包含文件路径
3. 返回类型必须用 Result<T, Error> 模式而不是直接抛异常
请按这个规范重写。
```

等待 Agent 根据纠正重写代码。

📸 **截图点 25：** 截取纠正后 Agent 的新回复。

**第 3 步：确认 Lesson 被保存**

纠正后，Crew 应自动将这条规范保存为 Lesson。在 Chat 中确认：

```
你刚才学到了什么？请列出你保存的 lessons。
```

或者在终端中查看 Lesson 文件：

```bash
kirocrew snapshot 2>/dev/null
find ~/.kirocrew -name "*.md" -path "*/lessons/*" 2>/dev/null || \
find ~/.config/kirocrew -name "*.md" -path "*/lessons/*" 2>/dev/null || \
echo "请在 Crew 界面的 Memory 面板查看"
```

📸 **截图点 26：** 截取 Lesson 文件内容或 Memory 面板中的 Lesson 记录。

**第 4 步：创建新 Session 验证持久化**

关闭当前 Chat Tab，创建一个全新的 Chat 会话。

在新会话中输入：

```
请帮我写一个 TypeScript 函数，读取 YAML 配置文件并返回解析后的对象。
```

> 💡 这是一个类似但不同的任务。观察 Agent 是否自动应用了之前学到的规范（try-catch、错误包含路径、Result 模式）。

📸 **截图点 27：** 截取新 Session 中 Agent 的回复，确认 Lesson 生效。

**第 5 步：验证 Lesson 生效**

检查新回复是否包含：

- [x] try-catch 错误处理
- [x] 错误信息中包含文件路径
- [x] Result<T, Error> 返回模式

📸 **截图点 28：** 截取对比说明，突出 Lesson 已自动应用。

**第 6 步：查看和编辑 Memory 文件（可选）**

Lessons 和 Skills 都是普通 Markdown 文件，可直接编辑：

```bash
# 查看所有 lessons
find ~ -path "*kirocrew*lessons*" -name "*.md" 2>/dev/null | head -5

# 查看所有 skills
find ~ -path "*kirocrew*skills*" -name "*.md" 2>/dev/null | head -5
```

> 💡 你可以手动编辑这些文件来微调 Agent 的行为，或删除不需要的记忆。

📸 **截图点 29：** 截取 Memory 文件的目录结构。

### 验证清单

- [ ] Agent 接受了纠正并按新规范重写了代码
- [ ] Lesson 被自动保存（可在文件系统或 Memory 面板确认）
- [ ] 新 Session 中 Agent 自动应用了之前学到的规范
- [ ] Lesson 文件是可读的 Markdown 格式
- [ ] （可选）手动编辑 Lesson 文件后行为发生变化

---

## 总结与要点

### Crew 核心能力速览

| 功能 | 入口 | CLI 命令 | 说明 |
|------|------|----------|------|
| Gateway | 终端 | `kirocrew gateway` | 启动本地服务 → http://localhost:5476 |
| Chat | Web UI | - | 独立会话，完整工具访问 |
| Subagents | Chat / CLI | `kirocrew spawn run "..."` | 并行执行，隔离环境 |
| Task Runner | Projects 面板 | - | 长任务自动分解执行 |
| Schedule | Chat / Schedule 面板 | - | 自然语言定时任务 |
| Memory | 自动 | - | Lessons + Skills，跨会话持久化 |
| Snapshot | CLI | `kirocrew snapshot` | 状态备份与恢复 |

### CLI 常用命令

| 命令 | 作用 |
|------|------|
| `kirocrew setup` | 交互式初始化配置 |
| `kirocrew doctor` | 检查环境健康状态 |
| `kirocrew gateway` | 启动 Gateway 服务 |
| `kirocrew spawn run "..."` | 同步执行 Subagent 任务 |
| `kirocrew spawn run --async "..."` | 异步执行 Subagent 任务 |
| `kirocrew spawn list` | 查看运行中的 Subagents |
| `kirocrew snapshot` | 创建状态快照 |

### 关键限制

| 参数 | 值 |
|------|------|
| Task Runner 最大子任务数 | 50（MAX_TOTAL_TASKS） |
| Replan 最大次数 | 2 |
| Subagent 并发数 | 3-32 |
| Subagent 超时 | 30 分钟 |
| Stall 检测 | 2 分钟无进展 |

> ⚠️ **注意：** Crew 的工具调用（文件写入、命令执行、网络访问）都是真实操作。在生产环境中使用时，请确保理解每个操作的影响范围，并合理配置权限策略。
