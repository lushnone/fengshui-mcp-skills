# 風水 MCP 技能

一個免費的 Agent Skill，讓 AI 助理連接 `fengshui.tools` 提供的 MCP 服務。它給出觸發詞、入口地圖、OAuth 授權流程與額度規則。參數結構一律由執行中的服務透過 `tools/list` 回傳，本專案不另存一份會過期的參數表。

## 包含內容

- `SKILL.md`：技能本文，以英文撰寫，description 與關鍵詞同時涵蓋英文、簡體中文、繁體中文。
- `references/tool-catalog.md`：18 個 MCP 入口、工具名稱與三語觸發詞。
- `references/oauth.md`：OAuth 2.1 與 PKCE、discovery 網址、換取 token、常見錯誤。

## 安裝

把整個專案複製到你的 Agent 技能目錄。macOS 上 CodeBuddy 的路徑是 `~/.codebuddy/skills/fengshui-mcp/`。Agent 會讀取 `SKILL.md`，並依需要開啟 `references/` 下的兩份檔案。

不需要 API key。用戶端走 OAuth 授權，由服務簽發 bearer token，步驟見 `references/oauth.md`。

## 免費額度

登入帳號每天有 50 credits，依北京時間 00:00 重設。普通 `tools/call` 扣 1 credit，較重的排盤工具扣 2，健康檢查與讀取工具清單不扣。本站提供訂閱與額度包，服務端文件在 `fengshui-tools/docs/mcp-pricing.md`。

## 文件語言

本專案用三種語言說明同一個技能。`README.md` 是英文真源，`README.zh-CN.md` 與 `README.zh-TW.md` 依各自讀者的習慣撰寫，不做逐句直譯。`SKILL.md` 本文保持英文，作為唯一指令真源；它的描述與關鍵詞含三種語言，使用者以其中任一種提問都能觸發。

## 使用邊界

傳統術數僅作文化參考。技能要求 Agent 只回報工具實際回傳的盤面欄位，以條件句表達結論，不對健康、法律、金錢或安全下判斷。生日與姓名只在所選工具確實需要時才傳送。

## 授權

可免費使用、複製與修改。內容未使用任何網路翻譯服務產生。
