# Lab 05: FAQ + 效率小技巧

> **主题：** Editor Actions、MCP 管理与排错、/upgrade-agent 配置迁移  
> **预计时间：** 20-25 分钟

---

## 前置条件

在开始之前，请确认以下环境已就绪：

| 项目 | 要求 | 检查命令 |
|------|------|----------|
| kiro-cli | 2.16.0 | `kiro-cli --version` |
| Kiro IDE | 1.0.242 | `kiro --version` |
| Node.js | >= 20 | `node --version` |
| 操作系统 | macOS | - |
| 演示项目 | ~/workshop-demo/todo-api | `ls ~/workshop-demo/todo-api/src/index.ts` |

### 环境验证

```bash
command -v kiro-cli && kiro-cli --version
command -v kiro && kiro --version
ls ~/workshop-demo/todo-api/src/index.ts
```

> **检查点：** kiro-cli 版本 2.16.0、Kiro IDE 版本 1.0.242，演示项目文件存在。

---

## Lab 5.1: Editor Actions 工作流

### 目标

学会在 Kiro IDE 中使用 Editor Actions（右键菜单），快速对选中代码进行提问、修复、优化和注释生成。

### 背景知识

- Editor Actions 是 **Kiro IDE 专属功能**（非 CLI）
- 选中代码后通过右键菜单触发
- 所有操作结果以 diff 形式呈现，接受前可以审阅

### 步骤

**第 1 步：打开 Kiro IDE 并加载演示项目**

```bash
kiro ~/workshop-demo/todo-api
```

等待 IDE 完全启动并加载项目。

📸 **截图点 1：** 截取 Kiro IDE 主界面，确认项目已加载。

**第 2 步：打开目标文件**

在 IDE 中打开 `src/index.ts`。

**第 3 步：选中一段代码**

用鼠标选中 `app.post('/todos', ...)` 整个路由处理函数（大约 8 行）。

**第 4 步：右键调出 Kiro 菜单**

右键点击选中区域，在上下文菜单中找到 **Kiro** 子菜单。

你应该看到以下选项：

- **Ask Kiro** - 携带选中代码自由提问
- **Fix Grammar / Spelling** - 修正文案
- **Write Comments / Docstring** - 生成注释或文档注释
- **Fix / Optimize this Code** - 给出修复或优化建议

📸 **截图点 2：** 截取右键菜单中的 Kiro 子菜单，显示所有 Editor Actions。

**第 5 步：使用 Write Comments / Docstring**

点击 **Write Comments / Docstring**。

等待 Agent 处理，你应该看到代码上方出现 diff 视图，新增了 JSDoc 或行内注释。

📸 **截图点 3：** 截取生成注释后的 diff 视图。

**第 6 步：审阅并接受修改**

- 检查生成的注释是否准确
- 确认没有不当内容
- 点击 **Accept** 接受修改

> ⚠️ **注意：** 接受修改前务必审阅 diff 并确认内容正确。"Optimize" 不等于性能一定提升。

**第 7 步：使用 Ask Kiro 自由提问**

重新选中同一段代码，右键 → Kiro → **Ask Kiro**。

在弹出的面板中输入：

```
这个 POST 端点有什么安全问题？如何加入输入验证？
```

📸 **截图点 4：** 截取 Ask Kiro 面板，确认选中代码作为引用上下文显示。

**第 8 步：使用 Fix / Optimize this Code**

选中 `todos` 数组和相关逻辑，右键 → Kiro → **Fix / Optimize this Code**。

观察 Agent 给出的优化建议（可能包括类型安全、错误处理等）。

📸 **截图点 5：** 截取优化建议的 diff 视图。

### 验证清单

- [ ] 右键菜单中能看到 Kiro 子菜单
- [ ] Ask Kiro 能携带选中代码作为上下文
- [ ] Write Comments 成功生成了注释
- [ ] Fix / Optimize 给出了代码改进建议
- [ ] 所有修改在接受前都以 diff 形式展示

---

## Lab 5.2: MCP 添加与状态排错

### 目标

学会使用 `kiro-cli mcp` 命令管理 MCP Server：添加、列出、检查状态，并排查常见启动故障。

### 背景知识

- MCP（Model Context Protocol）让 Agent 连接外部工具和数据源
- 配置文件位于项目的 `.kiro/settings/mcp.json` 或全局 `~/.kiro/settings/mcp.json`
- `kiro-cli mcp` 提供完整的命令行管理入口

### 步骤

**第 1 步：查看 MCP 帮助信息**

```bash
kiro-cli mcp --help
```

