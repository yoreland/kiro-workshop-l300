# Lab 07: Non-Dev 非技术人员实操

> **主题：** 本地 CSV 数据分析、Steering 定制、Excalidraw MCP 连接  
> **预计时间：** 20-30 分钟

---

## 前置条件

在开始之前，请确认以下环境已就绪：

| 项目 | 要求 | 检查命令 |
|------|------|----------|
| kiro-cli | 2.16.0 | `kiro-cli --version` |
| Kiro IDE | 1.0.242 | `kiro --version` |
| Node.js | >= 20（MCP server 需要） | `node --version` |
| 操作系统 | macOS | - |

### 环境验证

```bash
command -v kiro && kiro --version
command -v kiro-cli && kiro-cli --version
node --version
```

> **检查点：** Kiro IDE 版本 1.0.242，kiro-cli 版本 2.16.0。

### 核心理念

非技术人员使用 Kiro IDE 的工作流：

| 步骤 | 动作 | 说明 |
|------|------|------|
| 1 | 说目标 | 用自然语言描述想完成什么 |
| 2 | 给上下文 | Steering / Skill 补充规则与方法 |
| 3 | 审批执行 | 确认文件访问与外部工具调用 |
| 4 | 检查成果 | 复核摘要、图形或提案文件 |

> ⚠️ **Human-in-the-loop：** 非技术用户仍需理解并完成文件访问和工具调用的审批提示，确认数据是否敏感，并复核 Agent 生成的结果。

---

## Lab 7.1: 本地 CSV 数据分析

### 目标

用 Kiro IDE 的 Agentic Chat 读取本地 CSV 文件，让 Agent 自动分析并生成摘要，无需编写任何代码。

### 步骤

**第 1 步：创建工作目录**

```bash
mkdir -p ~/workshop-demo/non-dev-lab && cd ~/workshop-demo/non-dev-lab
```

**第 2 步：创建示例 CSV 文件**

```bash
cat > sales-data.csv << 'EOF'
日期,产品,数量,单价,金额,客户,地区
2024-01-05,云服务器 ECS,3,2800,8400,北京科技有限公司,华北
2024-01-08,对象存储 OSS,1,500,500,上海数据科技,华东
2024-01-12,云服务器 ECS,5,2800,14000,深圳创新科技,华南
2024-01-15,数据库 RDS,2,3500,7000,杭州互联网公司,华东
2024-01-18,CDN 加速,10,200,2000,广州媒体集团,华南
2024-01-22,云服务器 ECS,2,2800,5600,成都软件园,西南
2024-01-25,对象存储 OSS,3,500,1500,北京科技有限公司,华北
2024-01-28,安全中心,1,8000,8000,上海金融科技,华东
2024-02-01,云服务器 ECS,4,2800,11200,深圳创新科技,华南
2024-02-05,数据库 RDS,1,3500,3500,武汉教育科技,华中
2024-02-08,CDN 加速,5,200,1000,广州媒体集团,华南
2024-02-12,云服务器 ECS,1,2800,2800,成都软件园,西南
2024-02-15,对象存储 OSS,2,500,1000,杭州互联网公司,华东
2024-02-18,安全中心,2,8000,16000,北京科技有限公司,华北
2024-02-22,数据库 RDS,3,3500,10500,上海数据科技,华东
2024-02-25,云服务器 ECS,6,2800,16800,深圳创新科技,华南
2024-03-01,CDN 加速,8,200,1600,广州媒体集团,华南
2024-03-05,云服务器 ECS,2,2800,5600,武汉教育科技,华中
2024-03-08,对象存储 OSS,4,500,2000,成都软件园,西南
2024-03-12,安全中心,1,8000,8000,上海金融科技,华东
EOF
```

> 💡 这是一份模拟的云产品销售数据，包含日期、产品、数量、单价、金额、客户和地区。

