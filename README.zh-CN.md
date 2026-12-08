# 风水 MCP 技能

一个免费的 Agent Skill，让 AI 助手连接 `fengshui.tools` 提供的 MCP 服务。它给出触发词、入口地图、OAuth 授权流程和额度规则。参数结构始终由运行中的服务通过 `tools/list` 返回，本仓库不另存一份会过时的参数表。

## 包含内容

- `SKILL.md`：技能正文，用英语写，description 与关键词同时覆盖英语、简体中文、繁体中文。
- `references/tool-catalog.md`：18 个 MCP 入口、工具名和三语触发词。
- `references/oauth.md`：OAuth 2.1 与 PKCE、 discovery 地址、换取 token、常见错误。

## 安装

把整个仓库复制到你的 Agent 的技能目录。macOS 上 CodeBuddy 的路径是 `~/.codebuddy/skills/fengshui-mcp/`。Agent 会读 `SKILL.md`，并按需要打开 `references/` 下的两份文件。

不需要 API key。客户端走 OAuth 授权，由服务签发 bearer token，步骤见 `references/oauth.md`。

## 免费额度

登录账号每天有 50 credits，按北京时间 00:00 重置。普通 `tools/call` 扣 1 credit，较重的排盘工具扣 2，健康检查和读取工具清单不扣。站点提供订阅与额度包，服务端文档在 `fengshui-tools/docs/mcp-pricing.md`。

## 文档语言

本仓库用三种语言说明同一个技能。`README.md` 是英文真源，`README.zh-CN.md` 与 `README.zh-TW.md` 按各自读者的习惯写，不做逐句直译。`SKILL.md` 正文保持英文，作为唯一指令真源；它的描述和关键词含三种语言，用户用其中任一种提问都能触发。

## 使用边界

传统术数只作文化参考。技能要求 Agent 只报工具实际返回的盘面字段，用条件句表达结论，不对健康、法律、金钱或安全下判断。生日与姓名只在所选工具确实需要时才发送。

## 许可

可免费使用、复制和修改。内容未使用任何网络翻译服务生成。
