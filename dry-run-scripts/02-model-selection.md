# Lab 02: 模型选择与 Credit 经济学

> **主题：** 模型对比实测、Effort 参数调优、团队路由规则设计  
> **预计时间：** 20-25 分钟

---

## 前置条件

| 项目 | 要求 | 检查命令 |
|------|------|----------|
| kiro-cli | 2.16.0 | `kiro-cli --version` |
| Node.js | >= 20 | `node --version` |
| 演示项目 | todo-api | `ls ~/workshop-demo/todo-api/src/index.ts` |

> 如果还没有创建演示项目，请先完成 Lab 01 的前置条件部分。

### 确认可用模型列表

```bash
kiro-cli chat --list-models
```

你应该看到类似输出：

```
Available models:
  auto            1.00x  Models chosen by task for optimal usage
  gpt-5.6-luna    0.10x  Experimental preview of OpenAI GPT...
  gpt-5.6-terra   1.00x  Experimental preview of OpenAI GPT...
  gpt-5.6-sol     2.40x  Experimental preview of OpenAI GPT...
  claude-sonnet-5 1.30x  Claude Sonnet 5 model with 1M conte...
  claude-opus-4.8 2.20x  Claude Opus 4.8 model with 1M conte...
  claude-opus-5   2.20x  Experimental preview of Claude Opus...
```

📸 **截图点 1：** 截取 `--list-models` 输出。

---

## Lab 2.1: 同一 Prompt 对比 Luna vs Sol

### 目标

使用完全相同的提示词分别在 Luna 和 Sol 上执行，记录墙钟时间（wall clock）和 Credits 消耗，直观感受速度与成本差异。

### 准备测试提示词

我们使用以下固定提示词（创建 TypeScript JWT 验证函数）：

```
请为 TypeScript 项目创建一个 JWT 验证函数 verifyToken(token: string)，要求：
1. 验证签名（使用 HS256）
2. 检查是否过期（exp claim）
3. 返回 payload 或抛出明确的错误类型
4. 不使用任何第三方库，纯手工实现
请把代码写入 src/jwt-verify.ts。
```

### 步骤

**第 1 步：用 Luna 执行（计时开始）**

打开手机秒表或使用 `time` 命令：

```bash
cd ~/workshop-demo/todo-api
time kiro-cli chat --no-interactive --model gpt-5.6-luna "请为 TypeScript 项目创建一个 JWT 验证函数 verifyToken(token: string)，要求：1. 验证签名（使用 HS256）2. 检查是否过期（exp claim）3. 返回 payload 或抛出明确的错误类型 4. 不使用任何第三方库，纯手工实现。请把代码写入 src/jwt-verify.ts。"
```

执行完成后记录：
- 墙钟时间（`time` 输出的 real 行）
- Credits 消耗（在输出末尾或 summary 中查看）
- 生成代码行数：`wc -l src/jwt-verify.ts`

📸 **截图点 2：** 截取 Luna 执行的完整输出和时间。

**第 2 步：清理产物**

```bash
rm -f src/jwt-verify.ts
```

**第 3 步：用 Sol 执行（计时开始）**

```bash
time kiro-cli chat --no-interactive --model gpt-5.6-sol "请为 TypeScript 项目创建一个 JWT 验证函数 verifyToken(token: string)，要求：1. 验证签名（使用 HS256）2. 检查是否过期（exp claim）3. 返回 payload 或抛出明确的错误类型 4. 不使用任何第三方库，纯手工实现。请把代码写入 src/jwt-verify.ts。"
```

执行完成后记录：
- 墙钟时间
- Credits 消耗
- 生成代码行数：`wc -l src/jwt-verify.ts`

📸 **截图点 3：** 截取 Sol 执行的完整输出和时间。

**第 4 步：填写对比表**

| 指标 | GPT-5.6 Luna (0.10x) | GPT-5.6 Sol (2.40x) |
|------|----------------------|---------------------|
| 墙钟时间 | ____s | ____s |
| Credits 消耗 | ____ | ____ |
| 代码行数 | ____ 行 | ____ 行 |
| 主观质量 | /6 | /6 |

> 参考基线（Workshop 实测数据）：Luna 约 28.8s / 0.03 Credits / 82行 / 6/6；Sol 约 53.2s / 1.11 Credits / 102行 / 6/6

### 验证清单

- [ ] 两次执行使用了完全相同的提示词
- [ ] 记录了墙钟时间和 Credits
- [ ] 直观感受到 Luna 速度优势和 Sol 输出更完整

---

## Lab 2.2: --effort low vs --effort high 对比

### 目标

了解 `--effort` 参数对推理深度和 token 消耗的影响。

### 背景知识

`--effort` 控制模型的推理投入程度：

