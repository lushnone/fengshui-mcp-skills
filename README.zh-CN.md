# 风水 MCP 技能

一个免费的 Skill，教 AI 助手使用 `fengshui.tools` 提供的公开 MCP 服务。它给出触发词、入口地图、授权流程和额度规则。工具参数始终从服务读取，本仓库不另存一份会过时的参数表。

## 安装

需要 Node.js 22.20 或更高版本。在项目目录执行：

```bash
npx skills add lushnone/fengshui-mcp-skills
```

安装器会检测机器上已有的编程 Agent，并为它们各自安装这份技能。它支持 75 种以上 Agent，包括 Claude Code、CodeBuddy、Cursor、GitHub Copilot、Windsurf、Codex、OpenCode、Gemini CLI、Cline、Roo Code、Trae、Qoder 等。

```bash
# 安装到全局，供所有项目使用
npx skills add lushnone/fengshui-mcp-skills -g

# 只安装到指定 Agent
npx skills add lushnone/fengshui-mcp-skills -a claude-code -a cursor -a codebuddy

# 安装到所有检测到的 Agent，无需逐项确认
npx skills add lushnone/fengshui-mcp-skills --all

# 先看仓库里有哪些技能
npx skills add lushnone/fengshui-mcp-skills --list

# 不安装，临时使用一次
npx skills use lushnone/fengshui-mcp-skills@fengshui-mcp
```

## 安装后如何连接

不需要 API key，三步完成：

1. 在 Agent 里添加一个 MCP 服务，例如 `https://fengshui.tools/mcp/bazi`。客户端问授权方式时，选 OAuth 2.1 与 PKCE。
2. Agent 会打开浏览器。用邮箱验证码登录，然后点「允许」确认这个客户端。
3. 关掉浏览器回到 Agent，连接就完成了。Agent 能读到账号里的每日免费额度。

支持动态注册的客户端会自己完成注册。如果你的客户端一定要填 client id，用它的 OAuth 登录选项让它自行注册即可。

具体 discovery 地址与 token 端点见 `references/oauth.md`。

## 包含内容

- `SKILL.md`：技能正文，用英语写，description 与关键词同时覆盖英语、简体中文、繁体中文。
- `references/tool-catalog.md`：18 个 MCP 入口、工具名和三语触发词。
- `references/oauth.md`：标准授权流程、discovery 地址、换取 token、常见错误。

## 免费额度

登录账号每天有 50 credits，按北京时间 00:00 重置。普通工具调用扣 1 credit，较重的排盘工具扣 2，健康检查和读取工具清单不扣。站点提供订阅与额度包，见 `https://fengshui.tools`。

## 文档语言

`README.md` 是英文真源，`README.zh-CN.md` 与 `README.zh-TW.md` 按各自读者的习惯写，不做逐句直译。`SKILL.md` 正文保持英文，作为唯一指令真源；它的描述和关键词含三种语言，用户用其中任一种提问都能触发。

## 使用边界

传统术数只作文化参考。技能要求 Agent 只报工具实际返回的盘面字段，用条件句表达结论，不对健康、法律、金钱或安全下判断。生日与姓名只在所选工具确实需要时才发送。

## 许可

可免费使用、复制和修改。
