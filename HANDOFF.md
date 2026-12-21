# HANDOFF: bob's game Omni-Workspace
**Last Updated**: 2026-12-21
**Version**: 2.1.100 (umbrella) / bobsgameweb **v3.1.68** (product version lives only in `bobsgameweb/VERSION.md`)
**Session agent**: MiMo / fleet autopilot in C:\Users\hyper\workspace\bg

## Prompt adoption v3 transition — 2026-12-19

- Caught up from this file + MEMORY/TODO/BUILDER-PROMPT/prompts.txt; sync-merged `origin/master` (no conflicts) and pushed (`b15106c5`).
- `prompt-cycle.txt` is the per-tick canonical builder prompt (LF, 13,170 bytes, SHA-256 `eadb1ac0…` verified). Owner-declared v3 hash `33c2adec…` **not reproducible** from local bytes — recorded in `report.md`, not force-resolved.
- Builder loop cron `f531420b` `*/30` (29m rounded to 30m). Full transition + secrets-location + portfolio snapshot: **`report.md`**.
- Deploy of bobsgameweb still **BLOCKED-ON-ROBERT**. **Live backend + frontend verified 3.1.67** (`ws.bobsgame.com/healthz` and served `/assets/Config-*.js`, 2026-12-19/20) — the old "live is v3.1.60" note is stale. Disk `bobsgameweb/VERSION.md` + `server/VERSION.md` read **v3.1.68**. Local `main` **ahead 2** of `origin/main`, unpushed under the hold: `9b6d0820` (settings.layout UIVariants) + `2d380254` (audio paths → absolute `/audio/`, fixes the 24 live `/play/` audio 404s; checks 2208/2208 + tsc clean). Full delta: `report.md`.
## Session Summary - 2026-12-10 (fleet cycle 1 - gates wired, deploy held)

- **v3.1.62 (local, NOT deployed)**: mobile/whitelabel UIParity gates - MainMenuScene card
  filter now `UISurface.allows(UIParity.visible(tier), requires)`; `MenuItem.requires`;
  whitelabel BrandTokens drive header logoText/accent; compact density caps grid at 2 columns.
  surface-gates.test.ts **66/66**; typecheck clean. **Deploy BLOCKED-ON-ROBERT** (fleet standing
  hold: never push / never deploy). Live remains v3.1.60.
- **Pi autopilot `0TCEf_1B6X` ("do all") is dead** - newest `bg` Pi session is a day of
  `stopReason:"error"` turns from `mimo-v2.6-pro`. Nothing shipped from that loop.
- `git status` at root times out under load; `git log` works.

## Session Summary â€” 2026-12-10 (MiMo resume after Pi quota death)

### Git sanitization (root `bg`)
- Root cause of `git status` failure was **NOT** repo-wide corruption and does **not** need a re-clone of `bg.git`.
- Nested `okgame/lib/SDL_image/external/jpeg` HEAD commit (`191c46e8`) was missing from its object store (`cat-file: could not get object info`). Fetched `v10-SDL` from `https://github.com/libsdl-org/jpeg.git`; HEAD object restored.
- Pruned two stale `packed-refs` entries in that module (`origin/v9e-SDL`, `origin/v9f-SDL`) pointing at missing objects.
- Removed abandoned `okgame/.git/index.lock` (0 bytes, 2026-12-04).
- `git status` now works at `bg`, `okgame`, `SDL_image`, and `external/jpeg`.
- Recorded submodule pins that were already on disk: `bobsgameweb` -> `fd054c5c`, `okgame` -> `f35fc5d5` (local frozen-port compile-fix commits; 30 local vs 85 origin â€” do not force-reset), `references/editors/Pixelorama` -> `231eb82a`.
- Removed tracked junk already gone from disk (`.chunkhound/db`, `.pi/tasks/...`, `_Project.txt`, `metamcp.db`) and the leftover `steamworks_sdk_164` tree (binary SDK zip + extracted tools).