| 级别 | 适用场景 |
|------|----------|
| `low` | 简单补全、格式化、文件重命名 |
| `medium` | 一般功能开发（默认） |
| `high` | 复杂逻辑、架构设计 |
| `xhigh` | 深度推理、安全审计 |
| `max` | 最大推理深度，token 消耗最高 |

### 步骤

**第 1 步：清理上一个实验的产物**

```bash
cd ~/workshop-demo/todo-api
rm -f src/jwt-verify.ts
```

**第 2 步：使用 --effort low 执行**

```bash
time kiro-cli chat --no-interactive --model gpt-5.6-sol --effort low "请为 src/index.ts 的 POST /todos 端点添加输入校验：title 必须非空且长度不超过 100 字符。直接修改 src/index.ts。"
```

记录：墙钟时间 = ____s，Credits = ____

📸 **截图点 4：** 截取 effort low 的输出。

**第 3 步：恢复文件**

```bash
git checkout src/index.ts 2>/dev/null || true
```

> 如果没有用 git，可以重新创建文件（参考 Lab 01 前置条件）。

**第 4 步：使用 --effort high 执行**

```bash
time kiro-cli chat --no-interactive --model gpt-5.6-sol --effort high "请为 src/index.ts 的 POST /todos 端点添加输入校验：title 必须非空且长度不超过 100 字符。直接修改 src/index.ts。"
```

记录：墙钟时间 = ____s，Credits = ____

📸 **截图点 5：** 截取 effort high 的输出。

**第 5 步：对比分析**

| 指标 | --effort low | --effort high |
|------|-------------|---------------|
| 墙钟时间 | ____s | ____s |
| Credits | ____ | ____ |
| 实现完整度 | 基本/详细 | 基本/详细 |
| 是否包含错误处理 | 是/否 | 是/否 |
| 是否包含边界情况 | 是/否 | 是/否 |

### 验证清单

- [ ] 同一模型 + 同一提示词，仅 effort 不同
- [ ] 观察到 `high` 模式下响应更详细或推理更深
- [ ] 记录了时间和 Credits 差异

---

## Lab 2.3: 设计团队模型路由规则

### 目标

基于 Lab 2.1 和 2.2 的实测数据，为团队设计一套模型使用路由规则。

### 步骤

**第 1 步：启动 V3 会话进行讨论**

```bash
cd ~/workshop-demo/todo-api
kiro-cli --v3
```

**第 2 步：请 Agent 帮助设计路由规则**

```
根据以下团队情况，帮我设计一套模型路由规则：
- 团队 8 人，月预算 100 Credits
- 每天大约 20 次 CLI 调用
- 任务类型：60% 日常功能开发，25% bug 修复，10% 代码审查，5% 架构设计
- 要求：在不超预算的情况下最大化代码质量

请输出一个 markdown 表格，列出每种任务类型对应的推荐模型和 effort 级别。
```

📸 **截图点 6：** 截取 Agent 生成的路由规则表。

**第 3 步：在会话中切换模型验证**

```
/model
```

你应该看到交互式模型选择器。选择一个不同的模型。

然后尝试直接切换：

```
/model gpt-5.6-luna
```

你应该看到：

```
Model switched to: gpt-5.6-luna (0.10x)
```

📸 **截图点 7：** 截取 `/model` 切换的确认信息。

**第 4 步：用切换后的模型验证路由规则**

```
用 Luna 的视角评估一下：刚才设计的路由规则中，哪些任务分配给 Luna 是合理的？哪些可能质量不够？
```

### 验证清单

- [ ] 生成了包含任务类型、推荐模型、effort 的路由表
- [ ] 成功使用 `/model` 切换模型
- [ ] 理解了不同模型在成本和质量间的权衡

---

## 总结与要点

### 模型速查表

| 模型 ID | Credit 倍率 | 定位 | 推荐场景 |
|---------|-------------|------|----------|
| `gpt-5.6-luna` | 0.10x | 极速低成本 | 批量任务、CI、简单补全 |
| `gpt-5.6-terra` | 1.00x | 均衡中档 | 一般日常开发 |
| `gpt-5.6-sol` | 2.40x | 质量优先 | 复杂逻辑、日常主力 |
| `claude-sonnet-5` | 1.30x | 快速完整 | 功能开发平衡选 |
| `claude-opus-4.8` | 2.20x | 精炼设计 | 代码审查、重构 |
| `claude-opus-5` | 2.20x | 完整工程交付 | 高风险核心、安全组件 |

### 推荐路由策略

```
Luna 批量执行 -> 自动测试/静态检查 -> 失败或高风险升级 Sol -> 认证/加密核心由 Opus 5 复核
```

> ⚠️ **注意：** 模型列表和倍率会随版本更新变化。每次开始重要工作前先运行 `kiro-cli chat --list-models` 确认当前可用模型。不要从旧文档复制模型 ID。
