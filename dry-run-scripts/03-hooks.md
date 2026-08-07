# Lab 03: Hooks 自动化集成

> **主题：** 创建 Command Hook、Agent Hook、配置 Matcher 与超时安全  
> **预计时间：** 15-20 分钟

---

## 前置条件

| 项目 | 要求 | 检查命令 |
|------|------|----------|
| kiro-cli | 2.16.0 | `kiro-cli --version` |
| Kiro IDE | 1.0.242 | `kiro --version` |
| Node.js | >= 20 | `node --version` |
| 演示项目 | todo-api（含 package.json） | `ls ~/workshop-demo/todo-api/package.json` |

### 安装 lint 工具（用于 Lab 3.1）

```bash
cd ~/workshop-demo/todo-api
npm install --save-dev eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

在 `package.json` 的 `scripts` 中添加 lint 命令：

```bash
npm pkg set scripts.lint="eslint src/**/*.ts"
```

验证 lint 命令可用：

```bash
npm run lint
```

> 即使报 lint 错误也没关系，重要的是命令本身能执行。

---

## Lab 3.1: 创建 PostFileSave Command Hook（lint-on-save）

### 目标

创建一个在文件保存时自动运行 `npm run lint` 的 Command Hook。

### 背景知识

- Hook 文件位置：`<workspace>/.kiro/hooks/<name>.json`
- 使用 v1 JSON schema
- `command` 类型的 action 会直接执行本机命令

### 步骤

**第 1 步：创建 hooks 目录**

```bash
cd ~/workshop-demo/todo-api
mkdir -p .kiro/hooks
```

**第 2 步：创建 lint-on-save hook 文件**

```bash
cat > .kiro/hooks/lint-on-save.json << 'EOF'
{
  "version": "v1",
  "hooks": [
    {
      "name": "lint-on-save",
      "description": "保存 TypeScript 文件后自动运行 lint 检查",
      "trigger": "PostFileSave",
      "matcher": "\\.(ts|tsx)$",
      "action": {
        "type": "command",
        "command": "npm run lint -- --no-fix"
      },
      "timeout": 30,
      "enabled": false
    }
  ]
}
EOF
```

> 💡 **关键点：**
> - `matcher` 中的正则需要**双重转义**反斜杠（JSON 中 `\\` 表示一个 `\`）
> - `--no-fix` 确保只读检查，不会自动修改文件
> - `timeout: 30` 表示最多等待 30 秒
> - `enabled: false` 先关闭，评审后再启用

**第 3 步：验证 JSON 格式正确**

```bash
cat .kiro/hooks/lint-on-save.json | python3 -m json.tool
```

你应该看到格式化后的 JSON 输出，没有错误：

```json
{
    "version": "v1",
    "hooks": [
        {
            "name": "lint-on-save",
            "description": "保存 TypeScript 文件后自动运行 lint 检查",
            "trigger": "PostFileSave",
            "matcher": "\\.(ts|tsx)$",
            "action": {
                "type": "command",
                "command": "npm run lint -- --no-fix"
            },
            "timeout": 30,
            "enabled": false
        }
    ]
}
```

📸 **截图点 1：** 截取 JSON 验证通过的输出。

**第 4 步：启用 hook**

用你喜欢的编辑器打开文件，将 `"enabled": false` 改为 `"enabled": true`：

```bash
sed -i '' 's/"enabled": false/"enabled": true/' .kiro/hooks/lint-on-save.json
```

验证修改：

```bash
cat .kiro/hooks/lint-on-save.json | grep enabled
```

应该输出：

```
      "enabled": true
