---
name: fengshui-mcp
description: |
  Use the free Feng Shui and Chinese astrology MCP tools at fengshui.tools. Covers BaZi (four pillars), Zi Wei Dou Shu, Qi Men Dun Jia, Liu Yao, Mei Hua Yi Shu, Taiyi Shen Shu, Da Liu Ren, Xiao Liu Ren, Chinese almanac, Feng Shui plates, Chinese zodiac, calendar utilities, Kangxi strokes, Chinese name scoring and generation, and the annual hexagram.
  Triggers (English): bazi chart, four pillars, chinese astrology, ziwei chart, qimen dunjia board, liuyao casting, meihua casting, taiyi shen shu, da liu ren, xiao liu ren, chinese almanac, huangli, feng shui compass, flying stars, bagua, kangxi strokes, chinese name generator, name score, annual hexagram.
  触发词（简体）：八字排盘、四柱、紫微斗数、奇门遁甲、六爻起卦、梅花易数、太乙、大六壬、小六壬、黄历、老黄历、风水罗盘、玄空飞星、八宅、紫白、康熙字典笔画、起名、测名、公司起名、笔名、值年卦。
  触发詞（繁體）：八字排盤、四柱、紫微斗數、奇門遁甲、六爻起卦、梅花易數、太乙、大六壬、小六壬、黃曆、農民曆、風水羅盤、玄空飛星、八宅、紫白、康熙字典筆畫、取名、測名、公司命名、筆名、值年卦。
  トリガー（日本語）：八字、四柱推命、紫微斗数、奇門遁甲、六爻、梅花易数、太乙神数、大六壬、小六壬、黄暦、風水、風水盤、羅盤、玄空飛星、八宅、紫白、康熙字典の画数、姓名判断、命名、会社名、ペンネーム、値年卦。
  트리거(한국어): 사주, 사주팔자, 만세력, 자미두수, 기문둔갑, 육효, 매화역수, 태을신수, 대육임, 소육임, 황력, 풍수, 나경, 현공비성, 팔택, 자백, 강희자전 획수, 작명, 이름 감정, 회사명, 필명, 치년괘.
metadata:
  version: "1.1.0"
  author: voidforall
  license: free
  keywords:
    - bazi
    - four pillars
    - ziwei
    - qimen dunjia
    - liuyao
    - meihua
    - taiyi
    - da liu ren
    - xiao liu ren
    - almanac
    - feng shui
    - flying stars
    - bagua
    - kangxi strokes
    - chinese naming
    - annual hexagram
    - 八字排盘
    - 紫微斗数
    - 奇门遁甲
    - 六爻
    - 风水罗盘
    - 起名
    - 八字排盤
    - 紫微斗數
    - 奇門遁甲
    - 六爻
    - 風水羅盤
    - 取名
---

# Feng Shui MCP

This skill helps an agent use the free MCP services published at fengshui.tools. Each URL below is a separate MCP server. The tools return calculated chart data from the service.

## When to use

Use this skill when the user asks for a Chinese astrology or Feng Shui calculation, a chart, a casting, an almanac lookup, a compass or plate reading, Kangxi stroke counts, Chinese name candidates, or an annual hexagram. Match the request to one of the endpoints in the table, then follow the workflow below.

Do not use this skill for medical, legal, financial, or safety decisions. Traditional divination is cultural reference. Phrase results as conditions and tendencies, never as certainties.

## Endpoints

One server at `https://fengshui.tools/mcp` exposes every tool below. The per-tradition addresses are optional, for clients that should see only one tradition.

