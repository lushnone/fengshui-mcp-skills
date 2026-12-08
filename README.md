# Feng Shui MCP Skill

A free Agent Skill that connects an AI agent to the MCP services published by `fengshui.tools`. It gives the agent the trigger words, the endpoint map, the OAuth flow, and the credit rules it needs. Parameter schemas are always read from the running service with `tools/list`, so this repository never keeps a second copy that can go stale.

## What is included

- `SKILL.md`: the skill itself, in English, with English, Simplified Chinese, and Traditional Chinese trigger words.
- `references/tool-catalog.md`: all 18 MCP endpoints, their tool names, and three-language trigger words.
- `references/oauth.md`: OAuth 2.1 with PKCE, discovery URLs, token exchange, and common errors.

## Install

Copy the whole repository into the skills directory of your agent. For CodeBuddy on macOS, the path is `~/.codebuddy/skills/fengshui-mcp/`. The agent reads `SKILL.md` and can follow the two files under `references/`.

No API key is needed. The client authorizes with OAuth, and the service issues a bearer token. See `references/oauth.md`.

## Free use

A signed-in account receives 50 free credits per day, reset at 00:00 Asia/Shanghai. One normal `tools/call` costs 1 credit. Heavier chart tools cost 2 credits. Health checks and schema listing cost nothing. Paid plans and credit packs are available on the site. The service documentation is `fengshui-tools/docs/mcp-pricing.md`.

## Documentation languages

This repository documents the same skill in three languages. `README.md` is the English source of truth. `README.zh-CN.md` and `README.zh-TW.md` are written for their own readers, not translated word by word. The `SKILL.md` body is kept in English as the single instruction source, while its description and keyword list carry all three languages so that users can trigger it in any of them.

## Scope

Traditional divination is cultural reference. The skill tells the agent to report only chart fields returned by the tools, to phrase conclusions as conditions, and to avoid verdicts about health, law, money, or safety. Birth dates and names are sent only when a chosen tool needs them.

## License

Free to use, copy, and modify. No network translation service is used to produce this content.