### bobsgameweb (product) â€” current truth
- **Product version**: `v3.1.60` in `bobsgameweb/VERSION.md` only. Root `bg/VERSION.md` `2.1.100` is the retired workspace-bundle line.
- **THE bob's game** = `bobsgameweb` (decision 2026-11-19). `okgame` (C++) and `bobsgameonlinejava` (Java) are **frozen port sources**.
- Last shipped work (2026-12-10): lighting preference (v3.1.57), inventory.layout UIVariants third surface (v3.1.58, `3a06baa6`), Dependabot runtime security pass (v3.1.59, `728aa96e`), help.layout UIVariants fourth surface (v3.1.60, `da3a934d`), multi-hop chunk verifier, BOM-safe VERSION parse. Prior: Daily Challenge, UIVariants harness (dashboard/leaderboard/inventory), LanceDB deploy-leak fix, parallel test runner (`fd054c5c`).
- Full unit suite green: **1880 passed, 0 failed, 43/43 suites**.
- Deploy: Hetzner Live-Only (`root@5.161.250.43`), frontend `/srv/www/bobsgame.com`, backend `/opt/bobsgameweb`, service `bobsgameweb-server` :6065. **WS host is `ws.bobsgame.com`** (`ws.bobsgameweb.com` is NXDOMAIN typo â€” never health-check it).
- Build: `npx vite build` (never `npm run build`) with `VITE_SERVER_URL=https://ws.bobsgame.com VITE_COPY_PUBLIC_DIR=false`. Deploy with `BACKEND_FORCE_TAR=1`. Never `cp -r` the full site (fills VPS disk).

### Open items (priority)
1. `OPENAI_API_KEY` unset on Hetzner (`/etc/bobsgameweb-server.env`) â€” NPC dialogue stays deterministic. **Needs Robert.**
2. Which UIVariants layouts become default â€” **user taste call**, do not silently promote.
3. GitHub Dependabot residual after v3.1.59 pass (server + root prod audit are 0; remaining are dev-only electron-builder moderates + whatever GitHub still lists until re-scan).
4. Settings grouped-vs-flat UIVariants variant â€” deferred (hard-coded layout offsets; fragile). Prefer other surfaces first.
5. Tier 3: IDEAS #7 BQt Native Bridge (C++).

### Constraints (do not regress)
- No local servers. Verify only `https://bobsgame.com/` + `https://ws.bobsgame.com/healthz`.
- Never kill processes by name; never close user browser tabs; archive rather than delete.
- `UIVariants.ts` must use hand-rolled `??`/optional-call syntax (Node `tsx` test runner cannot parse `??`/`?.` output).
- `MainMenuScene`: no nested/negation ternaries (biome blockers).
- Version bump flow: `bobsgameweb/VERSION.md` first, sync `server/VERSION.md`, CHANGELOG, commit `vX.Y.Z: ...`, then deploy + verify.

**Recurring loop**: cron job `8ba45761`, every 15 minutes, prompt "please continue to proceed as you advise" (permanent, skips while a run is active)

## Prior Session Summary â€” v3.0.88 to v3.0.96 (2026-12-05, Pi)

### Robustness Hardening (v3.0.88-v3.0.92)
- **FP bug fix**: OverdriveBattle spell charge accumulated to 0.999... never reaching 1.0 â€” epsilon threshold fix
- **148 new tests** (OverdriveBattle 53, TournamentSpectator 53, CartridgeShare 42) + batch runner scripts/run-tests.sh
- **try/catch error handling** in PuzzleScene/BattleScene OverdriveBattle bridges
- **Input validation**: TournamentSpectator (duplicate IDs, empty names, invalid winners), OverdriveBattle (NaN clamping, config safety ranges)
- **Security**: CartridgeShare size limits (512KB encoded cap, 2MB raw JSON decompression bomb guard)
- **Backend heartbeat**: stale connection cleanup (90s timeout, 30s sweep, socket.use() middleware)

