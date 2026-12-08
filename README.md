# 페이퍼컴퍼니

[English](README.en.md)

한국에서 스타트업을 차려 키우는 타이쿤 게임입니다. 2026 디지털콘텐츠개발대회 게임 부문 출품작입니다.

서른 살에 원룸 책상 하나로 시작해서 65살에 은퇴할 때까지, 창업자 한 명의 커리어를 플레이합니다.
MVP 만들고, 사람 뽑고, 투자사에 레터 보내서 라운드 열고, 상장하거나 팔거나 망하면 그 돈과 명성을 들고 다음 회사를 차립니다.

Startup Company를 하다가 회사 하나 키우면 끝나는 게 아쉬워서 만들기 시작했습니다.
투자 단계, 정책자금 대출, 세금, 판교·테헤란로 같은 건 한국 기준으로 맞췄고, 효과 수치는 일부러 안 보여 줍니다.
복지 하나가 만족도를 얼마나 올리는지 대신 직원이 메신저로 하는 말을 보고 판단하는 게임입니다.

![사무실](docs/shots/ui/03-큰사무실.png)

## 실행
```
npm install
npm run dev
```
`http://localhost:5173`

데스크톱(Electron)으로 띄우려면 빌드부터 해야 합니다.
```
npm run build
npm start
```
배포용은 `npm run package:win`, `npm run package:mac`. 결과물은 `release/`에 생깁니다.

### 메신저 AI 대화 (선택)
메신저에서 직원한테 아무 말이나 칠 수 있습니다. 실제 LLM이 받게 하려면 루트에 `.env`를 만들고 OpenRouter 키를 넣으면 됩니다.
```
OPENROUTER_API_KEY=sk-or-...
OPENROUTER_TALK_MODEL=        # 비우면 기본 모델
```
키가 없으면 키워드 규칙과 미리 써 둔 대사로 대답합니다. 어느 쪽이든 LLM은 말만 하고, 게임에 미치는 효과는 게임 규칙이 정합니다.
Electron 설치본은 사용자 데이터 폴더의 `.env`를 먼저 봅니다.

## 서버
계정, 클라우드 저장, 주간 도전이 Cloudflare Workers(D1, R2) 위에서 돌아갑니다. 웹 빌드(`dist-web`)도 같은 Worker가 내보냅니다.
주간 도전 점수는 서버가 플레이 기록을 처음부터 다시 돌려서 확인합니다.

설정, API, 배포 전에 채울 값은 `server/auth/README.md`에 정리해 뒀습니다.

## 폴더
- `src/core/` — 게임 규칙. 화면이랑 분리돼 있어서 UI 없이도 돌고, 시드가 같으면 결과도 같음
- `src/data/*.json` — 수치랑 콘텐츠 전부. 형식은 `docs/CONTENT_SCHEMA.md`
- `src/ui/` — React 화면. 왼쪽 메뉴의 앱 창들은 `src/ui/apps/`
- `electron/` — 데스크톱 앱, OpenRouter 호출
- `server/` — Worker (계정, 멀티플레이, 대화 API), DB 스키마는 `migrations/`
- `scripts/sim/` — 밸런스 봇
- `playtest/` — Electron을 띄워서 직접 눌러 보고 화면 찍는 도구
- `docs/` — 설계 문서. 규칙이나 수치를 바꾼 이유는 `docs/ASSUMPTIONS.md`에 번호 붙여서 기록

## 밸런스 봇
화면 없이 봇이 커리어 전체를 플레이하고 결과를 찍어 줍니다. 수치를 바꾸면 같은 시드로 전후를 비교합니다.
```
npm run sim -- 20 1 --one     # 20판, 시드 1
```

## 시험
```
npm run test:replay           # 같은 입력이면 같은 결과가 나오는지
npm run test:online           # 로컬 workerd로 서버 API
bun test server               # bun 따로 설치
```

## 참고
- 사무실과 직원 픽셀 아트는 코드로 그렸고, 글꼴은 Galmuri, Pretendard를 씁니다. (라이선스는 `src/assets/fonts/`)
- 기능 아이콘, 로고 같은 PNG 그림과 배경음악은 생성형 AI로 만들었습니다.
- 코드 상당 부분을 Claude Code와 같이 짰습니다.
- 게임에 나오는 회사, 투자사 이름은 전부 지어낸 것입니다.
