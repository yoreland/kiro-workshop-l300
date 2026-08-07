# Lab 04: Spec x PR 高效交付

> **主题：** 使用 Spec 进行结构化需求管理、自动执行任务、并发实施  
> **预计时间：** 25-30 分钟

---

## 前置条件

| 项目 | 要求 | 检查命令 |
|------|------|----------|
| kiro-cli | 2.16.0 | `kiro-cli --version` |
| Node.js | >= 20 | `node --version` |
| Git | 已初始化 | `git --version` |
| 演示项目 | todo-api | `ls ~/workshop-demo/todo-api/src/index.ts` |

### 为演示项目初始化 Git

```bash
cd ~/workshop-demo/todo-api
git init
git add .
git commit -m "initial: todo-api scaffold"
```

> Spec 执行会修改文件，使用 Git 方便回滚和对比。

---

## Lab 4.1: /spec new - 创建 Feature Spec

### 目标

使用 `/spec new` 创建一个 "Build a Feature" 类型的 Spec，逐步完成 requirements.md、design.md 和 tasks.md。

### 背景知识

Spec 的三阶段流程：
```
Requirements（需求与验收条件）
    -> Design（技术设计与接口）
        -> Tasks（可独立验证的任务清单）
```

产物目录结构：
```
.kiro/specs/<name>/
├── .config.kiro       # Spec 元数据
├── requirements.md    # 需求与验收条件
├── design.md          # 技术设计
└── tasks.md           # 任务清单
```

### 步骤

**第 1 步：启动 V3 Spec 模式**

```bash
cd ~/workshop-demo/todo-api
kiro-cli chat --v3 --mode spec
```

你应该看到进入 Spec 模式的提示：

```
Welcome to Kiro CLI v2.16.0 (V3 engine, spec mode)
Type your message or use /help for commands.

>
```

📸 **截图点 1：** 截取 Spec 模式启动界面。

**第 2 步：创建新 Spec**

```
/spec new todo-auth
```

系统会询问你要创建的 Spec 类型：

```
What kind of spec would you like to create?
  1. Build a Feature - Structured requirements, design and implementation tasks
  2. Fix a Bug - Investigate, analyze root cause and complete fix
  3. Quick Spec - Lightweight planning without full requirements formalization

Select (1-3):
```

输入 `1` 选择 **Build a Feature**。

📸 **截图点 2：** 截取 Spec 类型选择界面。

**第 3 步：输入需求描述**

系统会问你这个 Spec 要做什么。输入以下内容：

```
目标：为 Express API 增加 JWT 认证中间件与基于角色的访问控制（RBAC）。
非目标：本期不实现 SSO 和 Token 签发服务。
约束：Node 20、TypeScript strict、兼容现有路由结构。
验收条件：
1. 缺失/过期/签名错误的 Token 返回 401
2. 权限不足返回 403
3. 单元测试覆盖关键分支
4. 不得在日志中输出完整 Token
```

📸 **截图点 3：** 截取需求输入完成后的界面。

**第 4 步：评审 requirements.md**

Agent 会生成 `requirements.md`，然后等待你确认。仔细阅读内容，检查：
- 验收条件是否可测试
- 是否遗漏了异常情况
- 安全和性能要求是否覆盖

如果满意，输入确认（如 `looks good` 或按提示确认）。

📸 **截图点 4：** 截取生成的 requirements.md 内容。

**第 5 步：评审 design.md**

Agent 接下来会生成技术设计。检查：
- 接口定义是否清晰
- 数据流是否合理
- 安全设计（密钥管理等）是否到位

确认满意后继续。

📸 **截图点 5：** 截取生成的 design.md 内容。

**第 6 步：评审 tasks.md**

最后 Agent 生成任务清单。检查：
- 每个任务是否可独立验证
- 任务间的依赖关系是否明确
- 是否包含测试和完成定义

确认满意后，Spec 创建完成。

📸 **截图点 6：** 截取生成的 tasks.md 内容。

**第 7 步：检查生成的文件**

```bash
# 在另一个终端窗口中查看
ls -la ~/workshop-demo/todo-api/.kiro/specs/todo-auth/
cat ~/workshop-demo/todo-api/.kiro/specs/todo-auth/requirements.md
cat ~/workshop-demo/todo-api/.kiro/specs/todo-auth/design.md
cat ~/workshop-demo/todo-api/.kiro/specs/todo-auth/tasks.md
```

📸 **截图点 7：** 截取 specs 目录结构和文件内容。

### 验证清单

- [ ] 成功进入 V3 Spec 模式
- [ ] 选择了 "Build a Feature" 类型
- [ ] requirements.md 包含可测试的验收条件
- [ ] design.md 包含技术架构设计
- [ ] tasks.md 包含可独立验证的任务清单
- [ ] 四个文件都在 `.kiro/specs/todo-auth/` 目录下

---

## Lab 4.2: /spec run - 自动执行任务

### 目标

使用 `/spec run` 让 Agent 自动按顺序执行 tasks.md 中的所有任务，观察执行过程。

### 步骤

**第 1 步：确认当前 Git 状态干净**

在另一个终端：

```bash
cd ~/workshop-demo/todo-api
git add .kiro/
git commit -m "feat: add todo-auth spec"
git status
```

> 执行前建立检查点，方便回滚。

**第 2 步：列出可用 Specs**

在 V3 Spec 会话中：

```
/spec
```

你应该看到：

```
Available specs:
  todo-auth    Build a Feature    3 tasks
```

📸 **截图点 8：** 截取 Spec 列表。

**第 3 步：执行 Spec**

```
/spec run todo-auth
```

Agent 会开始自动执行 tasks.md 中的任务。你应该看到：