### IDEAS.md Feature Implementation (v3.0.93-v3.0.96)
- **v3.0.93**: ReplayScrubber (frame-accurate scrubbing, takeover mode) + GhostRacePlayer (Sprint ghost racing) â€” IDEAS.md #9
- **v3.0.94**: WebGPULighting (WGSL deferred point-light shader, normal maps, soft shadows, torch flicker) â€” IDEAS.md #5
- **v3.0.95**: SharedArrayBufferRing (zero-copy worker ring for 100-player rooms, SharedArrayBuffer + ArrayBuffer fallback) â€” IDEAS.md #6
- **v3.0.96**: PuzzleScene integration â€” ghost race in Sprint mode, shared grid ring in multiplayer

### IDEAS.md Status: 9/10 complete
All wired into game loop except #7 (BQt Native Bridge â€” C++ side effort).

### Key Findings
- TypeScript tests run via npx tsx (not vitest) â€” custom assert helpers in src/__tests__/
- Run all tests: `node scripts/run-tests.mjs` (parallel; bash `scripts/run-tests.sh` is the older wrapper)
- Full suite: 1,808+ tests, 0 failures across 38+ suites (now 1900 / 45 suites as of v3.1.58)
- Root repo (bg) steamworks SDK objects were the `git status` walk failure â€” fixed 2026-12-10 (see above), not a re-clone.
**Last Updated**: 2026-07-08
**Version**: 2.1.96

## Session Overview & Structural Shifts
- **Omni-Engine Dashboard Consolidation**:
  - `MainMenuScene.ts` in `bobsgameweb` had several functional RPG and progression scenes unreferenced in its navigation grid.
  - Wired `ShopScene` (Item Shop & Merchant), `InventoryScene` (Equipment & Inventory), `QuestLogScene` (Quest Log & Trackers), and `SkillTreeScene` (Skill Tree & Abilities) into the unified menu system.
  - Added rich tooltips, action dispatches, and prefetching for all new entries.
- **Asset Cleanups & Vite Build Warnings**:
  - Eliminated Vite public folder warning during `LegacyMapLoader` dynamic doors import by copying `data/doors.json` to `bobsgameweb/src/data/doors.json` and cleanly importing it.
- **Workflow & Server Script Consolidation**:
  - Created `scripts/run-servers.sh` supporting `start`, `stop`, `restart`, and `status` for background dev services (Vite server on port 3000, AI Proxy on port 8080).
  - Created `scripts/build-all.sh` to handle dependencies, asset verification, and web building.
  - Archived one-off conversion scripts into `archive/scripts/` and `archive/bobsgameweb/` nondestructively.
- **Automated Verification**:
  - Created Python test runner tool `/home/jules/self_created_tools/test_runner.py` verifying all 35 test suites (100% pass rate).
  - Verified frontend UI visual output with Playwright across all 4 dashboard categories.


## What changed this session (2026-11-13)

### Dashboard consolidation Ã¢â‚¬â€ completed audit
`bobsgameweb/src/renderer/scenes/MainMenuScene.ts` is the single consolidated
dashboard: 4 high-value categories (Play Games / Creation & Editors /
Community & Progress / System & Engine), every item with a label, description,
and hover tooltip, keyboard (Q/E tabs, arrows, action) and gamepad-friendly
buttons. Audited all 42 scene files against it.

Reachable only in-world before this session, now on the dashboard with
labels + tooltips + prefetch (all use their built-in DEFAULT data, so they
open standalone safely):
- Inventory & Equipment, Shop & Trading, Skill Tree Ã¢â€ â€™ Play
- Quest Log Ã¢â€ â€™ Community (Quest Journal remains the story diary; labels now say so)

Still intentionally not a dashboard entry: BattleScene (needs live
player/enemy CombatComponents; combat is covered by Arena + Boss Rush),
Splash/GameOver/TournamentResults/PauseOverlay (flow scenes, not destinations).

### System tray Ã¢â‚¬â€ where it is and what it does
Location: Electron main process, `bobsgameweb/src/main/index.ts`
(`createTray`/`updateTrayMenu`), bridge in `src/main/preload.ts`. It exists
and is sensible: single-instance lock, close-to-tray, double-click toggles
the window, status lines, notifications.