📸 **截图点 1：** 截取 sales-data.csv 文件（可用 `head -5 sales-data.csv` 查看前几行）。

**第 3 步：用 Kiro IDE 打开工作目录**

```bash
kiro ~/workshop-demo/non-dev-lab
```

等待 IDE 完全启动。

📸 **截图点 2：** 截取 Kiro IDE 主界面，确认 non-dev-lab 目录已加载。

**第 4 步：打开 Agentic Chat**

在 IDE 侧边栏找到 Chat 面板（通常在右侧），确认处于 Agentic Chat 模式。

**第 5 步：发送分析请求**

在 Chat 中输入以下内容：

```
请阅读当前目录中的 sales-data.csv 文件，帮我分析这份销售数据。我想知道：
1. 数据的时间范围
2. 按产品分类的销售总额排名
3. 按地区分类的销售总额
4. 最大的单笔交易是什么
5. 复购最多的客户是哪家
```

**第 6 步：审批文件访问**

Agent 会请求读取 `sales-data.csv` 文件。当你看到权限审批提示时：

- 确认目标文件路径正确
- 确认数据不包含敏感信息
- 点击 **Allow** 批准访问

📸 **截图点 3：** 截取权限审批对话框。

**第 7 步：查看分析结果**

Agent 应该返回类似以下的摘要：

```
## 销售数据分析

### 1. 时间范围
2024-01-05 至 2024-03-12（约 2 个月）

### 2. 按产品销售总额排名
| 产品 | 销售总额 |
|------|----------|
| 云服务器 ECS | ¥64,400 |
| 安全中心 | ¥32,000 |
| 数据库 RDS | ¥21,000 |
| ...  | ... |

### 3. 按地区分类
| 地区 | 销售总额 |
|------|----------|
| 华南 | ¥... |
| 华东 | ¥... |
| ...  | ... |
```

📸 **截图点 4：** 截取 Agent 返回的完整分析结果。

**第 8 步：追问更多问题**

继续在 Chat 中输入：

```
请用 markdown 表格给我一个月度销售趋势对比，并给出下个月的销售建议。
```

📸 **截图点 5：** 截取追问后的分析结果。

### 验证清单

- [ ] 成功创建了 CSV 文件
- [ ] 在 Kiro IDE 中成功打开了项目
- [ ] Agent 正确请求了文件读取权限
- [ ] 审批后 Agent 成功读取并分析了 CSV 数据
- [ ] 分析结果包含时间范围、分类统计等信息
- [ ] 全程无需编写代码或公式

---

## Lab 7.2: 创建 Steering 文件

### 目标

创建项目 Steering 文件，让 Kiro 持续理解项目背景、输出规范和语言要求，减少每次重复解释。

### 背景知识

- Steering 像是给 Agent 的"工作指南"
- 放在项目 `.kiro/steering/` 目录下
- 可以定义：项目背景、技术栈、团队信息、术语表、输出格式、语言规则
- 对项目内所有会话生效

### 步骤

**第 1 步：确认在工作目录**

```bash
cd ~/workshop-demo/non-dev-lab
```

**第 2 步：创建 Steering 目录**

```bash
mkdir -p .kiro/steering
```

**第 3 步：创建项目背景 Steering 文件**

```bash
cat > .kiro/steering/project-context.md << 'EOF'
# 项目背景

## 团队信息
- 团队：AWS 解决方案架构部门
- 主要工作：云产品售前咨询、方案设计、客户演示
- 团队规模：15 人

## 业务术语
- ECS: 弹性计算服务（云服务器）
- OSS: 对象存储服务
- RDS: 关系型数据库服务
- CDN: 内容分发网络
- ARR: 年度经常性收入
- MRR: 月度经常性收入
- ACV: 年度合同价值

## 数据格式规范
- 金额单位：人民币（¥），千位分隔符
- 日期格式：YYYY-MM-DD
- 百分比：保留一位小数

## 输出偏好
- 默认使用中文回复
- 数据分析优先使用表格展示
- 摘要先给结论，再展开细节
- 图表说明使用结构化 markdown
EOF
```