```

📸 **截图点 2：** 截取启用后的文件内容。

**第 5 步：在 Kiro IDE 中测试触发**

1. 用 Kiro IDE 打开 `~/workshop-demo/todo-api` 项目
2. 编辑 `src/index.ts`（随便加个空格）
3. 保存文件（Cmd+S）
4. 观察是否触发了 lint 命令

📸 **截图点 3：** 截取 IDE 中 hook 触发的效果。

### 验证清单

- [ ] `.kiro/hooks/lint-on-save.json` 文件存在且 JSON 格式正确
- [ ] `trigger` 为 `PostFileSave`
- [ ] `action.type` 为 `command`
- [ ] `matcher` 正则匹配 `.ts` 和 `.tsx` 文件
- [ ] 设置了 `timeout`

---

## Lab 3.2: 创建 PostFileSave Agent Hook（review-on-save）

### 目标

创建一个在文件保存时让 Agent 进行代码审查的 Agent Hook。

### 背景知识

- `agent` 类型的 action 会把 prompt 交给 Agent 处理
- Agent 可能产生模型消耗或进一步工具调用
- 适合需要语义理解的审查任务

### 步骤

**第 1 步：创建 review-on-save hook 文件**

```bash
cd ~/workshop-demo/todo-api
cat > .kiro/hooks/review-on-save.json << 'EOF'
{
  "version": "v1",
  "hooks": [
    {
      "name": "review-typescript-on-save",
      "description": "保存后提醒 Agent 检查类型安全和缺失测试",
      "trigger": "PostFileSave",
      "matcher": "\\.(ts|tsx)$",
      "action": {
        "type": "agent",
        "prompt": "请检查刚保存的文件，并指出类型错误和缺失测试。"
      },
      "enabled": false
    }
  ]
}
EOF
```

> 💡 **关键区别：**
> - `action.type` 是 `"agent"` 而不是 `"command"`
> - `action.prompt` 替代了 `action.command`
> - Agent hook 没有设置 timeout（Agent 任务时间不确定）

**第 2 步：验证 JSON 格式**

```bash
cat .kiro/hooks/review-on-save.json | python3 -m json.tool
```

📸 **截图点 4：** 截取 Agent Hook 的完整 JSON。

**第 3 步：查看当前所有 hooks**

```bash
ls -la .kiro/hooks/
```

你应该看到：

```
total 16
drwxr-xr-x  4 user  staff  128 Aug  3 14:00 .
drwxr-xr-x  3 user  staff   96 Aug  3 13:55 ..
-rw-r--r--  1 user  staff  312 Aug  3 13:56 lint-on-save.json
-rw-r--r--  1 user  staff  298 Aug  3 14:00 review-on-save.json
```

📸 **截图点 5：** 截取 hooks 目录列表。

**第 4 步：对比两种 Hook**

| 维度 | Command Hook | Agent Hook |
|------|-------------|------------|
| action.type | `command` | `agent` |
| 执行内容 | 运行本机命令 | 把 prompt 发给 Agent |
| 确定性 | 高（固定脚本） | 低（模型推理） |
| 资源消耗 | CPU + 固定时间 | Credits + 不确定时间 |
| 适用场景 | lint、测试、格式化 | 代码审查、解释、建议 |

**第 5 步：在 IDE 中测试 Agent Hook（可选）**

1. 将 `review-on-save.json` 中 `enabled` 改为 `true`
2. 在 Kiro IDE 中保存一个 `.ts` 文件
3. 观察 Agent 是否开始审查

> ⚠️ 注意：Agent Hook 会消耗 Credits。测试完后建议改回 `enabled: false`。

📸 **截图点 6：** 如果启用了 Agent Hook，截取 Agent 审查的输出。

### 验证清单

- [ ] `.kiro/hooks/review-on-save.json` 文件存在且 JSON 正确
- [ ] `action.type` 为 `agent`
- [ ] `action.prompt` 包含清晰的审查指令
- [ ] 理解 Command vs Agent Hook 的区别

---

## Lab 3.3: 添加 Matcher 和 Timeout 安全配置

### 目标

学会为 Hook 添加精细的文件匹配规则和超时保护，防止 Hook 失控。

### 背景知识

- `matcher` 使用正则表达式匹配触发文件的路径
- JSON 中正则的反斜杠需要双重转义：`\\.` 在 JSON 中写成 `\\\\.`，`\\d` 写成 `\\\\d`
- `timeout` 单位为秒，超时后 hook 会被终止
- 自动保存可能高频触发 Hook，需要考虑防抖

### 步骤

**第 1 步：创建一个多条件 Hook 文件**

```bash
cd ~/workshop-demo/todo-api
cat > .kiro/hooks/safe-hooks.json << 'EOF'
{
  "version": "v1",
  "hooks": [
    {
      "name": "test-on-save-src",
      "description": "保存 src 目录下的 TypeScript 文件时运行相关测试",
      "trigger": "PostFileSave",
      "matcher": "src/.*\\.(ts|tsx)$",
      "action": {
        "type": "command",
        "command": "npm test -- --passWithNoTests --findRelatedTests"
      },
      "timeout": 60,
      "enabled": false
    },
    {
      "name": "security-scan-on-create",
      "description": "新建文件时运行安全扫描",
      "trigger": "PostFileCreate",
      "matcher": "\\.(ts|tsx|js|jsx)$",
      "action": {
        "type": "command",
        "command": "npx eslint --rule 'no-eval: error' --no-eslintrc"
      },
      "timeout": 15,
      "enabled": false
    },
    {
      "name": "review-config-changes",
      "description": "配置文件修改时让 Agent 评估影响",
      "trigger": "PostFileSave",
      "matcher": "(tsconfig|package|eslint).*\\.json$",
      "action": {
        "type": "agent",
        "prompt": "配置文件已修改，请分析此次修改的影响范围和潜在风险。"
      },
      "timeout": 120,
      "enabled": false
    }
  ]
}
EOF
```

**第 2 步：验证 JSON 格式**

```bash
cat .kiro/hooks/safe-hooks.json | python3 -m json.tool
```

📸 **截图点 7：** 截取包含多个 hook 的完整 JSON。

**第 3 步：理解 Matcher 正则示例**

| Matcher 正则 | JSON 中的写法 | 匹配文件 |
|-------------|---------------|----------|
| `\.(ts\|tsx)$` | `"\\.(ts\|tsx)$"` | 所有 .ts 和 .tsx 文件 |
| `src/.*\.(ts\|tsx)$` | `"src/.*\\.(ts\|tsx)$"` | 仅 src/ 下的 TS 文件 |
| `(tsconfig\|package).*\.json$` | `"(tsconfig\|package).*\\.json$"` | tsconfig 和 package 相关 JSON |
| `__test__/.*\.test\.ts$` | `"__test__/.*\\.test\\.ts$"` | 测试文件 |

> 💡 **记忆口诀：** JSON 字符串中的 `\` 本身需要转义，所以正则中的 `\` 在 JSON 中变成 `\\`。

**第 4 步：超时安全最佳实践**

```bash
# 查看我们三个 hook 的超时设置
grep -A1 timeout .kiro/hooks/safe-hooks.json
```

| Hook 类型 | 推荐 timeout | 原因 |
|-----------|-------------|------|
| lint/格式化 | 15-30s | 通常秒级完成 |
| 单元测试 | 60-120s | 测试文件数量不确定 |
| Agent 审查 | 120-180s | 模型推理时间波动大 |
| 安全扫描 | 30-60s | 依赖网络可能慢 |

**第 5 步：查看所有可用触发器**

当前支持的触发器列表：

| 触发器 | 时机 |
|--------|------|
| `SessionStart` | 会话开始时 |
| `Stop` | 会话结束时 |
| `PreToolUse` | 工具调用前 |
| `PostToolUse` | 工具调用后 |
| `PreTaskExec` | 任务执行前 |
| `PostTaskExec` | 任务执行后 |
| `UserPromptSubmit` | 用户提交提示词时 |
| `PostFileCreate` | 文件创建后 |
| `PostFileSave` | 文件保存后 |
| `PostFileDelete` | 文件删除后 |
| `Manual` | 手动触发 |

**第 6 步：安全检查清单**

在启用任何 Hook 前，检查以下项目：

```bash
# 确认 hook 文件没有硬编码敏感信息
grep -r "token\|password\|secret\|key" .kiro/hooks/ || echo "OK: 未发现敏感信息"

