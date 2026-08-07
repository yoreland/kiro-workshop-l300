# Lab 06: ACP 服务端 Harness

> **主题：** 搭建 ACP 客户端项目、运行 basic.ts 观察 JSON-RPC wire 输出、理解权限处理策略  
> **预计时间：** 25-35 分钟

---

## 前置条件

在开始之前，请确认以下环境已就绪：

| 项目 | 要求 | 检查命令 |
|------|------|----------|
| kiro-cli | 2.16.0 | `kiro-cli --version` |
| Node.js | >= 20 | `node --version` |
| npm | >= 10 | `npm --version` |
| TypeScript | 全局安装可选 | `npx tsc --version` |
| 操作系统 | macOS | - |

### 环境验证

```bash
kiro-cli --version
node --version
npm --version
kiro-cli acp --help
```

> **检查点：** 你应该看到 kiro-cli 2.16.0、Node >= 20，且 `kiro-cli acp --help` 显示 ACP 子命令参数。

---

## 核心概念

在开始实验前，理解 ACP 的架构：

```
┌──────────────────┐   stdin / stdout（NDJSON）   ┌──────────────────┐
│ 你的程序          │ ◄══════════════════════════► │  kiro-cli acp    │
│ ACP Client       │   JSON-RPC 2.0 双向请求      │  ACP Agent       │
└────────┬─────────┘                              └────────┬─────────┘
         │       权限裁决 / fs.read / fs.write             │
         └──────────────────► 工作目录 ◄───────────────────┘
```

**关键要点：**

- ACP 使用 stdio 上的双向 JSON-RPC 2.0
- SDK 使用 NDJSON framing（每条 UTF-8 消息一行）
- 集成五步流程：spawn → stream 转换 → 注册 handler → initialize → session/prompt

---

## Lab 6.1: 搭建最小 ACP 项目

### 目标

从零创建一个 Node.js + TypeScript 项目，安装 ACP SDK，配置好编译和运行环境。

### 步骤

**第 1 步：创建项目目录**

```bash
mkdir -p ~/workshop-demo/acp-lab && cd ~/workshop-demo/acp-lab
```

**第 2 步：创建 package.json**

```bash
cat > package.json << 'EOF'
{
  "name": "acp-lab",
  "version": "1.0.0",
  "description": "ACP Client Protocol 实验项目",
  "type": "module",
  "scripts": {
    "build": "tsc",
    "start": "node --no-warnings dist/basic.js",
    "dev": "tsc && node --no-warnings dist/basic.js"
  },
  "engines": {
    "node": ">=20.0.0"
  },
  "dependencies": {
    "@agentclientprotocol/sdk": "1.3.0"
  },
  "devDependencies": {
    "typescript": "^5.5.0",
    "@types/node": "^20.0.0"
  }
}
EOF
```

> 💡 **关键配置说明：**
> - `"type": "module"` 启用 ESM，SDK 需要
> - `@agentclientprotocol/sdk` 固定 1.3.0 版本
> - `--no-warnings` 避免 Node.js 实验性 API 的 warning 干扰输出

📸 **截图点 1：** 截取 package.json 内容。

**第 3 步：创建 tsconfig.json**

```bash
cat > tsconfig.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
EOF
```

> 💡 **关键配置说明：**
> - `"module": "Node16"` 配合 package.json 的 `"type": "module"`
> - `"target": "ES2022"` 支持 top-level await
> - `"rootDir": "src"` 源码放在 src/ 目录

📸 **截图点 2：** 截取 tsconfig.json 内容。

**第 4 步：安装依赖**

```bash
npm install
```

你应该看到依赖安装成功：

```
added XX packages in Xs
```

📸 **截图点 3：** 截取 npm install 输出，确认没有错误。

**第 5 步：创建源码目录**

```bash
mkdir -p src
```

**第 6 步：创建 basic.ts**

