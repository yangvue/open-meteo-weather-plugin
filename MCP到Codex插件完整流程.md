# MCP 到 Codex 插件完整流程

这份文档总结我们从昨天到今天完整走过的一条链路：

1. 怎么写一个 MCP Server。
2. MCP 里的 `ListToolsRequestSchema`、`CallToolRequestSchema` 是什么。
3. 本地 MCP 怎么测试。
4. MCP 怎么发布到 npm。
5. MCP 怎么上架到 ModelScope / MCP 广场。
6. Codex 里怎么安装 MCP。
7. Skill 是什么，怎么让用户直接问天气时优先走我们的 MCP。
8. Plugin 是什么，怎么把 Skill 和 MCP 配置打包到一起。
9. 别人怎么通过插件仓库一键安装。

本文用我们的天气项目举例：

- MCP npm 包名：`open-meteo-mcp-weather-server`
- MCP 工具名：`get_weather`
- 插件仓库：`https://github.com/yangvue/open-meteo-weather-plugin`
- 插件名：`open-meteo-weather-plugin`
- marketplace 名：`open-meteo-weather`

---

## 1. MCP 是什么

MCP 全称是 Model Context Protocol。

你可以把 MCP 理解成：

> 给 AI 用的一套标准工具接口。

普通用户问：

```text
上海天气怎么样
```

模型自己并不一定知道实时天气。MCP 的作用就是让模型可以调用一个外部工具：

```text
get_weather({ city: "上海" })
```

然后 MCP Server 负责真正去查 Open-Meteo API，把结果返回给模型。

最终链路是：

```text
用户提问
  -> Codex 判断需要查天气
  -> 调用 MCP 工具 get_weather
  -> MCP Server 请求 Open-Meteo
  -> MCP Server 返回天气文本
  -> Codex 用中文回复用户
```

---

## 2. MCP Server 的基本结构

我们的本地 MCP 项目在：

```text
/Users/yangxiaoxing/Desktop/其他/my-mcp-server
```

核心文件是：

```text
index.js
package.json
```

`package.json` 里最关键的是：

```json
{
  "name": "open-meteo-mcp-weather-server",
  "version": "1.1.0",
  "type": "module",
  "main": "index.js",
  "bin": {
    "open-meteo-mcp-weather-server": "index.js",
    "my-weather-server-0706": "index.js"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.29.0"
  }
}
```

含义：

- `name`：npm 包名，别人通过 `npx open-meteo-mcp-weather-server` 启动它。
- `version`：npm 发布版本。
- `type: module`：使用 ESM 写法，也就是 `import ... from ...`。
- `main`：默认入口文件。
- `bin`：命令行启动入口。
- `@modelcontextprotocol/sdk`：MCP 官方 SDK。

---

## 3. index.js 从哪里开始运行

`index.js` 里的最后两行很关键：

```js
const transport = new StdioServerTransport();
await server.connect(transport);
```

它表示：

```text
创建 stdio 通信通道
-> 把 MCP Server 接到这个通道上
-> 等待 MCP Client 发请求
```

stdio 是什么意思？

```text
standard input / standard output
```

也就是标准输入输出。

当 Codex 启动 MCP 时，它不是打开浏览器访问一个 URL，而是启动一个子进程：

```bash
npx open-meteo-mcp-weather-server
```

然后 Codex 和这个子进程通过 stdin/stdout 说话。

---

## 4. Server 是怎么创建的

代码：

```js
const server = new Server({
  name: "my-weather-server-0706",
  version: "1.0.0"
}, {
  capabilities: { tools: {} }
});
```

意思：

- `name`：这个 MCP Server 的名字。
- `version`：这个 MCP Server 的版本。
- `capabilities.tools`：告诉 MCP Client，“我这个 Server 提供工具能力”。

如果不声明 `tools`，客户端就不知道这个 MCP Server 有工具可以调用。

---

## 5. ListToolsRequestSchema 是什么

代码：

```js
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{
    name: "get_weather",
    description: "通过 my-weather-server-0706 获取指定城市的当前真实天气",
    inputSchema: {
      type: "object",
      properties: {
        city: { type: "string", description: "城市名称" }
      },
      required: ["city"]
    }
  }]
}));
```

`ListToolsRequestSchema` 的作用是：

> 当客户端问“你有哪些工具”时，MCP Server 返回工具列表。

可以理解成工具菜单。

