# Tool catalog and trigger words

This file maps user language to MCP endpoints. It lists tool names and purposes only. Parameter schemas must come from `tools/list` at runtime, as stated in `fengshui-tools/docs/mcp.md`.

Base URL: `https://fengshui.tools`. Every endpoint is a separate MCP server.

| Endpoint | Tools | Purpose | English triggers | 简体触发词 | 繁體觸發詞 |
|---|---|---|---|---|---|
| `/mcp/bazi` | `bazi_compute`, `bazi_reverse`, `bazi_luck`, `bazi_dayun`, `bazi_yunshi_curve` | Natal chart, reverse birth window, life phases, fortune curve | bazi, four pillars, ba zi chart, dayun, luck flow | 八字、八字排盘、四柱、生辰八字、大运、流年运势 | 八字、八字排盤、四柱、生辰八字、大運、流年運勢 |
| `/mcp/liuyao` | `liuyao_compute` | Six Yao casting | liuyao, six yao, hexagram casting | 六爻、六爻起卦、纳甲筮法 | 六爻、六爻起卦、納甲筮法 |
| `/mcp/qimen` | `qimen_compute` | Qi Men Dun Jia board | qimen, dunjia, qimen dunjia chart | 奇门、奇门遁甲、遁甲盘 | 奇門、奇門遁甲、遁甲盤 |
| `/mcp/ziwei` | `ziwei_compute`, `ziwei_horoscope` | Zi Wei Dou Shu natal chart and transits | ziwei, zi wei dou shu, purple star astrology | 紫微、紫微斗数、紫微盘、流年紫微 | 紫微、紫微斗數、紫微盤、流年紫微 |
| `/mcp/almanac` | `almanac_day`, `almanac_month` | Daily and monthly almanac | almanac, huangli, chinese calendar, suitable and avoid acts | 黄历、老黄历、宜忌、黄道吉日、择日 | 黃曆、農民曆、宜忌、黃道吉日、擇日 |
| `/mcp/meihua` | `meihua_compute` | Mei Hua Yi Shu casting | meihua, mei hua yi shu, plum blossom divination | 梅花、梅花易数、体用卦 | 梅花、梅花易數、體用卦 |
| `/mcp/taiyi` | `taiyi_compute` | Taiyi Shen Shu chart | taiyi, tai yi shen shu | 太乙、太乙神数 | 太乙、太乙神數 |
| `/mcp/daliuren` | `daliuren_compute` | Da Liu Ren chart | da liu ren, daliuren | 大六壬、六壬 | 大六壬、六壬 |
| `/mcp/xiaoliuren` | `xiaoliuren_compute` | Xiao Liu Ren casting | xiao liu ren, xiaoliuren | 小六壬、诸葛马前课 | 小六壬、諸葛馬前課 |
| `/mcp/zodiac` | `zodiac_compute` | Chinese zodiac for an instant | zodiac, shengxiao, chinese animal year | 生肖、属相、十二生肖 | 生肖、屬相、十二生肖 |
| `/mcp/fengshui-plate` | `fengshui_compute` | Ba Zhai, Xuankong, Zi Bai, Ming Zhai, San Yuan, Luo Pan | feng shui, compass, flying stars, bagua, luo pan, facing degrees | 风水、罗盘、玄空飞星、八宅、紫白、明宅、三元、坐向 | 風水、羅盤、玄空飛星、八宅、紫白、明宅、三元、坐向 |
| `/mcp/calendar` | `mcp_ping`, `calendar_ganzhi_pillars` | Health check, four pillars from an instant | calendar, ganzhi, stems and branches, ping | 万年历、干支、天干地支、健康检查 | 萬年曆、干支、天干地支、健康檢查 |
| `/mcp/kangxi` | `kangxi_lookup` | Kangxi stroke count, wuxing, pinyin | kangxi strokes, character strokes, radical | 康熙字典、笔画、部首、五行属性 | 康熙字典、筆畫、部首、五行屬性 |
| `/mcp/naming-score` | `naming_score` | Score a personal name | name score, wuge, sancai, evaluate name | 测名、姓名测试、五格、三才 | 測名、姓名測試、五格、三才 |
| `/mcp/naming-generate` | `naming_generate` | Generate given-name candidates | chinese name generator, baby name, naming | 起名、取名、宝宝起名、中文名 | 取名、寶寶取名、中文名 |
| `/mcp/naming-company` | `naming_company_score` | Score a company trade name | company name score, trade name | 公司起名、公司测名、字号 | 公司命名、公司測名、字號 |
| `/mcp/naming-pen` | `naming_pen_generate` | Generate pen-name candidates | pen name, artistic name | 笔名、艺名 | 筆名、藝名 |
| `/mcp/zhinian-gua` | `zhinian_annual_hexagram` | Annual hexagram for a signed historical year | annual hexagram, zhinian gua, year trigram | 值年卦、皇極經世、年卦 | 值年卦、皇極經世、年卦 |

## Routing notes

- A request for a full BaZi reading usually needs `/mcp/bazi` first. Add `bazi_luck` or `bazi_dayun` only when the user asks about life phases or long term flow.
- A Feng Shui question about a floor plan belongs to `fengshui_compute`. A question about a person's natal chart belongs to `/mcp/bazi`, not to the Feng Shui plate.
- `bazi_reverse` works from pillars back to possible birth windows. It is not a natal chart calculator.
- Named tools that are marked `LOCKED` in the Node manifest are placeholders at the current tier. Treat them as unavailable.
- If the user asks about an interpretation rather than a calculation, use the skill to get the chart first, then explain it. Do not answer chart facts from memory.
