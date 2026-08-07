# Lab 01: CLI V3 核心操作

> **主题：** 启动 V3 会话、Context 管理、Tangent 旁路与批量模式  
> **预计时间：** 15-20 分钟

---

## 前置条件

在开始之前，请确认以下环境已就绪：

| 项目 | 要求 | 检查命令 |
|------|------|----------|
| kiro-cli | 2.16.0 | `kiro-cli --version` |
| Kiro IDE | 1.0.242 | `kiro --version` |
| Node.js | >= 20 | `node --version` |
| 操作系统 | macOS | - |

### 环境验证

打开终端（Terminal.app 或 iTerm2），逐条运行以下命令：

```bash
command -v kiro-cli
kiro-cli --version
kiro-cli --help-all
kiro-cli chat --help
```

> **检查点：** 你应该看到 `kiro-cli` 的路径（通常是 `~/.local/bin/kiro-cli`）和版本号 `2.16.0`。如果版本不对，请先更新 kiro-cli。

### 创建演示项目

为了让实验有操作对象，我们先创建一个简单的 Node.js 项目：

```bash
mkdir -p ~/workshop-demo/todo-api && cd ~/workshop-demo/todo-api
npm init -y
npm install express typescript @types/express @types/node
npx tsc --init
```

创建一个最小的入口文件：

```bash
mkdir src
cat > src/index.ts << 'EOF'
import express from 'express';

const app = express();
app.use(express.json());

interface Todo {
  id: number;
  title: string;
  done: boolean;
}

const todos: Todo[] = [];

app.get('/todos', (req, res) => {
  res.json(todos);
});

app.post('/todos', (req, res) => {
  const todo: Todo = {
    id: todos.length + 1,
    title: req.body.title,
    done: false,
  };
  todos.push(todo);
  res.status(201).json(todo);
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
EOF
```

> **检查点：** 运行 `ls src/index.ts`，确认文件存在。

---

## Lab 1.1: 启动 V3 会话并使用 /context show

### 目标

学会启动 CLI V3 引擎，并使用 `/context show` 了解当前上下文窗口的分类占比。

### 步骤

**第 1 步：进入演示项目目录**

```bash
cd ~/workshop-demo/todo-api
```

**第 2 步：启动 V3 会话**

```bash
kiro-cli --v3
```

> 💡 这是快捷入口。等效的完整写法是：
> ```bash
> kiro-cli chat --agent-engine v3
> ```

**第 3 步：等待 V3 启动完成**

你应该看到类似以下的提示符：

```
Welcome to Kiro CLI v2.16.0 (V3 engine)
Type your message or use /help for commands.

>
```

📸 **截图点 1：** 截取 V3 启动后的欢迎界面。

**第 4 步：发送一条简单提示词**

在提示符输入：

```
请阅读 src/index.ts 并总结这个 API 的功能。
```

等待 Agent 回复后继续。

**第 5 步：查看上下文窗口分类**

```
/context show
```

你应该看到类似以下的输出：

```
Context Window Usage:
  Context files    ███░░░░░░░  12%
  Tools            █████░░░░░  22%
  Kiro responses   ████░░░░░░  18%
  Your prompts     █░░░░░░░░░   4%
  Available        ████████░░  44%
```

📸 **截图点 2：** 截取 `/context show` 的输出，注意各分类的百分比。

**第 6 步：查看工具 token 详情**

```
/tools
```

你应该看到逐工具的 schema token 估算（`~Tokens` 列）：

```
Tool Name              ~Tokens   Permissions
─────────────────────────────────────────────
read_file              ~250      allowed
write_file             ~320      ask
execute_command        ~180      ask
...
```

📸 **截图点 3：** 截取 `/tools` 输出前几行。

### 验证清单

- [ ] V3 会话成功启动，没有报错
- [ ] `/context show` 显示了 Context files、Tools、Kiro responses、Your prompts 等分类
- [ ] `/tools` 显示了各工具名称和估算 token 数

---

## Lab 1.2: 创建 Tangent 并使用 /tangent ls

### 目标

学会使用 Tangent（旁路会话）在不污染主会话的情况下进行探索性对话。

### 背景知识

- Tangent 是 **CLI V3 专属功能**
- 每个 tangent 继承分支点之前的历史，之后的对话与父会话隔离
- Tangent 隔离的是对话上下文，不会撤销已发生的文件写入

### 步骤

> 继续在 Lab 1.1 的 V3 会话中操作。如果已退出，用 `kiro-cli --v3` 重新启动并先发送一条消息。

**第 1 步：创建一个命名 Tangent**

```
/tangent auth-explore
```

你应该看到类似：

```
Created tangent: auth-explore
Now in: auth-explore
```