客户端会问：

```text
你会什么？
```

MCP Server 回答：

```text
我有一个工具 get_weather，需要 city 参数。
```

这里声明的内容包括：

- `name`：工具名，调用时就用这个名字。
- `description`：工具说明，帮助模型判断什么时候该用它。
- `inputSchema`：参数结构。

我们的工具参数是：

```json
{
  "city": "上海"
}
```

所以 `ListToolsRequestSchema` 基本是写 MCP 工具时一定要有的。

如果你希望 MCP 暴露工具，第一步通常就是写：

```text
ListToolsRequestSchema
```

---

## 6. CallToolRequestSchema 是什么

代码：

```js
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  if (request.params.name !== "get_weather") {
    throw new Error(`未知工具：${request.params.name}`);
  }

  const city = request.params.arguments?.city;
  if (typeof city !== "string" || city.trim() === "") {
    throw new Error("city 参数必须是非空字符串");
  }

  const normalizedCity = city.trim();
  const location = await findLocation(normalizedCity);
  const weatherData = await fetchCurrentWeather(location);

  return {
    content: [{ type: "text", text: formatWeather(normalizedCity, location, weatherData) }]
  };
});
```

`CallToolRequestSchema` 的作用是：

> 当客户端真的要调用某个工具时，执行实际逻辑。

也就是：

```text
ListToolsRequestSchema = 告诉别人我有什么工具
CallToolRequestSchema = 别人调用工具时我真正干活
```

调用过程是：

```text
Codex 调用 get_weather
  -> MCP Server 收到 CallToolRequest
  -> 检查工具名是不是 get_weather
  -> 取出 city 参数
  -> 调 Open-Meteo 地理编码 API
  -> 调 Open-Meteo 天气 API
  -> 格式化中文结果
  -> 返回给 Codex
```

返回格式：

```js
return {
  content: [
    {
      type: "text",
      text: "通过 my-weather-server-0706 返回：上海 当前天气是：阴天..."
    }
  ]
};
```

MCP 工具返回值通常是 `content` 数组，里面可以放文本。

---

## 7. ListResourcesRequestSchema 是什么

我们这个天气 MCP 没有用 `ListResourcesRequestSchema`，但它也是 MCP 里的常见能力。

区别是：

```text
Tools = 让模型执行动作
Resources = 让模型读取资源
```

举例：

如果你做的是天气查询，适合用 Tool：

```text
get_weather(city)
```

因为它要执行一次查询动作。

如果你做的是文档库，适合用 Resource：

```text
weather://docs/help
weather://config/cities
```

客户端可以先列出资源：

```js
server.setRequestHandler(ListResourcesRequestSchema, async () => ({
  resources: [
    {
      uri: "weather://docs/help",
      name: "天气 MCP 使用说明",
      mimeType: "text/markdown"
    }
  ]
}));
```

然后再读取资源内容：

```js
server.setRequestHandler(ReadResourceRequestSchema, async (request) => {
  if (request.params.uri === "weather://docs/help") {
    return {
      contents: [
        {
          uri: request.params.uri,
          mimeType: "text/markdown",
          text: "# 天气 MCP 使用说明"
        }
      ]
    };
  }
});
```

简单记：

```text
查天气、发请求、执行动作 -> Tool
读文档、读配置、读上下文 -> Resource
```

---

## 8. 本地 MCP 怎么测试

在 MCP 项目目录：

```bash
cd /Users/yangxiaoxing/Desktop/其他/my-mcp-server
```

启动：

```bash
npm start
```

更常用的是用 MCP Inspector：

```bash
npm run inspect:tools
```

`package.json` 里有：

```json
{
  "scripts": {
    "start": "node index.js",
    "inspect:tools": "npx @modelcontextprotocol/inspector node index.js"
  }
}
```

Inspector 可以看到：

- MCP Server 是否能启动。
- 工具列表里是否有 `get_weather`。
- 手动输入 `{ "city": "上海" }` 是否能返回结果。

---

## 9. HTTP 版 MCP 是什么

我们额外写过一个：

```text
server-http.js
```

这个是演示“URL 方式接入 MCP”的版本。

它和 `index.js` 的区别：

```text
index.js
  -> stdio
  -> 适合 npx / 本地命令方式

server-http.js
  -> HTTP
  -> 适合部署到服务器，用 URL 接入
```

HTTP 版里第一步是：