你应该看到类似以下输出：

```
Usage: kiro-cli mcp [command] [options]

Commands:
  add       Add a new MCP server
  list      List configured MCP servers
  status    Check MCP server status
  ...

Options:
  --help    Show help
```

📸 **截图点 6：** 截取 `kiro-cli mcp --help` 完整输出。

**第 2 步：查看当前 MCP 配置**

```bash
kiro-cli mcp list
```

如果你之前没有配置过 MCP，应该看到空列表或提示。

📸 **截图点 7：** 截取 `mcp list` 输出。

**第 3 步：添加一个 MCP Server**

我们来添加一个简单的 filesystem MCP server 作为示例：

```bash
kiro-cli mcp add
```

按照交互式提示填写：

| 提示 | 输入值 |
|------|--------|
| Server name | `filesystem` |
| Command | `npx` |
| Args | `-y @modelcontextprotocol/server-filesystem /tmp/mcp-test` |

> 💡 这个 server 允许 Agent 读写 `/tmp/mcp-test` 目录下的文件。

📸 **截图点 8：** 截取 `mcp add` 的交互过程。

**第 4 步：验证配置已生成**

```bash
cat .kiro/settings/mcp.json
```

你应该看到类似以下 JSON：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp/mcp-test"]
    }
  }
}
```

📸 **截图点 9：** 截取 `mcp.json` 文件内容。

**第 5 步：检查 MCP Server 状态**

```bash
kiro-cli mcp status
```

你应该看到类似以下输出：

```
MCP Server Status:
  filesystem    ● running (pid: 12345)
```

如果显示 `● error` 或 `● stopped`，进入排错流程（下一步）。

📸 **截图点 10：** 截取 `mcp status` 输出。

**第 6 步：排错流程（如果状态异常）**

常见问题排查顺序：

```bash
# 1. 确认命令路径正确
which npx

# 2. 检查 npx 能否正常执行该包
npx -y @modelcontextprotocol/server-filesystem --help

# 3. 检查目标目录是否存在
mkdir -p /tmp/mcp-test

# 4. 再次检查状态
kiro-cli mcp status
```

> 💡 **排错要点：**
> - 先运行 `kiro-cli mcp status` 获取状态
> - 核对命令路径、环境变量和日志
> - 检查配置作用域（项目级 vs 全局级）
> - 自动化脚本可使用 `--require-mcp-startup` 让失败显式退出

**第 7 步：在 Kiro IDE 中验证**

打开 Kiro IDE，在侧边栏找到 **MCP Servers** 入口，确认 `filesystem` server 显示为已连接。

📸 **截图点 11：** 截取 IDE 侧边栏中 MCP Servers 的状态显示。

### 验证清单

- [ ] `kiro-cli mcp --help` 显示了可用命令
- [ ] `kiro-cli mcp add` 成功添加了 server 配置
- [ ] `.kiro/settings/mcp.json` 文件已生成且内容正确
- [ ] `kiro-cli mcp status` 显示了 server 运行状态
- [ ] 了解了启动失败时的排错顺序

---

## Lab 5.3: /upgrade-agent 配置迁移

### 目标

学会使用 `/upgrade-agent` 命令将旧版 Agent 配置迁移到 V2+V3 通用格式，并使用 diagnostics 验证结果。

### 背景知识

- `/upgrade-agent` 是 V3 会话内的斜杠命令
- 扫描 `.kiro/agents/`（项目级）和 `~/.kiro/agents/`（全局级）
- 目标是升级为 V2+V3 通用配置（不是仅 V3）
- 修改前自动创建 `.json.bak` 备份
- 与 `kiro-cli agent migrate` 不同：后者是 profile 到 agent 的迁移

### 步骤

**第 1 步：确认当前有旧版 Agent 配置（可选）**

如果你之前使用过 Kiro Agent，检查是否有可升级的配置：

```bash
ls ~/.kiro/agents/ 2>/dev/null
ls ~/workshop-demo/todo-api/.kiro/agents/ 2>/dev/null
```

> 💡 如果没有旧配置，`/upgrade-agent` 会告诉你"没有需要升级的配置"。为了演示完整流程，我们可以先创建一个模拟的旧配置。

**第 2 步：创建模拟旧配置（如果需要）**

```bash
mkdir -p ~/workshop-demo/todo-api/.kiro/agents
cat > ~/workshop-demo/todo-api/.kiro/agents/code-reviewer.json << 'EOF'
{
  "name": "code-reviewer",
  "version": "1.0",
  "description": "Reviews code for best practices",
  "model": "gpt-5.6-luna",
  "instructions": "You are a code reviewer. Check for security issues, performance problems, and code style."
}
EOF
```

**第 3 步：启动 V3 会话**

```bash
cd ~/workshop-demo/todo-api
kiro-cli --v3
```

**第 4 步：运行 /upgrade-agent 查看概览**

在 V3 提示符中输入：

```
/upgrade-agent
```

你应该看到类似以下输出：

```
Agent Upgrade Summary:
  Found 1 agent configuration(s) that can be upgraded:
    - .kiro/agents/code-reviewer.json (v1 → universal)

