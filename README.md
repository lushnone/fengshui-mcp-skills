# Feng Shui MCP Skill

A free skill that teaches a coding agent how to use the public MCP services at fengshui.tools. It supplies the trigger words, the endpoint map, the sign-in flow, and the usage rules. Tool parameters are always read from the service itself, so the skill never keeps a second parameter list that can drift out of date.

## Install

Requires Node.js 22.20 or later. Run this from your project:

```bash
npx skills add lushnone/fengshui-mcp-skills
```

The installer detects the coding agents on your machine and installs the skill for each of them. It works with more than 75 agents, including Claude Code, CodeBuddy, Cursor, GitHub Copilot, Windsurf, Codex, OpenCode, Gemini CLI, Cline, Roo Code, Trae, and Qoder.

```bash
# Install for every project instead of the current one
npx skills add lushnone/fengshui-mcp-skills -g

# Install only for selected agents
npx skills add lushnone/fengshui-mcp-skills -a claude-code -a cursor -a codebuddy

# Install for all detected agents without prompts
npx skills add lushnone/fengshui-mcp-skills --all

# Preview what the repository contains
npx skills add lushnone/fengshui-mcp-skills --list

# Try the skill without installing it
npx skills use lushnone/fengshui-mcp-skills@fengshui-mcp
```

## Connect after install

No API key is needed. Connect in three steps:

1. Add an MCP server in your agent, for example `https://fengshui.tools/mcp/bazi`. Choose OAuth 2.1 with PKCE if the client asks for a flow.
2. The agent opens a browser window. Sign in with the email code sent by the site, then choose Allow to approve the client.
3. Close the browser and return to the agent. It is connected, and the agent can read the daily free credits from your account.

Agents that support dynamic registration register themselves. If your client asks for a client id, use its OAuth login option and let it register, or ask the client vendor for its public client setup.

See `references/oauth.md` for the exact discovery URLs and token endpoints.

## What is included

- `SKILL.md`: the skill itself, in English, with English, Simplified Chinese, and Traditional Chinese trigger words.
- `references/tool-catalog.md`: all 18 MCP endpoints, their tool names, and three-language trigger words.
- `references/oauth.md`: the standard sign-in flow, discovery URLs, token exchange, and common errors.

## Free use

A signed-in account receives 50 free credits per day, reset at 00:00 Asia/Shanghai. One normal tool call costs 1 credit. Heavier chart tools cost 2 credits. Health checks and schema listing cost nothing. Paid plans and credit packs are available at `https://fengshui.tools`.

## Documentation languages

`README.md` is the English source. `README.zh-CN.md` and `README.zh-TW.md` are written for their own readers rather than translated word by word. The `SKILL.md` body stays in English as the single instruction source, while its description and keyword list carry all three languages so that users can trigger it in any of them.

## Scope

Traditional divination is cultural reference. The skill tells the agent to report only the chart fields returned by the tools, to phrase conclusions as conditions, and to avoid verdicts about health, law, money, or safety. Birth dates and names are sent only when a chosen tool needs them.

## License

Free to use, copy, and modify.