```js
const httpServer = createServer(async (req, res) => {
  ...
});
```

这表示创建一个 Node.js HTTP 服务。

如果以后用 Express / Koa / NestJS，就不一定要直接写：

```js
import { createServer } from "node:http";
```

因为 Express 自己就帮你封装了 HTTP Server。

---

## 10. StreamableHTTPServerTransport 是什么

代码：

```js
const transport = new StreamableHTTPServerTransport({
  sessionIdGenerator: undefined,
});
```

它的作用是：

> 把普通 HTTP 请求转换成 MCP SDK 能理解的 MCP 请求。

也就是说：

```text
HTTP POST /mcp
  -> StreamableHTTPServerTransport
  -> MCP Server
  -> ListTools / CallTool
  -> 返回 JSON-RPC 响应
```

用户在浏览器里直接打开：

```text
http://localhost:3000/mcp
```

会看到错误：

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32000,
    "message": "MCP endpoint expects POST requests. Use this URL in an MCP HTTP client."
  },
  "id": null
}
```

这是正常的。

因为 MCP HTTP 端点不是普通网页，它期望 MCP Client 用 POST 请求发送 JSON-RPC 数据。

---

## 11. handleMcpPost 每行逻辑

代码：

```js
async function handleMcpPost(req, res) {
  const mcpServer = createWeatherMcpServer();
  const transport = new StreamableHTTPServerTransport({
    sessionIdGenerator: undefined,
  });

  try {
    const body = await readJsonBody(req);
    await mcpServer.connect(transport);
    await transport.handleRequest(req, res, body);
  } catch (error) {
    console.error("HTTP MCP request failed:", error);

    if (!res.headersSent) {
      sendJson(res, 500, {
        jsonrpc: "2.0",
        error: {
          code: -32603,
          message: error instanceof Error ? error.message : "Internal server error",
        },
        id: null,
      });
    }
  } finally {
    await transport.close();
    await mcpServer.close();
  }
}
```

逐行解释：

```js
const mcpServer = createWeatherMcpServer();
```

创建一个天气 MCP Server，里面注册了 `get_weather` 工具。

```js
const transport = new StreamableHTTPServerTransport({
  sessionIdGenerator: undefined,
});
```

创建 HTTP transport。它负责把 HTTP 请求交给 MCP Server。

```js
const body = await readJsonBody(req);
```

读取 HTTP POST 请求体。MCP HTTP 请求体本质是 JSON-RPC。

```js
await mcpServer.connect(transport);
```

把 MCP Server 接到 HTTP transport 上。

```js
await transport.handleRequest(req, res, body);
```

让 transport 处理这次 HTTP 请求。

虽然这里没有返回值，但它会直接使用 `res` 写回响应。

所以它的模式不是：

```js
const result = await handleRequest(...)
res.end(result)
```

而是：

```text
handleRequest 内部直接写 response
```

```js
if (!res.headersSent) {
  sendJson(res, 500, ...)
}
```

如果出错，并且还没给客户端返回响应，就返回一个 MCP JSON-RPC 错误。

```js
await transport.close();
await mcpServer.close();
```

请求结束后关闭 transport 和 MCP Server。

---

## 12. 请求到底是 HTTP 还是 MCP

两个都对，但层级不同。

对于 HTTP 版：

```text
底层传输：HTTP
上层协议：MCP / JSON-RPC
```

就像网页接口：

```text
底层是 HTTP
里面传的是 JSON 数据
```

MCP HTTP 版是：

```text
底层是 HTTP POST
里面传的是 MCP JSON-RPC 请求
```

---

## 13. 发布 MCP 到 npm

我们的 MCP 包名最终是：

```text
open-meteo-mcp-weather-server
```

发布前确认 `package.json`：

```json
{
  "name": "open-meteo-mcp-weather-server",
  "version": "1.1.0",
  "bin": {
    "open-meteo-mcp-weather-server": "index.js"
  }
}
```

登录 npm：

```bash
npm login
```

确认当前账号：

```bash
npm whoami
```

发布：

```bash
npm publish --access public --registry=https://registry.npmjs.org/
```

如果账号开启了 2FA，可能会要求 OTP。

如果使用 npm automation token，可以通过环境变量发布：

```bash
NPM_CONFIG_//registry.npmjs.org/:_authToken="你的 npm token" npm publish --access public --registry=https://registry.npmjs.org/
```

发布后，别人就可以通过：

```bash
npx open-meteo-mcp-weather-server
```

启动你的 MCP Server。

---

## 14. Codex 直接安装 MCP

如果不做插件，只想让自己 Codex 接入这个 MCP，可以配置：

```toml
[mcp_servers.open-meteo-mcp-weather-server]
command = "npx"
args = ["--cache", "/private/tmp/open-meteo-npm-cache", "-y", "open-meteo-mcp-weather-server"]
```

含义：

- `command = "npx"`：用 npx 启动 npm 包。
- `--cache /private/tmp/open-meteo-npm-cache`：指定 npx 缓存目录。
- `-y`：自动确认安装/执行，不停下来问 yes/no。
- `open-meteo-mcp-weather-server`：npm 包名。

也可以用命令添加：

```bash
codex mcp add open-meteo-mcp-weather-server \
  -- npx --cache /private/tmp/open-meteo-npm-cache -y open-meteo-mcp-weather-server