# 确认命令是只读的（不会修改文件）
grep -r "command" .kiro/hooks/ | grep -v "no-fix\|--dry-run\|--check"
```

📸 **截图点 8：** 截取安全检查的输出。

### 验证清单

- [ ] `safe-hooks.json` 包含多个 hook，每个有不同的 matcher 和 timeout
- [ ] 理解 JSON 中正则双重转义的规则
- [ ] 为不同类型的 hook 设置了合理的 timeout
- [ ] 所有 hook 初始状态为 `enabled: false`
- [ ] 命令使用只读模式（`--no-fix`、`--passWithNoTests` 等）

---

## 总结与要点

### Hook 文件模板

```json
{
  "version": "v1",
  "hooks": [
    {
      "name": "hook-name",
      "description": "描述",
      "trigger": "PostFileSave",
      "matcher": "\\.(ts|tsx)$",
      "action": {
        "type": "command",
        "command": "your-command-here"
      },
      "timeout": 30,
      "enabled": false
    }
  ]
}
```

### 安全原则

1. **先 disabled 后 enabled** - 提交评审后再启用
2. **只读优先** - Command Hook 尽量用 `--no-fix`、`--check`、`--dry-run`
3. **设置超时** - 防止 Hook 卡死阻塞工作流
4. **精准 matcher** - 不要用 `.*` 匹配所有文件
5. **不泄漏敏感信息** - 不打印 token、Cookie、环境变量
6. **注意自动保存** - 高频触发 = 高频执行，评估 Credits 和性能影响

> ⚠️ Hook 的可用触发器和行为以 IDE/CLI 当前版本为准。建议创建后做一次最小触发测试，不要只相信 UI 显示"已启用"。
