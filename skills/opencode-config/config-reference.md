# opencode Config Reference

Full reference for all `opencode.json` configuration options. Schema: `https://opencode.ai/config.json`

## Top-Level Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `$schema` | `string` | — | JSON schema URL. Always use `"https://opencode.ai/config.json"` |
| `shell` | `string` | System default | Shell for terminal/bash tool (e.g., `"/bin/zsh"`) |
| `logLevel` | `"DEBUG" \| "INFO" \| "WARN" \| "ERROR"` | `"INFO"` | Log verbosity |
| `server` | `object` | — | Server config for `opencode serve` |
| `command` | `Record<string, CommandConfig>` | — | Custom slash commands |
| `skills` | `object` | — | Additional skill paths/URLs |
| `reference` | `Record<string, ReferenceEntry>` | — | Named references for @ mentions |
| `watcher` | `object` | — | Filesystem watcher ignore patterns |
| `snapshot` | `boolean` | `true` | Filesystem snapshot tracking |
| `plugin` | `Array<string \| [string, object]>` | — | Plugin specs with optional config |
| `share` | `"manual" \| "auto" \| "disabled"` | `"manual"` | Session sharing behavior |
| `autoupdate` | `boolean \| "notify"` | `true` | Auto-update behavior |
| `disabled_providers` | `string[]` | — | Providers to disable |
| `enabled_providers` | `string[]` | — | Provider whitelist |
| `model` | `string` | — | Default model (`provider/model`) |
| `small_model` | `string` | — | Small model for title generation etc. |
| `default_agent` | `string` | `"build"` | Default primary agent |
| `username` | `string` | System username | Display username |
| `agent` | `Record<string, AgentConfig>` | — | Agent configurations |
| `provider` | `Record<string, ProviderConfig>` | — | Custom provider configs |
| `mcp` | `Record<string, MCPConfig>` | — | MCP server configurations |
| `formatter` | `boolean \| Record<string, FormatterEntry>` | — | Code formatters |
| `lsp` | `boolean \| Record<string, LSPEntry>` | — | LSP server configurations |
| `instructions` | `string[]` | — | Additional instruction files/patterns |
| `permission` | `PermissionConfig` | — | Tool permission rules |
| `enterprise` | `object` | — | Enterprise URL config |
| `tool_output` | `object` | `{max_lines: 2000, max_bytes: 51200}` | Output truncation thresholds |
| `compaction` | `object` | — | Context compaction settings |
| `experimental` | `object` | — | Experimental features |

### Deprecated Properties

| Property | Migration |
|----------|-----------|
| `mode` | Use `agent` |
| `tools` | Use `permission` |
| `autoshare` | Use `share` (`true` → `"auto"`) |
| `layout` | Removed (always stretch) |

## AgentConfig

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `model` | `string` | — | Model override (`provider/model`) |
| `variant` | `string` | — | Model variant |
| `temperature` | `number` | — | Sampling temperature |
| `top_p` | `number` | — | Top-p sampling |
| `prompt` | `string` | — | System prompt override |
| `disable` | `boolean` | `false` | Disable this agent |
| `description` | `string` | — | Agent description |
| `mode` | `"subagent" \| "primary" \| "all"` | — | Agent visibility mode |
| `hidden` | `boolean` | `false` | Hide from UI |
| `color` | `string` | — | Hex color or theme name |
| `steps` | `number` | — | Max agentic iterations |
| `permission` | `PermissionConfig` | — | Per-agent permission overrides |

### Built-in Agents

`build`, `plan`, `general`, `explore`, `scout`

## ProviderConfig

| Property | Type | Description |
|----------|------|-------------|
| `api` | `string` | API type: `"openai"`, `"anthropic"`, etc. |
| `name` | `string` | Display name |
| `env` | `object` | Environment variables for the provider |
| `id` | `string` | Provider identifier |
| `npm` | `string` | NPM package for custom provider |
| `whitelist` | `string[]` | Only allow these models |
| `blacklist` | `string[]` | Exclude these models |
| `options` | `object` | API options (apiKey, baseURL, timeout, chunkTimeout) |
| `models` | `Record<string, ModelDef>` | Full model definitions |

### Provider options

| Option | Type | Description |
|--------|------|-------------|
| `apiKey` | `string` | API key (use `"${env.VAR}"`) |
| `baseURL` | `string` | Custom API base URL |
| `enterpriseUrl` | `string` | Enterprise API URL |
| `timeout` | `number` | Request timeout (ms) |
| `chunkTimeout` | `number` | Chunk timeout (ms) |

## MCPConfig

### Local MCP

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `type` | `"local"` | Yes | Local process type |
| `command` | `string[]` | Yes | Command + args (array!) |
| `environment` | `Record<string, string>` | No | Extra env vars |
| `enabled` | `boolean` | No | Enable/disable (default: true) |
| `timeout` | `number` | No | Timeout in ms |

### Remote MCP

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `type` | `"remote"` | Yes | Remote server type |
| `url` | `string` | Yes | Server URL |
| `headers` | `Record<string, string>` | No | HTTP headers |
| `oauth` | `object` | No | OAuth configuration |
| `enabled` | `boolean` | No | Enable/disable |
| `timeout` | `number` | No | Timeout in ms |

### Disable an MCP

```jsonc
{
  "mcp": {
    "server-name": { "enabled": false }
  }
}
```

## PermissionConfig

### Simple (single action for all)

```jsonc
"permission": "ask"
```

### Per-tool

```jsonc
"permission": {
  "read": "allow",
  "edit": "allow",
  "bash": "ask",
  "webfetch": "deny"
}
```

### Per-tool with glob patterns

```jsonc
"permission": {
  "bash": {
    "*.test.ts": "allow",
    "scripts/*": "allow",
    "*": "ask"
  }
}
```

### Available tools for permissions

`read`, `edit`, `glob`, `grep`, `list`, `bash`, `task`, `external_directory`, `todowrite`, `question`, `webfetch`, `websearch`, `lsp`, `skill`, `doom_loop`

### Actions

`"ask"` (prompt user), `"allow"` (auto-approve), `"deny"` (block)

## ServerConfig

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `port` | `number` | — | Server port |
| `hostname` | `string` | — | Server hostname |
| `mdns` | `boolean` | — | Enable mDNS discovery |
| `cors` | `object` | — | CORS configuration |

## CompactionConfig

| Property | Type | Description |
|----------|------|-------------|
| `auto` | `boolean` | Auto-compact when context is full |
| `prune` | `string[]` | Tool results to prune during compaction |
| `tail_turns` | `number` | Number of recent turns to keep |

## ExperimentalConfig

| Property | Type | Description |
|----------|------|-------------|
| `batch_tool` | `boolean` | Enable batch tool execution |
| `openTelemetry` | `object` | OpenTelemetry tracing config |
| `mcp_timeout` | `number` | Default MCP timeout (ms) |

## Env Var Substitution

Use these patterns in string values:

| Pattern | Resolves to |
|---------|-------------|
| `"${env.VAR_NAME}"` | Environment variable `VAR_NAME` |
| `"${home}"` | User home directory |

Example:

```jsonc
{
  "provider": {
    "openai": {
      "options": {
        "apiKey": "${env.OPENAI_API_KEY}"
      }
    }
  }
}
```