```

这种方式只安装 MCP，不安装 Skill。

问题是：模型不一定每次都自动选择你的天气 MCP。

所以我们继续做 Skill。

---

## 15. Skill 是什么

Skill 是给 Codex / 模型看的说明书。

它告诉模型：

```text
当用户问天气时，优先用 open-meteo-mcp-weather-server 的 get_weather 工具。
不要优先用网页搜索、模型记忆或内置天气能力。
```

我们的 Skill 文件是：

```text
plugins/open-meteo-weather-plugin/skills/open-meteo-weather/SKILL.md
```

内容开头是：

```markdown
---
name: open-meteo-weather
description: 当用户询问当前天气、城市天气、气温、湿度、降雨、风速、云量或天气状况时使用这个技能。优先调用 MCP 服务 open-meteo-mcp-weather-server 的 get_weather 工具，不要优先使用普通网页搜索、模型记忆或内置天气能力。
---
```

这里的 `description` 很重要。

它决定模型什么时候会想起这个 Skill。

后面写具体规则：

```markdown
当用户询问天气时，优先使用 MCP 服务 `open-meteo-mcp-weather-server` 里的工具 `get_weather`。

## 工作流程

1. 判断用户是否在问天气、温度、湿度、下雨、风、云量或当前天气状况。
2. 从用户消息里提取城市名。
3. 如果用户没有说城市，先追问要查询哪个城市。
4. 调用 `get_weather`，参数格式是 `{ "city": "<城市名>" }`。
5. 默认用简洁中文总结返回结果。
```

Skill 解决的是：

```text
用户没指定 MCP 时，模型怎么知道该走你的 MCP。
```

---

## 16. 只有 MCP 没有 Skill 会怎样

只有 MCP 时：

```text
Codex 知道有一个工具 get_weather
```

但用户直接问：

```text
上海天气怎么样
```

模型可能会：

- 用内置天气能力。
- 用网页搜索。
- 凭已有能力回答。
- 或者才调用你的 MCP。

这不是 MCP 失败，而是“路由不稳定”。

Skill 的作用就是增强路由：

```text
天气问题 -> 优先走我们的 get_weather
```

---

## 17. Plugin 是什么

Plugin 是一个打包方式。

它可以把这些东西放在一起：

- Skill
- MCP 配置
- 插件元信息
- 应用、脚本、资源等

我们的目标是让别人安装一次插件，就同时得到：

```text
天气 Skill
天气 MCP 配置
```

这样别人不用手动配 MCP，也不用单独装 Skill。

---

## 18. 为什么 MCP 仓库和插件仓库分开

我们采用的是：

```text
MCP 源码仓库 / npm 包
  -> 负责实现 get_weather 工具

插件仓库
  -> 负责告诉 Codex 怎么安装 MCP
  -> 负责提供 Skill
  -> 负责作为 marketplace 给别人安装
```

这样做更清楚：

```text
open-meteo-mcp-weather-server
  -> npm 包，能被 npx 启动

open-meteo-weather-plugin
  -> Codex 插件，引用 npm 包
