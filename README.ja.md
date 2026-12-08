# 風水 MCP スキル

[English](README.en.md) | [简体中文](README.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

AI コーディングエージェント向けの無料スキルです。八字（四柱）、紫微斗数、奇門遁甲、六爻、梅花易数、太乙、大六壬、小六壬、黄暦、風水盤、康熙字典の画数、中国語の命名、値年卦といった術数の計算を、エージェントからそのまま使えるようにします。

## インストール

インストーラーは Node 製の CLI で、Node.js 22.20 以降が必要です。プロジェクトのディレクトリで実行します。

```bash
npx skills add lushnone/fengshui-mcp-skills
```

お使いのマシンにあるコーディングエージェントを検出し、それぞれにスキルを入れてくれます。Claude Code、CodeBuddy、Cursor、GitHub Copilot、Windsurf、Codex、OpenCode、Gemini CLI、Cline、Roo Code、Trae、Qoder など 75 種類以上のエージェントに対応しています。

```bash
# すべてのプロジェクトで使えるようにグローバルへ入れる
npx skills add lushnone/fengshui-mcp-skills -g

# 使うエージェントだけを指定する
npx skills add lushnone/fengshui-mcp-skills -a claude-code -a cursor -a codebuddy

# 検出されたエージェントすべてに入れる
npx skills add lushnone/fengshui-mcp-skills --all

# 先にリポジトリの中身を見る
npx skills add lushnone/fengshui-mcp-skills --list
```

## 接続

MCP サーバーを 1 つ追加するだけで、すべてのツールが使えます。

1. エージェントに MCP サーバー `https://fengshui.tools/mcp` を追加します。
2. エージェントがブラウザを開きます。サイトから届くメールの認証コードでログインし、「許可」を選びます。
3. ブラウザを閉じてエージェントに戻れば接続完了です。API キーの発行も、コピー＆ペーストも要りません。

ツール一覧を絞りたいときは、術式ごとのアドレス（例 `https://fengshui.tools/mcp/bazi`）を使うこともできます。全リストは `references/tool-catalog.md` にあります。

## 無料クレジット

ログインしたアカウントには毎日 50 クレジットが付き、北京時間の 0 時にリセットされます。通常の鑑定は 1 クレジット、重い盤は 2 クレジット、ヘルスチェックとツール一覧は消費しません。有料プランとクレジットパックは `https://fengshui.tools` にあります。

## 何を聞けるか

- 八字の命式を出す。四柱から生まれた時間帯を逆算する。
- 紫微斗数の命盤を出し、流年を見る。
- 六爻・梅花・太乙・大六壬・小六壬で卦を立てる。
- ある日、ある月の黄暦を見る。値年卦を調べる。
- 風水盤を読む。康熙字典の画数を調べる。中国語の名前を採点する。名前の候補を出す。

伝統的な術数は文化としての参考情報です。健康、法律、金銭、安全について断定的な判断はしません。

生年月日、出生地、氏名は、選んだツールが本当に必要とするときだけ送信されます。

## 運営について

このスキルは陸升（Lushn）が維持しています。陸升が学んだ術数は『梅花易数』に始まり、北宋の邵雍（邵康節、1011–1077）の象数の学を源とします。近世には邵偉華・邵偉中の両先生が講学で広め、現在の伝承者は邵剛です。

計算は師門の読み方に沿って実装し、そのうえで古典の原文と一項目ずつ突き合わせています。術数の世界では流派ごとに重きを置くところが違い、当方もそのうちの一つにすぎません。どこから来た読み方なのか、根拠は何かを書き残しているので、学習者が自分の読み方と照らし合わせられます。違う読み方をされる方からのご意見も歓迎します。

- 陸升のサイト: https://lushn.one
- 邵剛師門の公式サイト: https://shaogn.com 、 https://shaogn.cn
- Reddit の学習コミュニティ: [r/Shaoyong](https://www.reddit.com/r/Shaoyong/)

## ライセンス

無料で利用、複製、改変できます。
