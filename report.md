# Builder Loop Report — bg portfolio

**Last Updated**: 2026-12-21T10:43Z (builder-loop tick)
**Session**: MiMo fleet autopilot, `C:\Users\hyper\workspace\bg`
**Canonical cycle file**: `prompt-cycle.txt` (read each tick)

---

## Prompt adoption transition (Dec 18–19, 2026)

| Step | Status | Notes |
|------|--------|-------|
| 1. Caught up | **done** | Read `HANDOFF.md`, `MEMORY.md`, `TODO.md`, `VERSION.md`, `BUILDER-PROMPT.md`, `prompts.txt`, git log/status. |
| 2. Sync merge | **done, no conflicts** | Committed local `HANDOFF.md` notes (`e3c9ebd8`); merged `origin/master` builder-prompt commits (`f215ba02`, ort strategy, clean). HEAD == `origin/master`. |
| 3. Builder loop | **armed** | Cron `f531420b` `*/30 * * * *` (durable). Requested `29m` rounded to `30m` — `*/29` skews at the hour wrap. `prompt-cycle.txt` written. |

### Prompt hash record (claims discipline)

| Artifact | Bytes | SHA-256 | Label |
|----------|------:|---------|-------|
| `prompt-cycle.txt` (LF, written this tick) | 13,170 | `eadb1ac0258f0b376a914ef4eb6907750c9671f63719e8f0fcd9b472d3c14e04` | **verified** — matches `BUILDER-PROMPT.md` provenance (v2 canonical) |
| `prompts.txt` (CRLF, as cloned) | 13,270 | `72d66f0d21af20a4a108451a16368913dd87c227ca89f9325707c51a015aede6` | **verified** |
| Owner-declared v3 (`33c2adec2c05d3bdb87b05061deee4af519aa06ceed6b3f7d92422ca3f9f2340`) | — | `33c2adec…` | **unknown / not reproducible** — no local byte sequence (CRLF, LF, with/without BOM, trailing-newline variants) matches. Recorded as a **prompt-identity discrepancy**, not force-resolved. |

**Conflict (recorded, not force-resolved):** Owner directive names `prompt-cycle.txt` as canonical builder prompt **v3** with SHA-256 `33c2adec…`, but the repo text (`prompts.txt` / `BUILDER-PROMPT.md` BASE PROMPT SLOT) hashes to **v2** `eadb1ac0…` (13,170 LF bytes) and already contains the Dec 18 22:41 "One UI by Default" ruling. Either (a) v3 differs by bytes not present in this repo, or (b) the declared v3 hash is of another serialization. `prompt-cycle.txt` currently carries the **verified v2 canonical** so the loop has a working prompt. Replace when v3 bytes/hash can be reconciled.

---

## Secrets hygiene

- `C:\Users\hyper\workspace\bg\.env` (587 bytes) contains `OPENROUTER_API_KEY` plus `OPENROUTER_BASE_URL`, `GEMINI_MODEL`, `PERPLEXITY_MODEL`, `VIBE_CODER_OUTPUT_DIR`, `CODE_MAP_ALLOWED_DIR`, `VIBE_TASK_MANAGER_*`. **Key names only recorded — no values copied.** Move the API key to Bitwarden and rotate if it has ever been pasted/shared. Do not commit this file.

---

## Portfolio snapshot (updated 2026-12-19 15:57Z tick)

| Tier | Project | State |
|------|---------|-------|
| T1 | `bobsgameweb` (canonical product) | **Live backend `https://ws.bobsgame.com/healthz` = 3.1.67** (**verified** 2026-12-19T17:30Z, `ok:true`, service `bobsgameweb-socket-server`, port 6065). **Live frontend `APP_VERSION` = 3.1.67** (**verified** 2026-12-20T05:32Z from served `/assets/Config-*.js`, `a=\`3.1.67\``; `/play/` HTTP 200). Prior "Live remains v3.1.60" claim is **stale/wrong** — corrected. Local `main` is **ahead 2** of `origin/main`: `9b6d0820` **v3.1.68** `settings.layout` UIVariants + `settings-layout.test.ts`, and `2d380254` **v3.1.68** audio-path fix (absolute `/audio/` — see delta below). **verified:** full suite **2208 passed / 0 failed, 49/49 suites**; `tsc --noEmit` clean. **NOT pushed** — standing hold "never push / never deploy" outranks the ladder. Local `VERSION.md` + `server/VERSION.md` both read **v3.1.68**. |
| T2 | `bobsgameonlinejava` | Prior cycle: gradle build+tests pass at `61629d3`. Not re-verified this tick. |
| T2 | umbrella docs / loop | `report.md` / `prompt-cycle.txt` / HANDOFF transition committed and pushed on root `master`. |
| T3 | `okgame` (C++/SDL3) | Long-horizon port; game target still does not compile at tip. Baseline only. |
| Gate | `steamworks_sdk_164` / staging | Reference-staging only — no build cycles. |