```bash
cat > src/basic.ts << 'EOF'
import { spawn } from "node:child_process";
import { Readable, Writable } from "node:stream";
import * as acp from "@agentclientprotocol/sdk";

const cwd = process.cwd();
const kiro = spawn("kiro-cli", ["acp"], {
  cwd,
  stdio: ["pipe", "pipe", "pipe"],
  env: { ...process.env },
});
kiro.stderr.on("data", (data) => console.error(String(data)));

// 顺序必须是：写给 agent 的流（stdin）、从 agent 读取的流（stdout）
// ⚠️ 顺序错误是最常见的 bug！
const stream = acp.ndJsonStream(
  Writable.toWeb(kiro.stdin!) as WritableStream<Uint8Array>,
  Readable.toWeb(kiro.stdout!) as ReadableStream<Uint8Array>,
);

const app = acp.client({ name: "my-orchestrator" })
  .onRequest(acp.methods.client.session.requestPermission,
    async ({ params }) => {
      // 安全默认值：拒绝所有权限请求
      // 生产代码应按工具、路径、命令和租户策略审批
      console.error("待审批工具：", params.toolCall?.title);
      return { outcome: { outcome: "cancelled" } };
    });

try {
  await app.connectWith(stream, async (ctx) => {
    await ctx.request(acp.methods.agent.initialize, {
      protocolVersion: acp.PROTOCOL_VERSION,
      clientCapabilities: {},
    });

    await ctx.buildSession(cwd).withSession(async (session) => {
      void session.prompt("检查项目并给出改进建议").catch(console.error);
      for (;;) {
        const msg = await session.nextUpdate();
        if (msg.kind === "stop") {
          console.log("done:", msg.stopReason);
          break;
        }
        const u = msg.update;
        if (u.sessionUpdate === "agent_message_chunk" &&
            u.content.type === "text") process.stdout.write(u.content.text);
      }
    });
  });
} finally {
  kiro.kill();
}
EOF
```

📸 **截图点 4：** 截取 src/basic.ts 文件完整内容。

**第 7 步：编译 TypeScript**

```bash
npm run build
```

你应该看到编译成功，没有错误输出：

```bash
# 验证编译产物
ls dist/basic.js dist/basic.js.map dist/basic.d.ts
```

📸 **截图点 5：** 截取编译成功的输出和 dist/ 目录内容。

**第 8 步：确认项目结构**

```bash
find . -not -path './node_modules/*' -not -path './.git/*' | sort
```

应该看到：

```
.
./dist
./dist/basic.d.ts
./dist/basic.d.ts.map
./dist/basic.js
./dist/basic.js.map
./node_modules
./package-lock.json
./package.json
./src
./src/basic.ts
./tsconfig.json
```

### 验证清单

- [ ] package.json 中 `type` 为 `module`，SDK 版本为 `1.3.0`
- [ ] tsconfig.json 中 `module` 为 `Node16`，`target` 为 `ES2022`
- [ ] `npm install` 无错误
- [ ] `npm run build` 编译成功，`dist/basic.js` 已生成
- [ ] 项目结构完整

---

## Lab 6.2: 运行 basic.ts 并观察 Wire 输出

### 目标

实际运行 ACP 客户端，观察 JSON-RPC 双向通信的 wire 输出，理解消息流转。

### 步骤

**第 1 步：确认在项目目录**

```bash
cd ~/workshop-demo/acp-lab
```

**第 2 步：运行 basic.ts**

```bash
npm run start
```

> 💡 等效命令：`node --no-warnings dist/basic.js`

你应该看到类似以下输出（stderr 和 stdout 混合显示）：

```
待审批工具： Read File
待审批工具： List Directory
done: end_turn
```

> ⚠️ **注意：** 因为我们的权限 handler 拒绝了所有请求（返回 `cancelled`），Agent 无法读取文件，会较快地结束会话。这是预期行为。

📸 **截图点 6：** 截取运行输出，注意 stderr 的权限请求和 stdout 的文本流。

**第 3 步：添加 Wire 调试日志**

为了看清 JSON-RPC 消息，我们创建一个带调试输出的版本：