Use /upgrade-agent run to perform the upgrade.
Use /upgrade-agent diagnostics to see detailed analysis.
```

📸 **截图点 12：** 截取 `/upgrade-agent` 的概览输出。

**第 5 步：运行 diagnostics 查看详细分析**

```
/upgrade-agent diagnostics
```

你应该看到类似以下输出：

```
Agent Diagnostics:
  code-reviewer.json
    ├── Capability tags:     ⚠ missing (will add defaults)
    ├── Permissions:         ⚠ legacy format (will convert)
    ├── Hooks:              ✓ none to convert
    └── Engine compatibility: v1 only → v2+v3 universal

Recommendations:
  - Review capability tags after upgrade
  - Test agent behavior in both v2 and v3 engines
```

📸 **截图点 13：** 截取 diagnostics 的详细分析。

**第 6 步：执行升级**

```
/upgrade-agent run
```

你应该看到类似：

```
Upgrading code-reviewer.json...
  ✓ Created backup: code-reviewer.json.bak
  ✓ Updated to universal v2+v3 format
  ✓ Added capability tags
  ✓ Converted permissions format

Upgrade complete. 1 file(s) upgraded.
```

📸 **截图点 14：** 截取 `/upgrade-agent run` 的执行结果。

**第 7 步：验证备份已创建**

退出 V3 会话后检查：

```bash
ls ~/workshop-demo/todo-api/.kiro/agents/
```

你应该看到：

```
code-reviewer.json
code-reviewer.json.bak
```

**第 8 步：对比升级前后的配置**

```bash
echo "=== 升级前（备份）==="
cat ~/workshop-demo/todo-api/.kiro/agents/code-reviewer.json.bak

echo ""
echo "=== 升级后 ==="
cat ~/workshop-demo/todo-api/.kiro/agents/code-reviewer.json
```

📸 **截图点 15：** 截取升级前后配置对比。

**第 9 步：再次运行 diagnostics 验证**

重新启动 V3 会话：

```bash
kiro-cli --v3
```

```
/upgrade-agent diagnostics
```

应该显示所有项目为 ✓ 状态。

📸 **截图点 16：** 截取升级后的 diagnostics 结果（全部通过）。

### 验证清单

- [ ] `/upgrade-agent` 正确识别了需要升级的配置
- [ ] `/upgrade-agent diagnostics` 显示了详细分析
- [ ] `/upgrade-agent run` 成功完成升级
- [ ] `.json.bak` 备份文件已创建
- [ ] 升级后的配置为 V2+V3 通用格式
- [ ] 再次 diagnostics 显示全部通过

---

## 总结与要点

| 功能 | 入口 | 关键操作 |
|------|------|----------|
| Editor Actions | IDE 右键菜单 | 选中代码 → 右键 → Kiro → 选择动作 |
| MCP 管理 | `kiro-cli mcp` | `add` / `list` / `status` |
| MCP 配置 | `.kiro/settings/mcp.json` | 项目级或全局级 JSON 配置 |
| /upgrade-agent | V3 会话内 | 查看 → diagnostics → run |
| Agent 备份 | 自动 | 升级前自动创建 `.json.bak` |

### 效率提示速查

| 需求 | 最快入口 | 方法 |
|------|----------|------|
| 选中代码即时处理 | IDE | Editor Actions / Ask Kiro |
| 长任务与多 Session | CLI | V3、resume、tangent |
| 团队知识复用 | IDE + CLI | 项目 `.kiro/` 资产 |
| 工具与平台连接 | CLI | MCP 管理命令、ACP |
| 切换任务减少串扰 | IDE / CLI | 新建 Session |
| 命令面板 | IDE | `Cmd+Shift+P`（以实际键位设置为准） |
| 工作区搜索 | IDE | `Cmd+Shift+F`（以实际键位设置为准） |

> ⚠️ **注意：** 快捷键可能被系统、用户或扩展覆盖。请在 Keyboard Shortcuts 中按命令名搜索确认实际键位，不要把某组键位当作固定契约。