### bobsgameweb dirty-tree findings (this tick)

- `submodules/bobui`: mass **deletions** of large 3rd-party/test/unicode data files plus modified nested `submodules/juce` and `submodules/ultimatepp`. Looks like intentional slimming, **not** dropped feature work — **not force-resolved, not restored, not committed**. Named here so nothing is stranded silently. Needs a human (or a later dedicated pass) to decide keep-vs-restore before any bobui pin bump.
- `scripts/_tmp_uiparity_doc.cjs` (973 bytes, 2026-12-11): leftover one-shot `UI_PARITY.md` editor. Harmless; leave in place (nondestructive hygiene — no delete this tick).
- One UI note: `SettingsScene.ts` documents `settings.layout` as rendering **the SAME sections three ways** (compact/tabs/sidebar). That is organizing, not hiding — consistent with the Dec 18 22:41 One UI by Default ruling. **No feature was found gated behind Simple/Advanced.**

---

## Verified delta — audio asset paths (2026-12-21 tick)

- **Defect (verified):** live console at `https://bobsgame.com/play/` showed **24 errors, all audio 404s**. Root cause: `WorldScene.ts` and `PuzzleScene.ts` loaded sounds with **relative** `audio/...` paths, which resolve to `/play/audio/...` and 404 under the `/play/` base.
- **Fix (committed `2d380254`, unpushed under hold):** both files now use absolute `/audio/...` paths. Diffs read back from git; every `audio/` reference in `src/` is now absolute (only remaining relative match is the explanatory comment).
- **Live asset check (verified):** `https://bobsgame.com/audio/{sfx/{move,rotate,drop,lock,clear,tetris,hold,levelup,gameover,footstep,piece_move,line_clear,game_over,level_up}.wav, music/interior.wav}` all return **HTTP 200** — the 404s were the path prefix, not missing files.
- **Local tree note:** `data/audio/` is the canonical asset root (39 files; `publicDir: 'data'` in `vite.config.ts`). `public/audio/` is a partial leftover copy (22 files) missing the PuzzleScene set — not used for serve/build. No copy needed; noted so nobody "fixes" the wrong tree.
- **Checks (verified):** `npx tsc --noEmit` clean; `node scripts/run-tests.mjs` → **2208 passed / 0 failed, 49/49 suites** (first run hit a transient SQLite "database is locked"; retry green).
- **Not done (held):** push of `2d380254`, any deploy, and a post-fix live re-crawl of `/play/` console (Playwright MCP flaky; no deploy in flight so dual-agent E2E is out of scope this tick).

---

## Loop / ops

- Cron job `f531420b` (durable, `*/30 * * * *`) ticks this report + `prompt-cycle.txt`.
- Stale `index.lock` at `C:\Users\hyper\workspace\.git\modules\bg\index.lock` (0 bytes, dated 2026-12-12, no `git` process) was cleared before merge.
- MCP `playwright-mcp` and `mcp-supermemory-ai` were unavailable/timing out this session — Edge CDP `:9222` dual-QA sweep **not run this tick** (no deploy in flight).
- Standing holds that outrank the builder prompt: **no product deploy** of bobsgameweb until Robert lifts the hold; billing/credentials/irreversible actions go to Robert.

---

## Next actions

1. **Robert:** reconcile builder prompt **v3** hash `33c2adec…` (need the exact v3 bytes), and rule on **push/deploy hold** for `bobsgameweb` (`9b6d0820` v3.1.68 UIVariants + `2d380254` v3.1.68 audio-path fix) — checks pass locally, ladder would push, standing hold says don't.
2. **Robert:** bobui working tree (mass data deletions + juce/ultimatepp mods) — keep slimmed or restore?
3. When hold lifts: push v3.1.68+ (`9b6d0820`, `2d380254`), dual-agent E2E (Edge CDP + Muse.ai) including a `/play/` console re-crawl to confirm the audio 404s are gone, then versioned deploy (live is **3.1.67**, verified).
4. Vault: rotate `OPENROUTER_API_KEY` out of `.env` (location only; values never in chat/repo).