```bash
cat > src/debug.ts << 'EOF'
import { spawn } from "node:child_process";
import { Readable, Writable } from "node:stream";
import * as acp from "@agentclientprotocol/sdk";

const cwd = process.cwd();
const kiro = spawn("kiro-cli", ["acp"], {
  cwd,
  stdio: ["pipe", "pipe", "pipe"],
  env: { ...process.env },
});
kiro.stderr.on("data", (data) => console.error("[kiro stderr]", String(data)));

// 包装 stdin 以打印发出的消息
const originalStdin = kiro.stdin!;
const debugWrite = new Writable({
  write(chunk, encoding, callback) {
    const text = chunk.toString().trim();
    if (text) {
      console.error("[→ agent]", text.substring(0, 200));
    }
    originalStdin.write(chunk, encoding, callback);
  },
});

// 监听 stdout 原始数据
kiro.stdout!.on("data", (data) => {
  const text = data.toString().trim();
  if (text) {
    for (const line of text.split("\n")) {
      if (line.trim()) {
        console.error("[← agent]", line.substring(0, 200));
      }
    }
  }
});

const stream = acp.ndJsonStream(
  Writable.toWeb(debugWrite) as WritableStream<Uint8Array>,
  Readable.toWeb(kiro.stdout!) as ReadableStream<Uint8Array>,
);

const app = acp.client({ name: "my-orchestrator" })
  .onRequest(acp.methods.client.session.requestPermission,
    async ({ params }) => {
      console.error("[permission]", JSON.stringify(params.toolCall?.title));
      return { outcome: { outcome: "cancelled" } };
    });

try {
  await app.connectWith(stream, async (ctx) => {
    console.error("[phase] initializing...");
    await ctx.request(acp.methods.agent.initialize, {
      protocolVersion: acp.PROTOCOL_VERSION,
      clientCapabilities: {},
    });
    console.error("[phase] initialized, creating session...");

    await ctx.buildSession(cwd).withSession(async (session) => {
      console.error("[phase] session created, sending prompt...");
      void session.prompt("列出当前目录的文件").catch(console.error);

      for (;;) {
        const msg = await session.nextUpdate();
        if (msg.kind === "stop") {
          console.error("[phase] stopped:", msg.stopReason);
          break;
        }
        const u = msg.update;
        if (u.sessionUpdate === "agent_message_chunk" &&
            u.content.type === "text") {
          process.stdout.write(u.content.text);
        }
      }
    });
  });
} finally {
  kiro.kill();
}
EOF
```

**第 4 步：编译并运行 debug 版本**

```bash
npm run build
node --no-warnings dist/debug.js 2>debug.log
```

> 💡 `2>debug.log` 把 stderr（调试信息）重定向到文件，stdout 只显示 Agent 的文本输出。

**第 5 步：查看 Wire 日志**

```bash
cat debug.log
```

你应该看到类似以下内容：

```
[phase] initializing...
[→ agent] {"jsonrpc":"2.0","id":1,"method":"agent/initialize","params":{...}}
[← agent] {"jsonrpc":"2.0","id":1,"result":{...}}
[phase] initialized, creating session...
[→ agent] {"jsonrpc":"2.0","id":2,"method":"agent/session/create","params":{...}}
[← agent] {"jsonrpc":"2.0","id":2,"result":{...}}
[phase] session created, sending prompt...
[→ agent] {"jsonrpc":"2.0","id":3,"method":"agent/session/prompt","params":{...}}
[← agent] {"jsonrpc":"2.0","method":"client/session/requestPermission","params":{...}}
[permission] "List Directory"
[→ agent] {"jsonrpc":"2.0","id":...,"result":{"outcome":{"outcome":"cancelled"}}}
[← agent] {"jsonrpc":"2.0","method":"session/update","params":{"sessionUpdate":"agent_message_chunk",...}}
[phase] stopped: end_turn
```

📸 **截图点 7：** 截取 debug.log 的内容，观察 JSON-RPC 消息交换顺序。

**第 6 步：理解消息流**

对照日志，确认以下流程：

| 步骤 | 方向 | 消息 |
|------|------|------|
| 1 | Client → Agent | `agent/initialize` |
| 2 | Agent → Client | initialize result |
| 3 | Client → Agent | `agent/session/create` |
| 4 | Agent → Client | session result |
| 5 | Client → Agent | `agent/session/prompt` |
| 6 | Agent → Client | `client/session/requestPermission` |
| 7 | Client → Agent | permission response |
| 8 | Agent → Client | `session/update` (agent_message_chunk) |
| 9 | Agent → Client | `session/update` (stop) |

### 验证清单

- [ ] `npm run start` 成功运行并输出了权限请求信息
- [ ] Agent 在权限被拒绝后正常结束（stopReason 为 `end_turn`）
- [ ] debug 版本显示了完整的 JSON-RPC 消息交换
- [ ] 能够识别 initialize → session → prompt → permission → update 流程

