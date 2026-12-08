# 풍수 MCP 스킬

[English](README.en.md) | [简体中文](README.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

AI 코딩 에이전트를 위한 무료 스킬입니다. 사주(八字) 명반, 자미두수, 기문둔갑, 육효, 매화역수, 태을, 대육임, 소육임, 황력, 풍수반, 강희자전 획수, 중국어 작명, 치년괘 같은 역술 계산을 에이전트에서 바로 쓸 수 있게 해 줍니다.

## 설치

설치 프로그램은 Node CLI이고 Node.js 22.20 이상이 필요합니다. 프로젝트 디렉터리에서 실행하세요.

```bash
npx skills add lushnone/fengshui-mcp-skills
```

쓰고 있는 컴퓨터에 설치된 코딩 에이전트를 찾아 각각에 스킬을 넣어 줍니다. Claude Code, CodeBuddy, Cursor, GitHub Copilot, Windsurf, Codex, OpenCode, Gemini CLI, Cline, Roo Code, Trae, Qoder 등 75종이 넘는 에이전트를 지원합니다.

```bash
# 모든 프로젝트에서 쓰도록 전역에 설치
npx skills add lushnone/fengshui-mcp-skills -g

# 쓰는 에이전트만 골라서 설치
npx skills add lushnone/fengshui-mcp-skills -a claude-code -a cursor -a codebuddy

# 감지된 에이전트 전부에 설치
npx skills add lushnone/fengshui-mcp-skills --all

# 먼저 저장소에 뭐가 있는지 보기
npx skills add lushnone/fengshui-mcp-skills --list
```

## 연결

MCP 서버 주소 하나만 추가하면 모든 도구를 씁니다.

1. 에이전트에 MCP 서버 `https://fengshui.tools/mcp`를 추가합니다.
2. 에이전트가 브라우저를 엽니다. 사이트에서 보낸 메일의 인증 코드로 로그인하고 '허용'을 누릅니다.
3. 브라우저를 닫고 에이전트로 돌아오면 연결이 끝납니다. API 키도, 복사해서 붙여넣을 것도 없습니다.

도구 목록을 줄이고 싶으면 술법별 주소(예: `https://fengshui.tools/mcp/bazi`)를 따로 추가해도 됩니다. 전체 목록은 `references/tool-catalog.md`에 있습니다.

## 무료 크레딧

로그인한 계정에는 매일 50 크레딧이 주어지고 베이징 시간 0시에 초기화됩니다. 보통 감정은 1 크레딧, 무거운 명반은 2 크레딧이고, 상태 확인과 도구 목록은 차감하지 않습니다. 유료 플랜과 크레딧 팩은 `https://fengshui.tools`에 있습니다.

## 무엇을 물어볼 수 있나

- 사주 명식을 뽑고, 사주 네 기둥에서 태어난 시간대를 역산합니다.
- 자미두수 명반을 뽑고 유년을 봅니다.
- 육효, 매화, 태을, 대육임, 소육임으로 괘를 세웁니다.
- 어느 날, 어느 달의 황력을 보거나 치년괘를 찾습니다.
- 풍수반을 읽고, 강희자전 획수를 확인하고, 중국어 이름을 채점하거나 이름 후보를 받습니다.

전통 역술은 문화적 참고일 뿐입니다. 건강, 법률, 금전, 안전에 대해 단정하지 않습니다.

생년월일, 출생지, 이름은 고른 도구가 실제로 필요로 할 때만 전송됩니다.

## 운영

이 스킬은 陸升(Lushn)이 관리합니다. 陸升이 배운 역술은 『매화역수』에서 시작해 북송의 邵雍(소옹, 邵康節, 1011–1077)이 세운 상수학으로 이어집니다. 근대에는 邵偉華와 邵偉中 두 선생이 강학으로 널리 전했고, 지금의 전승자는 邵剛입니다.

계산은 사문(師門)의 읽는 방식대로 구현하고, 그 위에 고전 원문과 항목별로 대조했습니다. 역술은 유파마다 무게를 두는 곳이 달라서, 저희도 그중 한 갈래일 뿐입니다. 어디서 온 해석이고 근거가 무엇인지 적어 두었으니 학습자가 자기 읽기와 견줘 볼 수 있습니다. 다르게 읽으시는 분의 의견도 환영합니다.

- 陸升의 사이트: https://lushn.one
- 邵剛 사문 공식 사이트: https://shaogn.com , https://shaogn.cn
- Reddit 학습 커뮤니티: [r/Shaoyong](https://www.reddit.com/r/Shaoyong/)

## 라이선스

자유롭게 사용하고 복제하고 수정할 수 있습니다.