Gap fixed this session: the tray previously managed **only** the AI proxy
(8080). It now also manages the multiplayer WS game server
(`server/index.js`, port 6065): status line, Start/Stop, Restart All Servers
covers both, and Quit Servers & Exit / `before-quit` stop both. New IPC:
`start-ws-server`, `stop-ws-server`, `get-server-status`.

Not yet verified live: the Electron binary is not downloaded in this
environment (npm TLS block below), so the tray is typechecked
(`tsc -p tsconfig.main.json`, 0 errors) but has not been clicked through.

### Runtime verification (all local processes at BelowNormal priority)
- `npx tsc --noEmit`: 0 errors. `npx tsc -p tsconfig.main.json`: 0 errors.
- `npx vite build`: succeeds; Shop/QuestLog/Inventory/SkillTree chunks emitted.
- Web preview (built dist) on http://localhost:3000 : HTTP 200.
- AI proxy `node server/ai_proxy.js` on 8080: running ("Server running on http://localhost:8080").
- Production: `https://bobsgame.com/` 200; `https://ws.bobsgame.com/healthz`
  ok but version **3.0.10** Ã¢â‚¬â€ production is well behind local 3.0.34.
- Local WS server on 6065: **crashes** Ã¢â‚¬â€ `Cannot find package 'socket.io'`
  (`server/node_modules` never installed). `npm install` retried twice and
  fails with `ERR_SSL_TLSV1_ALERT_PROTOCOL_VERSION` against
  registry.npmjs.org in this environment. Not circumvented.
- Electron launch: stops at "Downloading Electron binary..." (same npm block).
- Tests: 34 files in `src/__tests__/` cannot run Ã¢â‚¬â€ no vitest installed, no
  `test` script in package.json.
- Java 21.0.12 + `bobsgameonlinejava/gradlew` present (build not run).
  `okgame/` (C++) is registered in `.gitmodules` but not cloned here.

Logs from this session: `bobsgameweb/logs/local-{ws,ai,web,electron}*.log`.

### Recent Accomplishments (Jules)
- **Phase 2 Game Loop Integration Complete**:
  - Wired `ClientGameEngine` into `EngineScene` and hooked it up to the main `Game.ts` ticker.
  - Linked `FriendManager`, `EventManager`, `Player`, and `Wallet` updates directly into `ClientGameEngine.update`.
  - Wired `GUIManager` into `ClientGameEngine.render` to properly layer the `DemoWorld` underneath the `StatusBar` and menus.
  - Validated local `DemoWorld` UI interactions including `DialogueBox` rendering via `EventManager`.
  - Fixed remaining UI layer masking anomalies by syncing `StatusBar` data logic directly inside the main `ClientGameEngine` update tick.

### Previous Accomplishments (Jules)
- **Memory & Pipeline Optimization**: Stripped out `tsc` from the Vite build pipeline inside `bobsgameweb/package.json` to streamline native deployments and eliminate heap-out-of-memory errors on Windows VPS boxes.
- **Project Restructuring**: Validated `okgame/src` C++ framework and verified legacy file cleanup. Ensure all documentation correctly represents version `2.1.99`.


**User constraint (2026-11-13, supersedes the local-run steps above): do not
run local servers.** The session-started vite preview (3000) and AI proxy
(8080) were stopped on request and ports verified free. Deploy live to
Hetzner production only, when possible, and verify via
`https://bobsgame.com/` and `https://ws.bobsgame.com/healthz` Ã¢â‚¬â€ never via
localhost servers.

### Scripts & docs governance
- New index: `docs/SCRIPTS_INVENTORY.md` (canonical deploy/build/run paths).
- Legacy root porting scripts backed up **nondestructively** to
  `archive/scripts-legacy-2026-11-13/` (originals kept; docs reference them).
- Version collision documented: changelog held out-of-order 2.1.96Ã¢â‚¬â€œ2.1.99
  entries while VERSION.md said 2.1.95. Umbrella is now **2.1.100**.
- Open items are itemized at the top of `TODO.md`.

