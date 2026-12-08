# 風水 MCP 技能

一個免費的 Skill，教 AI 助理使用 `fengshui.tools` 提供的公開 MCP 服務。它給出觸發詞、入口地圖、授權流程與額度規則。工具參數一律從服務讀取，本專案不另存一份會過期的參數表。

## 安裝

需要 Node.js 22.20 或更新版本。在專案目錄執行：

```bash
npx skills add lushnone/fengshui-mcp-skills
```

安裝器會偵測電腦上已有的程式設計 Agent，並為它們各自安裝這份技能。它支援 75 種以上 Agent，包括 Claude Code、CodeBuddy、Cursor、GitHub Copilot、Windsurf、Codex、OpenCode、Gemini CLI、Cline、Roo Code、Trae、Qoder 等。

```bash
# 安裝到全域，供所有專案使用
npx skills add lushnone/fengshui-mcp-skills -g

# 只安裝到指定 Agent
npx skills add lushnone/fengshui-mcp-skills -a claude-code -a cursor -a codebuddy

# 安裝到所有偵測到的 Agent，無須逐項確認
npx skills add lushnone/fengshui-mcp-skills --all

# 先看倉庫裡有哪些技能
npx skills add lushnone/fengshui-mcp-skills --list

# 不安裝，暫時使用一次
npx skills use lushnone/fengshui-mcp-skills@fengshui-mcp
```

## 安裝後如何連線

不需要 API key，三步完成：

1. 在 Agent 裡加入一個 MCP 服務，例如 `https://fengshui.tools/mcp/bazi`。用戶端問授權方式時，選 OAuth 2.1 與 PKCE。
2. Agent 會開啟瀏覽器。用電子郵件驗證碼登入，然後點「允許」確認這個用戶端。
3. 關掉瀏覽器回到 Agent，連線就完成了。Agent 能讀到帳號裡的每日免費額度。

支援動態註冊的用戶端會自己完成註冊。如果你的用戶端一定要填 client id，用它的 OAuth 登入選項讓它自行註冊即可。

具體 discovery 網址與 token 端點見 `references/oauth.md`。

## 包含內容

- `SKILL.md`：技能本文，以英文撰寫，description 與關鍵詞同時涵蓋英文、簡體中文、繁體中文。
- `references/tool-catalog.md`：18 個 MCP 入口、工具名稱與三語觸發詞。
- `references/oauth.md`：標準授權流程、discovery 網址、換取 token、常見錯誤。

## 免費額度

登入帳號每天有 50 credits，依北京時間 00:00 重設。普通工具呼叫扣 1 credit，較重的排盤工具扣 2，健康檢查與讀取工具清單不扣。本站提供訂閱與額度包，詳見 `https://fengshui.tools`。

## 文件語言

`README.md` 是英文真源，`README.zh-CN.md` 與 `README.zh-TW.md` 依各自讀者的習慣撰寫，不做逐句直譯。`SKILL.md` 本文保持英文，作為唯一指令真源；它的描述與關鍵詞含三種語言，使用者以其中任一種提問都能觸發。

## 使用邊界

傳統術數僅作文化參考。技能要求 Agent 只回報工具實際回傳的盤面欄位，以條件句表達結論，不對健康、法律、金錢或安全下判斷。生日與姓名只在所選工具確實需要時才傳送。

## 許可

可免費使用、複製與修改。