📸 **截图点 6：** 截取 project-context.md 文件内容。

**第 4 步：创建语言规则 Steering 文件**

```bash
cat > .kiro/steering/chinese-language.md << 'EOF'
# 语言规则

## 回复语言
- 所有回复使用简体中文
- 技术术语保留英文原文，首次出现时附中文翻译
- 代码注释使用中文

## 写作风格
- 简洁直接，避免冗长解释
- 使用项目团队熟悉的术语（参见 project-context.md）
- 列表优于段落，表格优于文字描述

## 格式要求
- 标题使用中文
- 数字和英文之间加空格（如：共 15 个客户）
- 专有名词不翻译（如：AWS、Kiro、MCP）
EOF
```

📸 **截图点 7：** 截取 chinese-language.md 文件内容。

**第 5 步：验证 Steering 目录结构**

```bash
find .kiro -type f
```

应该看到：

```
.kiro/steering/project-context.md
.kiro/steering/chinese-language.md
```

**第 6 步：在 IDE 中验证 Steering 生效**

回到 Kiro IDE，在侧边栏找到 **Steering & Skills** 入口。

你应该看到刚创建的两个 Steering 文件已被识别。

📸 **截图点 8：** 截取 IDE 侧边栏中 Steering & Skills 的显示。

**第 7 步：测试 Steering 效果**

在 Chat 中发送一条新消息：

```
分析 sales-data.csv 中华北地区的表现
```

> 💡 注意观察：Agent 回复应该自动使用中文、使用表格展示、金额带 ¥ 符号和千位分隔符。这些都是 Steering 在起作用。

📸 **截图点 9：** 截取 Steering 生效后的回复，确认格式符合定义。

**第 8 步：对比无 Steering 的效果（可选）**

临时重命名 steering 目录来对比：

```bash
mv .kiro/steering .kiro/steering-backup
```

新建一个 Session，发送同样的问题，观察格式差异。

完成后恢复：

```bash
mv .kiro/steering-backup .kiro/steering
```

### 验证清单

- [ ] `.kiro/steering/` 目录已创建
- [ ] `project-context.md` 包含团队信息、术语和格式规范
- [ ] `chinese-language.md` 包含语言和写作规则
- [ ] IDE 侧边栏能识别 Steering 文件
- [ ] Agent 回复的格式符合 Steering 中定义的规范

---

## Lab 7.3: 连接 Excalidraw MCP

### 目标

通过 kiro-cli 或手动配置连接 Excalidraw MCP Server，让 Agent 能够用自然语言生成图形文件。

### 背景知识

- MCP（Model Context Protocol）让 Agent 连接外部工具
- Excalidraw MCP 允许通过自然语言描述来生成画板文件
- 连接后，Agent 可以在用户授权下调用 Excalidraw 工具

### 步骤

**第 1 步：确认在工作目录**

```bash
cd ~/workshop-demo/non-dev-lab
```

**第 2 步：方法一 - 使用 kiro-cli mcp add（推荐）**

```bash
kiro-cli mcp add
```

按照交互式提示填写：

| 提示 | 输入值 |
|------|--------|
| Server name | `excalidraw` |
| Command | `npx` |
| Args | `-y @anthropic/mcp-server-excalidraw` |

> 💡 如果交互式添加不成功，使用方法二手动配置。

📸 **截图点 10：** 截取 `mcp add` 的交互过程。

**第 3 步：方法二 - 手动编辑配置文件（备选）**

如果方法一不成功，手动创建配置：

```bash
mkdir -p .kiro/settings
cat > .kiro/settings/mcp.json << 'EOF'
{
  "mcpServers": {
    "excalidraw": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-excalidraw"]
    }
  }
}
EOF
```

📸 **截图点 11：** 截取 mcp.json 文件内容。

