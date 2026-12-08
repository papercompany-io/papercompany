# PaperCompany

[한국어](README.md)

A tycoon game about starting a company in Korea. Made for the game category of the 2026 Digital Contents Development Contest.

You play one founder's whole career, from age 30 with a desk in a studio apartment to retirement at 65.
Build an MVP, hire people, send letters to investors to open a round, then IPO, sell, or go bankrupt. Whatever money and reputation you end up with carries into the next company.

It started from playing Startup Company and wishing the game didn't end after one company.
Funding stages, government loans, taxes and places like Pangyo and Teheran-ro follow how things work in Korea, and effect numbers are hidden on purpose.
You don't see how much a perk raises satisfaction; you read what your staff say in the messenger and decide from that.

The game itself is in Korean only.

![Office](docs/shots/ui/03-큰사무실.png)

## Run
```
npm install
npm run dev
```
`http://localhost:5173`

For the desktop (Electron) build, build first:
```
npm run build
npm start
```
Packaged builds: `npm run package:win`, `npm run package:mac`. Output goes to `release/`.

### Messenger AI chat (optional)
You can type anything to your staff in the messenger. To have a real LLM answer, put an OpenRouter key in `.env` at the repo root:
```
OPENROUTER_API_KEY=sk-or-...
OPENROUTER_TALK_MODEL=        # leave empty for the default model
```
Without a key the game answers with keyword rules and prewritten lines. Either way the LLM only talks; what actually happens in the game is decided by the game rules.
The packaged Electron app looks for `.env` in its user data folder first.

## Server
Accounts, cloud saves and the weekly challenge run on Cloudflare Workers (D1, R2). The same Worker serves the web build (`dist-web`).
Weekly challenge scores are checked by replaying the whole run on the server.

Config, API and the values to fill in before deploying are in `server/auth/README.md` (Korean).

## Layout
- `src/core/` — game rules. No UI dependency, runs headless, same seed gives the same result
- `src/data/*.json` — all numbers and content. Format in `docs/CONTENT_SCHEMA.md`
- `src/ui/` — React screens. The app windows in the left menu are in `src/ui/apps/`
- `electron/` — desktop app, OpenRouter calls
- `server/` — Worker (accounts, multiplayer, chat API), DB schema in `migrations/`
- `scripts/sim/` — balancing bot
- `playtest/` — tools that launch Electron, click through and take screenshots
- `docs/` — design docs (Korean). Every rule or number change gets a numbered entry in `docs/ASSUMPTIONS.md`

## Balancing bot
A bot plays full careers without a screen and prints the results. When changing numbers, run the same seed before and after.
```
npm run sim -- 20 1 --one     # 20 runs, seed 1
```

## Tests
```
npm run test:replay           # same input, same result
npm run test:online           # server API on local workerd
bun test server               # needs bun
```

## Notes
- The office and staff pixel art is drawn in code. Fonts are Galmuri and Pretendard (licenses in `src/assets/fonts/`).
- PNG images like feature icons and logos, and the background music, were made with generative AI.
- A good part of the code was written together with Claude Code.
- All company and investor names in the game are made up.