```
Starting execution of spec: todo-auth
Verifying tasks.md exists... OK
Executing task 1/3: ...
```

📸 **截图点 9：** 截取执行开始的界面。

**第 4 步：观察执行过程**

在执行过程中，注意观察：

1. **任务顺序** - Agent 是否按 tasks.md 中的顺序执行
2. **工具调用** - Agent 使用了哪些工具（文件读写、命令执行等）
3. **验证步骤** - Agent 是否在任务之间进行验证
4. **Credits 消耗** - 每个任务大约消耗多少

> 💡 如果需要中断执行，按 `Ctrl+C`。

📸 **截图点 10：** 截取执行过程中 Agent 工作的状态。

**第 5 步：查看执行结果**

执行完成后，检查产物：

```bash
# 在另一个终端
cd ~/workshop-demo/todo-api
git diff --stat
ls src/
```

你应该看到 Agent 创建的新文件和修改。

📸 **截图点 11：** 截取 `git diff --stat` 的输出。

**第 6 步：运行测试验证**

如果 Agent 创建了测试文件：

```bash
npm test 2>/dev/null || echo "测试命令需要配置"
```

📸 **截图点 12：** 截取测试结果。

### 验证清单

- [ ] `/spec` 正确列出了已有的 Spec
- [ ] `/spec run todo-auth` 开始自动执行
- [ ] 观察到 Agent 按顺序处理任务
- [ ] 执行后有新文件或修改产生
- [ ] 了解了执行过程中的 Credits 消耗

---

## Lab 4.3: 并发执行实验

### 目标

理解如何将 tasks.md 拆分为独立任务，使用多个 Session 并发实施。

### 背景知识

并发执行的前提：
- 任务之间没有文件级别的冲突
- 每个任务有独立的验证方式
- 使用 Git worktree 或分支隔离

```
┌────────────────┐   ┌──────────────────────────┐   ┌────────┐
│ Spec: tasks.md │ → │ 并发：Session A / B / C  │ → │ Merge  │
│ Task 1, 2, 3   │   │ 独立任务 + 独立验证      │   └────────┘
└────────────────┘   └──────────────────────────┘
```

### 步骤

**第 1 步：创建新的分支作为基线**

```bash
cd ~/workshop-demo/todo-api
git add .
git commit -m "checkpoint: before parallel experiment"
git checkout -b parallel-base
```

**第 2 步：创建工作分支 A（中间件实现）**

```bash
git checkout -b task-a-middleware parallel-base
```

在一个终端窗口启动 Session A：

```bash
kiro-cli chat --v3 --mode spec
```

然后恢复 Spec 并只执行特定任务：

```
/spec todo-auth
```

告诉 Agent 只执行任务 1：

```
请只执行 tasks.md 中的第 1 个任务（JWT 中间件实现），不要执行其他任务。
```

📸 **截图点 13：** 截取 Session A 的执行状态。

**第 3 步：创建工作分支 B（测试编写）**

打开**另一个终端窗口**：

```bash
cd ~/workshop-demo/todo-api
git checkout -b task-b-tests parallel-base
```

启动 Session B：

```bash
kiro-cli chat --v3 --mode spec
```

```
/spec todo-auth
```

```
请只执行 tasks.md 中的测试相关任务，不要执行实现部分。
```

📸 **截图点 14：** 截取 Session B 的执行状态。

**第 4 步：等待两个 Session 完成**

观察两个终端窗口的进度。

**第 5 步：合并结果**

```bash
git checkout parallel-base
git merge task-a-middleware --no-edit
git merge task-b-tests --no-edit
```

如果有冲突：

```bash
# 查看冲突文件
git diff --name-only --diff-filter=U

# 解决后
git add .
git commit -m "merge: parallel tasks"
```

📸 **截图点 15：** 截取合并后的 `git log --oneline` 输出。

**第 6 步：统一验证**

```bash
npm test 2>/dev/null || echo "运行测试"
npx tsc --noEmit 2>/dev/null || echo "类型检查"
```

📸 **截图点 16：** 截取最终验证结果。

### 验证清单

- [ ] 理解了并发执行需要任务边界清晰
- [ ] 使用 Git 分支隔离了不同任务
- [ ] 在多个终端窗口运行了独立 Session
- [ ] 最终合并并通过验证

---

## 总结与要点

### Spec 命令速查

| 命令 | 作用 |
|------|------|
| `kiro-cli chat --v3 --mode spec` | 启动 V3 Spec 模式 |
| `/spec` | 列出已有 Specs |
| `/spec new <name>` | 创建新 Spec |
| `/spec <name>` | 恢复已有 Spec |
| `/spec run <name>` | 自动执行全部任务 |

### Spec 类型

| 类型 | 适用场景 |
|------|----------|
| Build a Feature | 结构化需求、设计、任务（最完整） |
| Fix a Bug | 调查根因并修复 |
| Quick Spec | 轻量规划，跳过完整形式化 |

### 并发执行要点

1. **任务拆分** - 确保每个任务文件级别无冲突
2. **分支隔离** - 每个 Session 在独立分支上工作
3. **独立验证** - 每个任务有自己的测试和完成定义
4. **统一集成** - 合并后运行完整测试套件
5. **回滚准备** - 执行前建立 Git 检查点

### 注意事项

> ⚠️ **Spec 不会与代码实时同步。** 实现变化后需要人工或 Agent 回写 Spec 文档。
>
> ⚠️ **不要承诺固定完成时间。** 耗时取决于需求复杂度和评审深度。
>
> ⚠️ **团队应约定哪些 Spec 文件提交 Git。** 避免提交 session 日志、凭据或个人路径。
>
> ⚠️ **执行前务必建分支或检查点。** 保留工具审批，运行针对性测试并准备回滚。
