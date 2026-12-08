# 風水 MCP 技能

[English](README.en.md) | [简体中文](README.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

一個免費的 AI 程式設計助理技能。它能幫你用八字排盤、紫微斗數、奇門遁甲、六爻、梅花易數、太乙、大六壬、小六壬、黃曆、風水盤、康熙字典筆畫、中文命名與值年卦等工具。

## 安裝

安裝器是一個 Node 命令列工具，它要求 Node.js 22.20 或更新版本。在專案目錄執行：

```bash
npx skills add lushnone/fengshui-mcp-skills
```

安裝器會偵測電腦上已有的程式設計 Agent，並為它們安裝技能。它支援 75 種以上 Agent，包括 Claude Code、CodeBuddy、Cursor、GitHub Copilot、Windsurf、Codex、OpenCode、Gemini CLI、Cline、Roo Code、Trae、Qoder 等。

```bash
# 安裝到全域，供所有專案使用
npx skills add lushnone/fengshui-mcp-skills -g

# 只安裝到指定 Agent
npx skills add lushnone/fengshui-mcp-skills -a claude-code -a cursor -a codebuddy

# 安裝到所有偵測到的 Agent
npx skills add lushnone/fengshui-mcp-skills --all

# 先看倉庫裡有什麼
npx skills add lushnone/fengshui-mcp-skills --list
```

## 連線

加一個網址就能用全部功能：

1. 在 Agent 裡加入 MCP 服務 `https://fengshui.tools/mcp`。
2. Agent 會開啟瀏覽器。用電子郵件驗證碼登入，然後點「允許」。
3. 關掉瀏覽器回到 Agent，連線就完成了。不需要 API key，也不用複製貼上。

想讓它只看到少量工具，也可以按術式分別加入，例如 `https://fengshui.tools/mcp/bazi`，完整清單見 `references/tool-catalog.md`。

## 免費額度

登入帳號每天有 50 credits，依北京時間 00:00 重設。普通呼叫扣 1 credit，較重的排盤扣 2，健康檢查與工具清單不扣。訂閱與額度包詳見 `https://fengshui.tools`。

## 可以問什麼

- 排八字盤，或用四柱反推可能的出生時段。
- 排紫微斗數命盤，看流年。
- 起六爻、梅花、太乙、大六壬、小六壬卦。
- 查某天某月的黃曆，或查值年卦。
- 看風水盤、查康熙字典筆畫、測中文名、產生中文名候選。

傳統術數僅作文化參考，不對健康、法律、金錢或安全下判斷。

生日、出生地與姓名只在所選工具確實需要時才傳送。

## 關於我們

這個技能由陸升（Lushn）維護。陸升所習術數啟蒙於《梅花易數》，上承北宋邵雍（邵康節）的象數之學，近世經邵偉華、邵偉中諸先生講學弘傳，當代傳人為邵剛。

工具裡的演算法按師門講法實作，再逐條對照古籍原文。術數一門，各家取用各有側重，我們只是其中一路，把來路與依據寫清楚，方便學習者自行對照。若你有不同的讀法，也歡迎來信交流。

- 陸升的站：https://lushn.one
- 邵剛師門官網：https://shaogn.com 、 https://shaogn.cn
- Reddit 學習社群：[r/Shaoyong](https://www.reddit.com/r/Shaoyong/)

## 許可

可免費使用、複製與修改。