**第 4 步：验证 MCP 配置**

```bash
kiro-cli mcp list
```

你应该看到 excalidraw server 出现在列表中。

```bash
kiro-cli mcp status
```

确认状态为 running。

📸 **截图点 12：** 截取 `mcp list` 和 `mcp status` 的输出。

**第 5 步：在 IDE 中确认连接**

打开或刷新 Kiro IDE，在侧边栏 **MCP Servers** 部分确认 `excalidraw` 已连接。

📸 **截图点 13：** 截取 IDE 中 MCP Servers 显示 excalidraw 已连接。

**第 6 步：用自然语言生成图形**

在 Chat 中发送：

```
请用 Excalidraw 画一个简单的架构图：用户通过 CDN 访问前端，前端连接 API Gateway，API Gateway 连接 ECS 服务器集群，ECS 连接 RDS 数据库。每个组件用方框表示，用箭头连接。
```

**第 7 步：审批 MCP 工具调用**

Agent 会请求使用 Excalidraw MCP 工具。当你看到权限审批提示时：

- 确认工具名称和操作内容
- 点击 **Allow** 批准调用

📸 **截图点 14：** 截取 MCP 工具调用的权限审批对话框。

**第 8 步：查看生成结果**

Agent 完成后，你应该在工作目录中看到一个 `.excalidraw` 文件。

```bash
ls *.excalidraw 2>/dev/null || ls *.excalidraw.json 2>/dev/null
```

> 💡 生成的文件可以用 [excalidraw.com](https://excalidraw.com) 打开查看效果。

📸 **截图点 15：** 截取生成的 Excalidraw 文件（或在 excalidraw.com 打开后的效果）。

**第 9 步：迭代修改**

继续在 Chat 中说：

```
请在架构图中添加一个 OSS 对象存储组件，连接到 ECS，用于存放静态文件。
```

观察 Agent 是否能在已有文件基础上修改。

📸 **截图点 16：** 截取修改后的架构图。

### 验证清单

- [ ] MCP 配置文件已创建（`.kiro/settings/mcp.json`）
- [ ] `kiro-cli mcp list` 显示了 excalidraw server
- [ ] `kiro-cli mcp status` 显示 excalidraw 为 running
- [ ] IDE 侧边栏确认 MCP 已连接
- [ ] 通过自然语言成功生成了 Excalidraw 文件
- [ ] 审批流程正常工作（人在回路中）

---

## 总结与要点

### 能力矩阵

| 能力 | 作用 | 本实验涉及 |
|------|------|------------|
| **Steering** | 定制 Agent 行为的长期规则 | Lab 7.2 |
| **MCP Servers** | 连接外部工具，从"回答"走向"执行" | Lab 7.3 |
| **Agentic Chat** | 统一的自然语言入口 | Lab 7.1, 7.2, 7.3 |
| **Powers** | 扩展专业能力的打包方案 | 概念了解 |
| **Agent Skills** | 把方法固化为可复用的本地助手 | 概念了解 |

### IDE 侧边栏入口

| 入口 | 说明 |
|------|------|
| Specs | 功能规格文档管理 |
| Agent Hooks | 自动化触发器配置 |
| Steering & Skills | 项目定制规则与技能 |
| MCP Servers | 外部工具连接状态 |

### 非技术用户关键原则

1. **不需要先学编程** - 用自然语言说清目标即可
2. **上下文比指令重要** - Steering 让 Agent 理解背景，减少重复解释
3. **审批是你的责任** - 每次文件访问和工具调用都需确认
4. **结果需要复核** - Agent 生成的摘要、图形和文案都应人工检查
5. **迭代式工作** - 可以在 Chat 中持续追问和修改

> ⚠️ **安全提醒：** MCP Server 可能执行本机命令或访问外部系统。应固定版本、最小化环境变量与权限，并由懂技术的同事帮忙评审配置。