| Endpoint | Tools | What it is for |
|---|---|---|
| `/mcp/bazi` | `bazi_compute`, `bazi_reverse`, `bazi_luck`, `bazi_dayun`, `bazi_yunshi_curve` | Natal BaZi chart, reverse lookup, life phases, fortune curve |
| `/mcp/liuyao` | `liuyao_compute` | Liu Yao casting |
| `/mcp/qimen` | `qimen_compute` | Qi Men Dun Jia board |
| `/mcp/ziwei` | `ziwei_compute`, `ziwei_horoscope` | Zi Wei Dou Shu natal chart and transits |
| `/mcp/almanac` | `almanac_day`, `almanac_month` | Chinese almanac for a day or a month |
| `/mcp/meihua` | `meihua_compute` | Mei Hua Yi Shu casting |
| `/mcp/taiyi` | `taiyi_compute` | Taiyi Shen Shu chart |
| `/mcp/daliuren` | `daliuren_compute` | Da Liu Ren chart |
| `/mcp/xiaoliuren` | `xiaoliuren_compute` | Xiao Liu Ren casting |
| `/mcp/zodiac` | `zodiac_compute` | Chinese zodiac for an instant |
| `/mcp/fengshui-plate` | `fengshui_compute` | Feng Shui plates: Ba Zhai, Xuankong, Zi Bai, Ming Zhai, San Yuan, Luo Pan |
| `/mcp/calendar` | `mcp_ping`, `calendar_ganzhi_pillars` | Health check and four pillars from an instant |
| `/mcp/kangxi` | `kangxi_lookup` | Kangxi stroke count, wuxing, pinyin for one character |
| `/mcp/naming-score` | `naming_score` | Score a personal name |
| `/mcp/naming-generate` | `naming_generate` | Generate given-name candidates |
| `/mcp/naming-company` | `naming_company_score` | Score a company trade name |
| `/mcp/naming-pen` | `naming_pen_generate` | Generate pen-name candidates |
| `/mcp/zhinian-gua` | `zhinian_annual_hexagram` | Annual hexagram for a historical year |

The list of supported tools is in `references/tool-catalog.md`.

## Workflow

1. Decide which endpoint matches the question. Ask for missing inputs before calling, and tell the user which inputs the service needs.
2. Authorize with OAuth 2.1 and PKCE. Steps and discovery URLs are in `references/oauth.md`. Send the access token as `Authorization: Bearer <token>`.
3. Call `initialize` on `https://fengshui.tools/mcp`, then `tools/list`. Read field names and types from the returned `inputSchema` before calling a tool.
4. Call `tools/call` with the tool name and the collected arguments. One endpoint exposes only its own tools.
5. Explain the returned data in the user's language. Report the inputs used, name the chart fields you actually received, and keep conclusions conditional. Do not invent numbers that the tool did not return.

## Explaining first connection

When a user asks how to connect, give these three steps:

1. Add the MCP server `https://fengshui.tools/mcp` in the client. Choose OAuth 2.1 with PKCE if asked.
2. The client opens a browser. The user signs in with the email code and chooses Allow.
3. The user closes the browser and returns to the client. The connection is ready and no API key was copied.

The client can read the account's daily free credits after connecting. Point the user to the README for the same steps in their language.

## Credits

A signed-in account receives 50 free credits every day, reset at 00:00 Asia/Shanghai. One normal `tools/call` costs 1 credit. `bazi_luck`, `bazi_dayun`, `bazi_yunshi_curve`, `ziwei_horoscope`, and `naming_generate` cost 2 credits. `mcp_ping`, `initialize`, and `tools/list` cost nothing. Paid plans and credit packs are described at `https://fengshui.tools`.

If a tool returns a credit error, tell the user plainly that the daily free allowance is used up and point them to the site. Do not retry the same call in a loop.

## Safety and honesty

- No verdicts about fate, health, marriage, or money. Say what the chart shows and what it does not decide.
- A remote reading cannot see the building or the land. For Feng Shui, say when a site visit would be needed.
- When an input is missing, say which assumption was used. For example, an unknown birth hour may be handled by a noon default only when the user accepts it.
- Birth dates, birthplaces, and names are personal data. Send only what the chosen tool needs.

## References

- `references/oauth.md`: OAuth 2.1 with PKCE, token refresh, and common errors.
- `references/tool-catalog.md`: all endpoints, tool names, and three-language trigger words.
