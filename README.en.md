# Feng Shui MCP Skill

[English](README.en.md) | [简体中文](README.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

A free skill for AI coding agents. It helps your agent answer questions about BaZi (four pillars), Zi Wei Dou Shu, Qi Men Dun Jia, Liu Yao, Mei Hua Yi Shu, Taiyi, Da Liu Ren, Xiao Liu Ren, the Chinese almanac, Feng Shui plates, Kangxi strokes, Chinese names, and annual hexagrams.

## Install

The installer is a Node CLI, and it declares Node.js 22.20 or later. Run this in your project:

```bash
npx skills add lushnone/fengshui-mcp-skills
```

The installer detects the coding agents on your machine and installs the skill for them. It works with more than 75 agents, including Claude Code, CodeBuddy, Cursor, GitHub Copilot, Windsurf, Codex, OpenCode, Gemini CLI, Cline, Roo Code, Trae, and Qoder.

```bash
# Install for all projects
npx skills add lushnone/fengshui-mcp-skills -g

# Install only for selected agents
npx skills add lushnone/fengshui-mcp-skills -a claude-code -a cursor -a codebuddy

# Install for all detected agents
npx skills add lushnone/fengshui-mcp-skills --all

# See what is in the repository first
npx skills add lushnone/fengshui-mcp-skills --list
```

## Connect

One server URL gives you every tool:

1. Add `https://fengshui.tools/mcp` as an MCP server in your agent.
2. Your agent opens a browser. Sign in with the email code sent by the site, then choose Allow.
3. Close the browser and go back to your agent. It is connected. No API key and no copy and paste.

If you would rather keep the tool list short, each tradition also has its own address, such as `https://fengshui.tools/mcp/bazi`. The full list is in `references/tool-catalog.md`.

## Free credits

A signed-in account gets 50 free credits every day, reset at 00:00 Asia/Shanghai. A normal chart call costs 1 credit. Larger chart calls cost 2 credits. Health checks and tool listing cost nothing. Paid plans and credit packs are at `https://fengshui.tools`.

## What you can ask

- Cast a BaZi chart or find a birth window from four pillars.
- Build a Zi Wei Dou Shu chart or check transits.
- Cast a Liu Yao, Mei Hua, Taiyi, Da Liu Ren, or Xiao Liu Ren reading.
- Look up a day or month in the Chinese almanac, or find an annual hexagram.
- Read a Feng Shui plate, check Kangxi strokes, score a Chinese name, or generate name candidates.

Traditional divination is cultural reference. The skill does not give verdicts about health, law, money, or safety.

Birth dates, birthplaces, and names are sent only when the chosen tool needs them.

## About

This skill is maintained by Lushn (陆升), who studies traditional Chinese divination in the Shao lineage of Yijing scholarship. The line starts from Mei Hua Yi Shu and traces back to Shao Yong (Shao Kangjie, 1011–1077) of the Northern Song; in recent times it was taught by Shao Weihua and Shao Weizhong, and Shao Gang is the contemporary heir.

The calculations follow how this lineage reads each method, checked line by line against the classic texts. Schools of Chinese divination each weigh things differently, and this is one reading among them. We set down where each step comes from so a learner can compare it with their own. If you read a chart differently, we would like to hear from you.

- Lushn's site: https://lushn.one
- Shao Gang's official site: https://shaogn.com and https://shaogn.cn
- Study community on Reddit: [r/Shaoyong](https://www.reddit.com/r/Shaoyong/)

## License

Free to use, copy, and modify.
