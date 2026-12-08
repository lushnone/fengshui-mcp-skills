# 风水 MCP 技能

[English](README.en.md) | [简体中文](README.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

一个免费的 AI 编程助手技能。它能帮你用八字排盘、紫微斗数、奇门遁甲、六爻、梅花易数、太乙、大六壬、小六壬、黄历、风水盘、康熙字典笔画、中文起名和值年卦等工具。

## 安装

安装器是一个 Node 命令行工具，它要求 Node.js 22.20 或更高版本。在项目目录执行：

```bash
npx skills add lushnone/fengshui-mcp-skills
```

安装器会检测机器上已有的编程 Agent，并为它们安装技能。它支持 75 种以上 Agent，包括 Claude Code、CodeBuddy、Cursor、GitHub Copilot、Windsurf、Codex、OpenCode、Gemini CLI、Cline、Roo Code、Trae、Qoder 等。

```bash
# 安装到全局，供所有项目使用
npx skills add lushnone/fengshui-mcp-skills -g

# 只安装到指定 Agent
npx skills add lushnone/fengshui-mcp-skills -a claude-code -a cursor -a codebuddy

# 安装到所有检测到的 Agent
npx skills add lushnone/fengshui-mcp-skills --all

# 先看仓库里有什么
npx skills add lushnone/fengshui-mcp-skills --list
```

## 连接

加一个地址就能用全部功能：

1. 在 Agent 里添加 MCP 服务 `https://fengshui.tools/mcp`。
2. Agent 会打开浏览器。用邮箱验证码登录，然后点「允许」。
3. 关掉浏览器回到 Agent，连接就完成了。不需要 API key，也不用复制粘贴。

想让它只看到少量工具，也可以按术式分别添加，例如 `https://fengshui.tools/mcp/bazi`，完整清单见 `references/tool-catalog.md`。

## 免费额度

登录账号每天有 50 credits，按北京时间 00:00 重置。普通调用扣 1 credit，较重的排盘扣 2，健康检查和工具清单不扣。订阅与额度包见 `https://fengshui.tools`。

## 可以问什么

- 排八字盘，或者用四柱反推可能的出生时段。
- 排紫微斗数命盘，看流年。
- 起六爻、梅花、太乙、大六壬、小六壬卦。
- 查某天某月的黄历，或者查值年卦。
- 看风水盘、查康熙字典笔画、测中文名、生成中文名候选。

传统术数只作文化参考，不对健康、法律、金钱或安全下判断。

生日、出生地和姓名只在所选工具确实需要时才发送。

## 关于我们

这个技能由陆升（Lushn）维护。陆升所习术数启蒙于《梅花易数》，上承北宋邵雍（邵康节）的象数之学，近世经邵伟华、邵伟中诸先生讲学弘传，当代传人为邵刚。

工具里的算法按师门讲法实现，再逐条对照古籍原文。术数一门，各家取用各有侧重，我们只是其中一路，把来路和依据写清楚，方便学习者自行对照。若你有不同的读法，也欢迎来信交流。

- 陆升的站：https://lushn.one
- 邵刚师门官网：https://shaogn.com 、 https://shaogn.cn
- Reddit 学习社区：[r/Shaoyong](https://www.reddit.com/r/Shaoyong/)

## 许可

可免费使用、复制和修改。