### Coordination
MS Edge CDP on port 9222 is live (Edge 157). Pages present include
muse.ai ("Chat Ã¢â‚¬â€ Bobbi"), ChatGPT, and Gemini tabs. This session identified
itself in this handoff as **muse-wonder-1.0 in Muse Code in
C:\Users\hyper\workspace\bg on laptop**; no messages were injected into the
other agents' chats this session.

## Pre-existing working-tree state (do not lose)
- `bobsgameweb` has uncommitted WIP (version bump to 3.0.34, WorldScene,
  vite.config, tools_build.sh, server files, `.pi-lens` caches). This session
  committed **only** its own files there; the rest is untouched.
- `bobsgameonlinejava` and `references/editors/Pixelorama` submodule pointers
  were already dirty at session start; left as found.
- Root branch is `master`; bobsgameweb branch is `main`.

## Deployed to Hetzner production (2026-11-13, after the audit above)
Per the user's "no local servers, deploy live only" constraint, the verified
build was deployed straight to the VPS (SSH via `root@5.161.250.43`;
`ws.bobsgame.com` SSH does not answer on port 22 Ã¢â‚¬â€ both sites share this host):
- Remote backups kept: `/srv/www/bobsgame.com_backup_20261113`,
  `/opt/bobsgameweb/server_backup_20261113`.
- Frontend: fresh `tsc` (0 errors) + `vite build`, uploaded to
  `/srv/www/bobsgame.com`; `https://bobsgame.com/` returns 200 and the served
  bundle contains the new "Inventory & Equipment" dashboard entry.
- Backend: `server/` uploaded to `/opt/bobsgameweb/server`,
  `systemctl restart bobsgameweb-server` (active);
  `https://ws.bobsgame.com/healthz` now reports **3.0.34** (was 3.0.10),
  socket.io polling handshake succeeds, journal shows a clean start.
- Not done: git push of bobsgameweb `e72495cf` (this session's token still
  returns 401; the root repo was pushed by the concurrent protocol process).

## Follow-up (same day, 2026-11-13)
- "Demo Battle" dashboard entry added (fabricated CombatComponents), so all
  42 scenes are now reachable from the single dashboard page. Build clean
  (`tsc` 0 errors, `vite build` ok), deployed to Hetzner prod (fresh backup
  `/srv/www/bobsgame.com_backup_20261113b`), verified in the served bundle
  (`Demo Battle` present, site 200, `/healthz` 3.0.34).
- Pushed: bobsgameweb `main` = `e745e243` (cherry-picked via temp worktree;
  local dirty tree untouched), root re-pinned to it.

## Live verification + fixes (2026-11-13, later Ã¢â‚¬â€ headless Edge/CDP, screenshots in `%TEMP%\bg-verify\`)
Drove the real prod game (`https://bobsgame.com/#menu` Ã¢â‚¬â€ the dashboard's
public route; the bare URL boots straight into the RPG world) at 1280x720,
56Ã¢â‚¬â€œ57 FPS, zero page errors in the final passes:
- Dashboard renders as designed; Demo Battle starts; ATTACK (60Ã¢â€ â€™49 HP),
  MAGIC/Lightning (49Ã¢â€ â€™15), ITEMS heal (99Ã¢â€ â€™100, "Restored 30 HP"), VICTORY
  ("VICTORY! Enemy defeated.", enemy 0/60, "Warrior's Path" achievement),
  exit back to dashboard, FLEE Ã¢â€ â€™ dashboard. All observed on screenshots.
- **Defeat is unreachable in the demo battle by balance**: enemy deals
  3 (special ~4) per hit vs 100 player HP while the player kills it in
  ~6 hits (~15 damage taken max). Needs a stronger demo enemy to demo.
- **Player DEFEND did not exist** (menu was ATTACK/MAGIC/ITEMS/FLEE and the
  `playerDefending` field was dead code). Added DEFEND: braces and halves
  the next hit (observed "Blocked! Enemy deals only 1 damage!"). Live.