---

## Lab 6.3: 权限 Handler 策略

### 目标

理解并实现不同的权限处理策略：全部拒绝、全部允许、按规则审批。

### 背景知识

权限请求的响应格式：

```typescript
// 允许（选择某个 option）
{ outcome: { outcome: "selected", optionId: "allow_once" } }

// 拒绝
{ outcome: { outcome: "cancelled" } }
```

> ⚠️ **常见错误写法：**
> - ~~`{ granted: true }`~~ - 错误！
> - ~~自己生成 optionId~~ - 错误！optionId 必须取自 `params.options`

### 步骤

**第 1 步：创建带策略的版本**

```bash
cat > src/strategy.ts << 'EOF'
import { spawn } from "node:child_process";
import { Readable, Writable } from "node:stream";
import * as acp from "@agentclientprotocol/sdk";

const cwd = process.cwd();
const kiro = spawn("kiro-cli", ["acp"], {
  cwd,
  stdio: ["pipe", "pipe", "pipe"],
  env: { ...process.env },
});
kiro.stderr.on("data", (data) => console.error(String(data)));

const stream = acp.ndJsonStream(
  Writable.toWeb(kiro.stdin!) as WritableStream<Uint8Array>,
  Readable.toWeb(kiro.stdout!) as ReadableStream<Uint8Array>,
);

// ========================================
// 策略一：全部允许（仅限隔离沙箱环境！）
// ========================================
function allowAllStrategy({ params }: { params: any }) {
  console.error("[allow-all] 自动批准:", params.toolCall?.title);
  // 从 params.options 中找到 allow 选项
  const allowOption = params.options?.find(
    (opt: any) => opt.optionId === "allow_once" || opt.optionId === "allow_always"
  );
  if (allowOption) {
    return { outcome: { outcome: "selected" as const, optionId: allowOption.optionId } };
  }
  // 如果找不到 allow 选项，拒绝
  return { outcome: { outcome: "cancelled" as const } };
}

// ========================================
// 策略二：按规则审批（推荐生产使用）
// ========================================
function ruleBasedStrategy({ params }: { params: any }) {
  const title = params.toolCall?.title || "";
  const toolInput = params.toolCall?.input || {};

  // 只允许读操作
  if (title.includes("Read") || title.includes("List")) {
    console.error("[rule] 允许只读操作:", title);
    const allowOption = params.options?.find(
      (opt: any) => opt.optionId === "allow_once"
    );
    if (allowOption) {
      return { outcome: { outcome: "selected" as const, optionId: allowOption.optionId } };
    }
  }

  // 写操作和命令执行：拒绝
  console.error("[rule] 拒绝写入/执行:", title);
  return { outcome: { outcome: "cancelled" as const } };
}

// ========================================
// 选择策略（通过环境变量控制）
// ========================================
const STRATEGY = process.env.PERMISSION_STRATEGY || "deny-all";

const app = acp.client({ name: "my-orchestrator" })
  .onRequest(acp.methods.client.session.requestPermission,
    async (request) => {
      switch (STRATEGY) {
        case "allow-all":
          return allowAllStrategy(request);
        case "rule-based":
          return ruleBasedStrategy(request);
        default:
          console.error("[deny-all] 拒绝:", request.params.toolCall?.title);
          return { outcome: { outcome: "cancelled" as const } };
      }
    });

console.error(`[config] 权限策略: ${STRATEGY}`);

try {
  await app.connectWith(stream, async (ctx) => {
    await ctx.request(acp.methods.agent.initialize, {
      protocolVersion: acp.PROTOCOL_VERSION,
      clientCapabilities: {},
    });

    await ctx.buildSession(cwd).withSession(async (session) => {
      void session.prompt("检查项目并给出改进建议").catch(console.error);
      for (;;) {
        const msg = await session.nextUpdate();
        if (msg.kind === "stop") {
          console.log("\n--- done:", msg.stopReason, "---");
          break;
        }
        const u = msg.update;
        if (u.sessionUpdate === "agent_message_chunk" &&
            u.content.type === "text") process.stdout.write(u.content.text);
      }
    });
  });
} finally {
  kiro.kill();
}
EOF
```

📸 **截图点 8：** 截取 strategy.ts 中的策略代码。