```

插件里不需要复制 MCP 源码。

插件只需要写：

```json
{
  "command": "npx",
  "args": [
    "--cache",
    "/private/tmp/open-meteo-npm-cache",
    "-y",
    "open-meteo-mcp-weather-server"
  ]
}
```

也就是：

```text
插件安装后，Codex 通过 npx 启动已经发布到 npm 的 MCP。
```

---

## 19. 插件仓库目录结构

插件仓库在：

```text
/Users/yangxiaoxing/Desktop/其他/open-meteo-weather-plugin
```

结构：

```text
open-meteo-weather-plugin
├── .agents
│   └── plugins
│       └── marketplace.json
├── README.md
└── plugins
    └── open-meteo-weather-plugin
        ├── .codex-plugin
        │   └── plugin.json
        ├── .mcp.json
        └── skills
            └── open-meteo-weather
                └── SKILL.md
```

这几个文件分别负责不同层级。

---

## 20. marketplace.json 是什么

文件：

```text
.agents/plugins/marketplace.json
```

内容：

```json
{
  "name": "open-meteo-weather",
  "interface": {
    "displayName": "Open Meteo Weather"
  },
  "plugins": [
    {
      "name": "open-meteo-weather-plugin",
      "source": {
        "source": "local",
        "path": "./plugins/open-meteo-weather-plugin"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Productivity"
    }
  ]
}
```

它的作用是：

> 告诉 Codex：这个 marketplace 叫什么，里面有哪些插件。

关键字段：

- `name: open-meteo-weather`：marketplace 名。
- `plugins[].name: open-meteo-weather-plugin`：插件名。
- `source.path: ./plugins/open-meteo-weather-plugin`：插件目录位置。
- `policy.installation: AVAILABLE`：允许用户安装。
- `policy.authentication: ON_INSTALL`：安装时处理授权策略。
- `category: Productivity`：分类。

注意：

```json
"source": "local"
```

在这里不是说“用户桌面本地目录”。

它表示：

```text
相对于 marketplace 仓库根目录的本地路径
```

当这个仓库被 Codex 从 GitHub 下载到缓存目录后，`./plugins/open-meteo-weather-plugin` 仍然能找到插件。

---

## 21. plugin.json 是什么

文件：

```text
plugins/open-meteo-weather-plugin/.codex-plugin/plugin.json
```

内容：

```json
{
  "name": "open-meteo-weather-plugin",
  "version": "0.1.0",
  "description": "Bundle the Open-Meteo weather MCP server and a skill that routes weather questions to it.",
  "author": {
    "name": "yangxiaoxing"
  },
  "homepage": "https://github.com/yangvue/my-weather-server-0706",
  "repository": "https://github.com/yangvue/my-weather-server-0706",
  "license": "MIT",
  "keywords": ["weather", "mcp", "skill", "open-meteo", "codex"],
  "skills": "./skills/",
  "mcpServers": "./.mcp.json",
  "interface": {
    "displayName": "Open Meteo Weather",
    "shortDescription": "Use your weather MCP and skill together in Codex.",
    "longDescription": "This plugin installs a weather skill and an MCP server configuration so weather questions are routed to open-meteo-mcp-weather-server automatically.",
    "developerName": "yangxiaoxing",
    "category": "Productivity",
    "capabilities": ["Read"],
    "defaultPrompt": [
      "上海天气怎么样",
      "帮我查一下宁波现在温度",
      "今天杭州会下雨吗"
    ]
  }
}
```

它的作用是：

> 描述单个插件本身。

最重要的两个字段是：

```json
"skills": "./skills/",
"mcpServers": "./.mcp.json"
```

意思是：

```text
这个插件包含 Skill，目录在 ./skills/
这个插件包含 MCP 配置，文件在 ./.mcp.json
```

所以 Codex 安装插件后，会继续读取：

```text
skills/open-meteo-weather/SKILL.md
.mcp.json
```

`.codex-plugin/plugin.json` 必须放在插件目录的 `.codex-plugin` 文件夹下。

也就是：

```text
plugins/open-meteo-weather-plugin/.codex-plugin/plugin.json
```

Codex 靠这个位置识别“这里是一个插件”。

---

## 22. .mcp.json 是什么

文件：

```text
plugins/open-meteo-weather-plugin/.mcp.json
```

内容：

```json
{
  "mcpServers": {
    "open-meteo-mcp-weather-server": {
      "command": "npx",
      "args": [
        "--cache",
        "/private/tmp/open-meteo-npm-cache",
        "-y",
        "open-meteo-mcp-weather-server"
      ]
    }
  }
}
```

它的作用是：

> 告诉 Codex 怎么启动 MCP Server。

字段解释：

- `open-meteo-mcp-weather-server`：MCP Server 在 Codex 里的名字。
- `command: npx`：用 npx 启动。
- `--cache /private/tmp/open-meteo-npm-cache`：指定 npx 缓存路径。
- `-y`：自动确认。
- `open-meteo-mcp-weather-server`：npm 包名。

当用户安装插件后，Codex 就能自动获得这个 MCP 配置。

---

## 23. Skill 文件怎么写

文件：

```text
plugins/open-meteo-weather-plugin/skills/open-meteo-weather/SKILL.md
```

最小结构：

```markdown
---
name: open-meteo-weather
description: 当用户询问当前天气、城市天气、气温、湿度、降雨、风速、云量或天气状况时使用这个技能。优先调用 MCP 服务 open-meteo-mcp-weather-server 的 get_weather 工具，不要优先使用普通网页搜索、模型记忆或内置天气能力。
---

# Open-Meteo 天气查询

当用户询问天气时，优先使用 MCP 服务 `open-meteo-mcp-weather-server` 里的工具 `get_weather`。
```

`description` 要写得明确：

```text
什么时候触发这个技能
应该调用哪个 MCP
不要用哪些替代方式
```

在正文里写：

```markdown
## 工作流程

1. 判断用户是否在问天气、温度、湿度、下雨、风、云量或当前天气状况。
2. 从用户消息里提取城市名。
3. 如果用户没有说城市，先追问要查询哪个城市。
4. 调用 `get_weather`，参数格式是 `{ "city": "<城市名>" }`。
5. 默认用简洁中文总结返回结果。
```

这样新会话里用户直接问：

```text
上海天气怎么样
```

模型更容易选择：

```text
open-meteo-mcp-weather-server.get_weather
```

---

## 24. 本地插件测试方式

本地开发时，可以有一个 personal marketplace：

```text
/Users/yangxiaoxing/.agents/plugins/marketplace.json
```

这是 Codex 默认的本地个人 marketplace 位置。

之前我们用它测试过本地插件。

但为了模拟真实用户，我们后来删除了：

```text
/Users/yangxiaoxing/.agents/plugins/marketplace.json
/Users/yangxiaoxing/.agents/plugins/marketplace_副本.json
```

然后改为从 GitHub 仓库安装。

---

## 25. 为什么路径从 ~/.agents 变成 ~/.codex/.tmp

本地 personal 模式：

```text
/Users/yangxiaoxing/.agents/plugins/marketplace.json
```

这是你电脑自己的本地市场。

远程 GitHub marketplace 模式：

```text
/Users/yangxiaoxing/.codex/.tmp/marketplaces/open-meteo-weather
```

这是 Codex 从 GitHub 拉下来的仓库缓存。

执行：

```bash
codex plugin marketplace add yangvue/open-meteo-weather-plugin
```

之后，Codex 会：

```text
去 GitHub 拉仓库
-> 放到 ~/.codex/.tmp/marketplaces/open-meteo-weather
-> 读取里面的 .agents/plugins/marketplace.json
```

所以不是 `.agents` 不用了。

而是：

```text
.agents/plugins/marketplace.json
```

现在位于 GitHub 仓库缓存目录里面：

```text
/Users/yangxiaoxing/.codex/.tmp/marketplaces/open-meteo-weather/.agents/plugins/marketplace.json
```

---

## 26. 发布插件仓库到 GitHub

插件仓库本地路径：

```text
/Users/yangxiaoxing/Desktop/其他/open-meteo-weather-plugin
```

远程仓库：

```text
https://github.com/yangvue/open-meteo-weather-plugin
```

需要提交这些文件：

```text
.agents/plugins/marketplace.json
README.md
plugins/open-meteo-weather-plugin/.codex-plugin/plugin.json
plugins/open-meteo-weather-plugin/.mcp.json
plugins/open-meteo-weather-plugin/skills/open-meteo-weather/SKILL.md
```

常规命令：

```bash
git init
git add .
git commit -m "Initial weather plugin marketplace"
git remote add origin git@github.com:yangvue/open-meteo-weather-plugin.git
git branch -M main
git push -u origin main
```

推上去之后，别人就可以通过这个 GitHub 仓库添加 marketplace。

---

## 27. 用户如何安装你的插件

用户需要两步。

第一步：添加 marketplace。

```bash
codex plugin marketplace add yangvue/open-meteo-weather-plugin
```

这一步的含义是：

```text
告诉 Codex：
GitHub 上 yangvue/open-meteo-weather-plugin 这个仓库是一个插件市场。
```

Codex 会下载这个仓库到本机缓存：

```text
~/.codex/.tmp/marketplaces/open-meteo-weather
```

然后读取：

```text
.agents/plugins/marketplace.json
```

第二步：安装插件。

```bash
codex plugin add open-meteo-weather-plugin@open-meteo-weather
```

这一步的含义是：

```text
从 open-meteo-weather 这个 marketplace 里，
安装 open-meteo-weather-plugin 这个插件。
```

这里的格式是：

```text
插件名@marketplace名
```

也就是：

```text
open-meteo-weather-plugin@open-meteo-weather
```

注意：

```bash
codex plugin add open-meteo-weather-plugin@open-meteo-weather
```

不会自动去 GitHub 搜索仓库。

它只会从“已经添加到 Codex 的 marketplace”里找插件。

所以必须先执行：

```bash
codex plugin marketplace add yangvue/open-meteo-weather-plugin
```

---

## 28. 用户安装后得到什么

用户安装插件后，Codex 会得到两类能力：

```text
1. Skill
2. MCP Server 配置
```

Skill 来自：

```text
plugins/open-meteo-weather-plugin/skills/open-meteo-weather/SKILL.md
```

MCP 配置来自：

```text
plugins/open-meteo-weather-plugin/.mcp.json
```

所以用户不用手动配置：

```toml
[mcp_servers.open-meteo-mcp-weather-server]
command = "npx"
args = [...]
```

插件已经带了。

---

## 29. 用户怎么使用

安装后，新开一个 Codex 会话，直接问：

```text
上海天气怎么样
```

或者：

```text
帮我查一下宁波现在温度
```

或者：

```text
今天杭州会下雨吗
```

预期流程：

```text
用户问天气
  -> Skill 被触发
  -> Skill 指导模型优先调用 MCP
  -> Codex 启动 open-meteo-mcp-weather-server
  -> 调用 get_weather
  -> 返回天气结果
```

我们测试过返回结果类似：

```text
通过 my-weather-server-0706 返回：上海 当前天气是：阴天
定位：上海，上海市，中国
温度：32.2°C
体感温度：37.9°C
湿度：68%
降水：0mm
云量：100%
风速：12.3km/h
风向：南（177°）
更新时间：2026-07-07T11:15
```

---

## 30. 如何验证安装是否成功

查看 marketplace：

```bash
codex plugin marketplace list
```

应该能看到：

```text
open-meteo-weather
```

查看插件：

```bash
codex plugin list
```

应该能看到：

```text
open-meteo-weather-plugin@open-meteo-weather installed, enabled
```

查看 MCP：

```bash
codex mcp list
```

应该能看到：

```text
open-meteo-mcp-weather-server
command: npx
args: --cache /private/tmp/open-meteo-npm-cache -y open-meteo-mcp-weather-server
```

---

## 31. ModelScope / MCP 广场发布

我们还把 MCP 上架到了 ModelScope MCP 页面：

```text
https://www.modelscope.cn/mcp/servers/yangxiaoxingCool/open-meteo-mcp-weather-server
```

这类 MCP 广场主要展示的是：

```text
这个 MCP Server 是什么
怎么安装
怎么启动
支持什么工具
```

它和 Codex Plugin 不是一回事。

关系是：

```text
MCP 广场
  -> 让用户发现和安装 MCP Server

Codex Plugin Marketplace
  -> 让用户安装 Codex 插件
  -> 插件里可以包含 MCP 配置和 Skill
```

如果用户只从 MCP 广场安装 MCP，可能还需要自己配置 Skill 或手动指定工具。

如果用户安装我们的 Codex 插件，则可以同时获得：

```text
MCP 配置 + Skill 路由规则
```

---

## 32. 最终完整链路

完整链路如下：

```text
写 MCP Server
  -> index.js 注册 get_weather
  -> ListToolsRequestSchema 暴露工具
  -> CallToolRequestSchema 执行天气查询

发布 MCP
  -> package.json 设置 name/bin/version
  -> npm publish
  -> 得到 open-meteo-mcp-weather-server

上架 MCP 广场
  -> ModelScope MCP 页面展示

写 Skill
  -> SKILL.md 告诉 Codex 天气问题优先用 get_weather

写 Plugin
  -> plugin.json 声明插件元信息
  -> .mcp.json 声明 MCP 启动方式
  -> skills/ 放 Skill

写 marketplace
  -> .agents/plugins/marketplace.json 声明插件列表

发布插件仓库
  -> GitHub: yangvue/open-meteo-weather-plugin

用户安装
  -> codex plugin marketplace add yangvue/open-meteo-weather-plugin
  -> codex plugin add open-meteo-weather-plugin@open-meteo-weather

用户使用
  -> 直接问：上海天气怎么样
  -> Codex 通过 Skill 调用 MCP
  -> MCP 返回真实天气
```

---

## 33. 最容易混淆的几个点

### 1. MCP 和 Skill 不是一回事

```text
MCP = 工具本身，负责查天气
Skill = 使用说明，告诉模型什么时候用这个工具
```

### 2. MCP 和 Plugin 不是一回事

```text
MCP = open-meteo-mcp-weather-server
Plugin = open-meteo-weather-plugin
```

Plugin 可以包含 MCP 配置，但 Plugin 不是 MCP 本身。

### 3. npm 包和插件仓库不是一回事

```text
npm 包
  -> 存 MCP Server
  -> npx 启动

GitHub 插件仓库
  -> 存 marketplace、plugin.json、.mcp.json、SKILL.md
  -> Codex plugin marketplace add 使用
```

### 4. plugin add 不会自动去 GitHub 搜索

必须先：

```bash
codex plugin marketplace add yangvue/open-meteo-weather-plugin
```

再：

```bash
codex plugin add open-meteo-weather-plugin@open-meteo-weather
```

### 5. .agents/plugins/marketplace.json 仍然存在

只是位置不同。

本地 personal 模式：

```text
/Users/yangxiaoxing/.agents/plugins/marketplace.json
```

远程 GitHub 模式：

```text
/Users/yangxiaoxing/.codex/.tmp/marketplaces/open-meteo-weather/.agents/plugins/marketplace.json
```

---

## 34. 推荐给用户的最简安装说明

如果以后要给别人 README 里写，可以直接写成下面这种结构。

标题：

```text
## 安装
```

先添加插件市场：

```bash
codex plugin marketplace add yangvue/open-meteo-weather-plugin
```

再安装插件：

```bash
codex plugin add open-meteo-weather-plugin@open-meteo-weather
```

新开 Codex 会话后直接问：

```text
上海天气怎么样
```

---

## 35. 我们当前已经验证通过的结果

我们已经验证：

1. 本地 personal marketplace 删除后，不再走本地路径。
2. 远程 marketplace 可以从 GitHub 添加。
3. 插件可以从远程 marketplace 安装。
4. MCP 配置能出现在 Codex MCP 列表里。
5. `npx open-meteo-mcp-weather-server` 能从 npm 缓存目录启动。
6. `get_weather` 工具能返回上海天气。

真实测试里确认服务端入口来自 npm 缓存：

```text
entry=file:///private/tmp/open-meteo-npm-cache/_npx/.../node_modules/open-meteo-mcp-weather-server/index.js
```

这说明不是误用了本地 MCP 仓库。

---

## 36. 后续如果要升级版本

如果改 MCP Server：

1. 修改 `/Users/yangxiaoxing/Desktop/其他/my-mcp-server/index.js`。
2. 修改 `package.json` 版本号，例如 `1.1.1`。
3. 发布 npm：

```bash
npm publish --access public --registry=https://registry.npmjs.org/
```

如果改插件：

1. 修改 `/Users/yangxiaoxing/Desktop/其他/open-meteo-weather-plugin`。
2. 修改插件版本，例如 `plugin.json` 里的 `version`。
3. 提交并推送 GitHub：

```bash
git add .
git commit -m "Update weather plugin"
git push
```

用户侧重新拉 marketplace 或重新安装插件后，就能拿到新版本。

---

## 37. 一句话总结

我们的最终方案是：

```text
把天气能力做成 npm MCP 包，
再用 Codex Plugin 把 MCP 配置和 Skill 打包，
最后通过 GitHub marketplace 让别人安装。
```

用户最终只需要：

```bash
codex plugin marketplace add yangvue/open-meteo-weather-plugin
codex plugin add open-meteo-weather-plugin@open-meteo-weather
```

然后直接问：

```text
上海天气怎么样
```
