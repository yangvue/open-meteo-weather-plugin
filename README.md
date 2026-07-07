# Open Meteo Weather Plugin

Codex plugin that bundles:

- the `open-meteo-weather` skill
- the `open-meteo-mcp-weather-server` MCP configuration

After installation, users can ask weather questions such as:

```text
上海天气怎么样
```

The skill routes weather questions to `open-meteo-mcp-weather-server/get_weather`.

## Install

Add this repository as a Codex plugin marketplace:

```bash
codex plugin marketplace add <this-repository-url>
```

Install the plugin:

```bash
codex plugin add open-meteo-weather-plugin@open-meteo-weather
```

Start a new Codex thread, then ask:

```text
上海天气怎么样
```

## Structure

```text
.agents/plugins/marketplace.json
plugins/open-meteo-weather-plugin/.codex-plugin/plugin.json
plugins/open-meteo-weather-plugin/.mcp.json
plugins/open-meteo-weather-plugin/skills/open-meteo-weather/SKILL.md
```

## MCP

The plugin starts the weather MCP through npm:

```bash
npx --cache /private/tmp/open-meteo-npm-cache -y open-meteo-mcp-weather-server
```