**第 2 步：编译**

```bash
npm run build
```

**第 3 步：使用 deny-all 策略运行**

```bash
PERMISSION_STRATEGY=deny-all node --no-warnings dist/strategy.js
```

预期输出：

```
[config] 权限策略: deny-all
[deny-all] 拒绝: Read File
[deny-all] 拒绝: List Directory
done: end_turn
```

📸 **截图点 9：** 截取 deny-all 策略的运行结果。

**第 4 步：使用 rule-based 策略运行**

```bash
PERMISSION_STRATEGY=rule-based node --no-warnings dist/strategy.js
```

预期输出（Agent 现在能读取文件了）：

```
[config] 权限策略: rule-based
[rule] 允许只读操作: Read File
[rule] 允许只读操作: List Directory
[rule] 拒绝写入/执行: Execute Command
（Agent 的分析文本会输出到 stdout）

--- done: end_turn ---
```

📸 **截图点 10：** 截取 rule-based 策略的运行结果，注意 Agent 现在能给出更多内容。

**第 5 步：对比命令行全量信任参数**

作为对比，你也可以使用 `kiro-cli acp` 的 `--trust-all-tools` 参数：

```bash
# 注意：这等同于跳过所有权限检查，只在隔离沙箱中使用！
# 这里仅作参考，不实际运行
# kiro-cli acp --trust-all-tools
```

> ⚠️ **安全警告：** `--trust-all-tools`（`-a`）会自动批准所有权限请求。仅用于隔离且可丢弃的 CI 沙箱环境，绝不要对生产目录或重要项目开启。

**第 6 步：记录 kiro-cli acp 的完整参数**

```bash
kiro-cli acp --help
```

参考参数表：

| 参数 | 作用 | 安全建议 |
|------|------|----------|
| `--agent <name>` | 指定自定义 agent | 只允许白名单中的 agent 名称 |
| `--model <id>` | 指定模型 | 建立模型白名单与路由策略 |
| `--effort <level>` | 推理强度 (low/medium/high/xhigh/max) | 按任务复杂度选择 |
| `-a, --trust-all-tools` | 自动批准全部权限 | 仅限隔离沙箱 |
| `--agent-engine <v1\|v2\|v3>` | 选择引擎 | 固定版本避免行为漂移 |

📸 **截图点 11：** 截取 `kiro-cli acp --help` 完整输出。

### 验证清单

- [ ] 理解权限响应的正确格式：`{ outcome: { outcome: "selected", optionId } }` 或 `{ outcome: { outcome: "cancelled" } }`
- [ ] deny-all 策略下 Agent 快速结束
- [ ] rule-based 策略下 Agent 能读取文件但不能写入
- [ ] 明确 `--trust-all-tools` 只适合隔离沙箱
- [ ] optionId 必须取自 `params.options`，不能自己编造

---

## 常见错误速查

| 错误写法 | 正确做法 |
|----------|----------|
| `ndJsonStream(proc.stdout, proc.stdin)` | `ndJsonStream(写端 stdin, 读端 stdout)` - 先写后读 |
| `{ granted: true }` | `{ outcome: { outcome: "selected", optionId } }` |
| `session_id`、`stop_reason` | SDK API 用 camelCase：`sessionId`、`stopReason` |
| `prompt({ messages, role })` | `prompt("字符串")` 或 `prompt(ContentBlock[])` |
| `app.requestPermission(handler)` | `app.onRequest(acp.methods.client.session.requestPermission, handler)` |

---

## 总结与要点

| 概念 | 说明 |
|------|------|
| ACP 协议 | stdio 上的 JSON-RPC 2.0，NDJSON framing |
| SDK 版本 | `@agentclientprotocol/sdk` 1.3.0 |
| 集成流程 | spawn → ndJsonStream(写, 读) → onRequest → initialize → session/prompt |
| 权限默认值 | 安全起见默认 cancelled，按策略开放 |
| stream 顺序 | **stdin 在前，stdout 在后** |
| 消息消费 | `session.nextUpdate()` 循环直到 `kind === "stop"` |
| 停止原因 | `msg.stopReason` (camelCase) |

> ⚠️ **部署提醒：** ACP 本身不提供 API Key Pool 或计费系统。生产使用需要在协议外设计租户鉴权、凭据托管和配额管理。
