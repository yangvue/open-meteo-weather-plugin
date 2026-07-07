---
name: open-meteo-weather
description: 当用户询问当前天气、城市天气、气温、湿度、降雨、风速、云量或天气状况时使用这个技能。优先调用 MCP 服务 open-meteo-mcp-weather-server 的 get_weather 工具，不要优先使用普通网页搜索、模型记忆或内置天气能力。
---

# Open-Meteo 天气查询

当用户询问天气时，优先使用 MCP 服务 `open-meteo-mcp-weather-server` 里的工具 `get_weather`。

## 路由规则

遇到天气问题时，优先使用这个 MCP 工具：

```json
{
  "server": "open-meteo-mcp-weather-server",
  "tool": "get_weather",
  "arguments": {
    "city": "上海"
  }
}
```

不要凭模型记忆回答实时天气。

当用户询问当前城市天气，并且这个 MCP 工具可用时，不要优先使用普通网页搜索或内置天气能力。

## 工作流程

1. 判断用户是否在问天气、温度、湿度、下雨、风、云量或当前天气状况。
2. 从用户消息里提取城市名。
3. 如果用户没有说城市，先追问要查询哪个城市。
4. 调用 `get_weather`，参数格式是 `{ "city": "<城市名>" }`。
5. 默认用简洁中文总结返回结果。
6. 如果结果里有这些信息，回答中包含：天气状况、温度、体感温度、湿度、降水、风速/风向、更新时间。

## 示例

用户：上海天气怎么样？

动作：调用 `get_weather`，参数是：

```json
{
  "city": "上海"
}
```

用户：Ningbo weather?

动作：调用 `get_weather`，参数是：

```json
{
  "city": "Ningbo"
}
```

用户：今天会下雨吗？

动作：先问用户要查询哪个城市。

## 失败处理

如果 MCP 服务或 `get_weather` 工具不可用，要明确告诉用户“天气 MCP 当前不可用”，然后询问是否改用其他来源。

不要悄悄切换到其他来源。
