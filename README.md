# Weather Life Agent Plugin

Codex plugin that bundles a weather life agent and the Open-Meteo MCP server configuration.

It can answer plain weather questions, and it can also give practical suggestions for clothing, umbrellas, running, cycling, commuting, travel and outdoor activities.

After installation, users can ask questions such as:

```text
上海天气怎么样
上海今天适合跑步吗
杭州今天要带伞吗
宁波今天穿什么
下午去上海外滩玩要注意什么
```

The agent skill routes weather and weather-based life questions to `open-meteo-mcp-weather-server/get_weather`, then turns the returned weather into practical advice.

## Install

Add this repository as a Codex plugin marketplace:

```bash
codex plugin marketplace add yangvue/open-meteo-weather-plugin
```

Install the plugin:

```bash
codex plugin add open-meteo-weather-plugin@open-meteo-weather
```

Start a new Codex thread, then ask:

```text
上海今天适合跑步吗
```

## Structure

```text
.agents/plugins/marketplace.json
plugins/open-meteo-weather-plugin/.codex-plugin/plugin.json
plugins/open-meteo-weather-plugin/.mcp.json
plugins/open-meteo-weather-plugin/skills/weather-life-agent/SKILL.md
```

## MCP

The plugin starts the weather MCP through npm:

```bash
npx --cache /private/tmp/open-meteo-npm-cache -y open-meteo-mcp-weather-server
```

## How it works

```text
User question
  -> weather-life-agent skill detects the weather/life scenario
  -> Codex calls open-meteo-mcp-weather-server/get_weather
  -> the MCP server fetches real Open-Meteo data
  -> the agent summarizes weather and gives practical advice
```