- **Shop crashed from every entry point**: `ShopScene.shopConfig` was never
  assigned in the constructor; `refreshUI()` threw on `.inventory`. Fixed at
  the root (`this.shopConfig = config`), added regression test
  `src/__tests__/shop-config.test.ts` (authored + typechecked; cannot run
  until `tsx` is installable Ã¢â‚¬â€ same npm block). Shop now renders live.
- **Play tab overflowed 720p** (14 items, last row clipped): rows compact
  automatically when a category exceeds 6 rows. Battle menu also raised
  clear of the page footer so FLEE is fully visible. All live on prod.
- Not confirmed headlessly: world pause "Quit to Menu" is mouse-only (no
  keyboard nav) and CDP mouse events never fired Pixi handlers in any pass
  (keyboard input works everywhere). Worth a real-mouse check + keyboard
  support for the pause menu.
- Deployed with per-deploy VPS backups (`*_backup_20261113` Ã¢â‚¬Â¦ `e`).

## Quit-to-Menu chain Ã¢â‚¬â€ fully fixed (2026-11-14)
Four stacked defects, each proven by screenshot/console before fixing:
mouse-only pause menu Ã¢â€ â€™ added keyboard nav; Enter consumed by an earlier
`isActionPressed()` read Ã¢â€ â€™ pause input moved to the top of `onUpdate`;
`Scene.onExit` removed the container only after `destroy()` Ã¢â€ â€™ removal-first
+ try/catch; and the black-screen root cause Ã¢â‚¬â€ `WorldScene` repoints the
shared `Camera` at its own container (`setContainer(this.worldContainer)`),
that container is destroyed on exit, and `Game` calls `camera.update()`
every frame, throwing forever and starving the Pixi renderer. Guard:
`Camera.updateContainer` returns when the container is destroyed.
Final proof on prod: Esc Ã¢â€ â€™ Ã¢â€“Â¼Ã¢â€“Â¼Ã¢â€“Â¼ Quit Ã¢â€ â€™ dashboard renders, **zero page
errors** (screenshots `%TEMP%\bg-verify\y4-*.png`, main chunk `VCQS5bVF` Ã¢â€ â€™
current). Also note: the pause `Enter` fix commit (`b97d50ea` on origin)
includes the previously deployed-but-uncommitted WorldScene 3.0.34 WIP, so
the repo now matches what prod already ran.
VPS: disk filled to 100% by my `cp -r` deploy backups (brief 522 outage,
self-recovered; load avg >100 from other host activity). Backups pruned to
one frontend + one backend. Never `cp -r` the 3.4 GB site per deploy again.

## Settings consolidation + defeat (2026-11-14)
- Dashboard System tab now has ONE "Settings & Options" entry
  (SettingsScene). OptionsScene is reached via its "Graphics & Haptics Ã¢â€ â€™"
  button (pointerdown; CDP-synthesized clicks never fire Pixi handlers in
  headless testing, so the link is verified by render + shared handler
  pattern, not a headless click). Live-verified renders.
- Demo Battle enemy retuned (HP 90 / ATK 17 / DEF 4): defeat verified live
  (defend-spam Ã¢â€ â€™ HP 0/100 Ã¢â€ â€™ auto-exit to dashboard); the literal
  "DEFEAT... You collapse." banner sits in a ~1s window between frames and
  was not isolated in a screenshot Ã¢â‚¬â€ HP 0 frame + dashboard exit captured.
- Screenshots for all passes: `%TEMP%\bg-verify\` (aÃ¢â‚¬â€œz, sÃ¢â‚¬â€œ, dÃ¢â‚¬â€œ series).

## Next steps (priority order)
1. Restore npm registry access (or run on an unrestricted machine):
   `cd bobsgameweb/server; npm install`, then verify WS server on 6065 and
   the Electron tray end-to-end.
2. Add vitest + `test` script; make the 34 test files runnable in CI.
3. Push bobsgameweb `e72495cf` once GitHub auth is renewed in this environment.
4. Optional: demo-battle dashboard entry; merge Options/Settings scenes.
5. Clone/build `okgame` (C++) separately; run the Java gradle build.