📸 **截图点 4：** 截取创建 tangent 的确认信息。

**第 2 步：在 Tangent 内进行探索**

```
如果要给这个 todo-api 加 JWT 认证，应该怎么设计？给我一个高层方案。
```

等待回复。这段对话只存在于 `auth-explore` tangent 中。

**第 3 步：再创建一个自动命名的 Tangent**

```
/tangent
```

你应该看到类似：

```
Created tangent: tangent-1
Now in: tangent-1
```

**第 4 步：打开会话树选择器**

```
/tangent ls
```

你应该看到类似以下的会话树结构：

```
Session Tree:
  ● root (main session)
    ├── auth-explore (2 messages)
    └── tangent-1 (current, 0 messages)
```

📸 **截图点 5：** 截取 `/tangent ls` 的会话树输出。

**第 5 步：返回主会话**

```
/tangent root
```

你应该看到：

```
Switched to: root
```

**第 6 步：验证主会话未被污染**

在主会话中输入：

```
我上次问了你什么？
```

> Agent 的回答应该只涉及 Lab 1.1 中的内容（阅读 src/index.ts），而不包含 JWT 认证相关讨论。

📸 **截图点 6：** 截取验证主会话隔离性的对话。

### 验证清单

- [ ] 成功创建命名 tangent `auth-explore`
- [ ] 成功创建自动命名的 tangent
- [ ] `/tangent ls` 显示了完整会话树
- [ ] `/tangent root` 成功返回主会话
- [ ] 主会话中没有 tangent 中的对话痕迹

---

## Lab 1.3: --no-interactive 批量模式

### 目标

学会使用 `--no-interactive` 进行一次性批量任务执行，为后续脚本化和 CI 集成打基础。

### 步骤

**第 1 步：退出当前 V3 会话**

按 `Ctrl+C` 或输入 `/exit` 退出。

**第 2 步：运行批量模式命令**

```bash
cd ~/workshop-demo/todo-api
kiro-cli chat --no-interactive "请阅读 src/index.ts，列出所有 API 端点的方法和路径，以 markdown 表格输出。"
```

> 💡 注意：
> - 提示词是命令的位置参数 `[INPUT]`，不需要 `--prompt` 标志
> - `--no-interactive` 模式下 Agent 会完成任务后自动退出
> - 检查退出码：`echo $?`（0 = 成功）

你应该看到类似以下输出：

```
| 方法 | 路径 | 功能 |
|------|------|------|
| GET  | /todos | 获取所有待办事项 |
| POST | /todos | 创建新待办事项 |

Exit code: 0
```

📸 **截图点 7：** 截取批量模式的完整输出。

**第 3 步：检查退出码**

```bash
echo $?
```

应该输出 `0`。

**第 4 步：尝试带模型参数的批量模式**

```bash
kiro-cli chat --no-interactive --model gpt-5.6-luna "用一句话总结 src/index.ts 的功能。"
```

📸 **截图点 8：** 截取指定模型的批量输出。

**第 5 步：使用 /compact 压缩上下文（交互模式演示）**

重新启动一个 V3 会话来演示 `/compact`：

```bash
kiro-cli --v3
```

发送几条消息后（或者继续 Lab 1.1 的会话）：

```
/compact
```

你应该看到类似：

```
Compacted conversation history.
Earlier messages summarized to save context space.
```

📸 **截图点 9：** 截取 `/compact` 执行后的确认输出。

### 验证清单

- [ ] `--no-interactive` 模式成功执行并自动退出
- [ ] 退出码为 `0`
- [ ] 可以通过位置参数传入提示词（不需要 `--prompt`）
- [ ] 可以组合 `--model` 等参数
- [ ] `/compact` 成功压缩了对话历史

---

## 总结与要点

| 命令/功能 | 作用 | 记忆要点 |
|-----------|------|----------|
| `kiro-cli --v3` | 启动 V3 引擎 | 等效于 `chat --agent-engine v3` |
| `/context show` | 查看上下文占比 | 是分类汇总，不是逐工具明细 |
| `/tools` | 查看逐工具 token 估算 | 配合 `/context show` 理解开销 |
| `/tangent <name>` | 创建/切换命名旁路 | 隔离对话，不撤销副作用 |
| `/tangent ls` | 查看会话树 | 可视化所有分支 |
| `/tangent root` | 返回主会话 | 从任意嵌套深度跳回 |
| `--no-interactive` | 批量一次性执行 | 适合脚本和 CI |
| `/compact` | 摘要压缩历史 | 有损操作，重要内容先存文件 |

> ⚠️ **注意：** Tangent 隔离的是对话上下文，不会撤销已发生的文件写入、Shell 命令或外部 API 副作用。重要约束应写入项目文档或 Spec，不要只依赖对话记忆。
