# Builder Loop Report — bg portfolio

**Last Updated**: 2026-12-19T15:57Z (builder-loop tick)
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
| T1 | `bobsgameweb` (canonical product) | **Live backend `https://ws.bobsgame.com/healthz` = 3.1.67** (**verified** 2026-12-19T17:30Z, `ok:true`, service `bobsgameweb-socket-server`, port 6065). **Live frontend `APP_VERSION` = 3.1.67** (**verified** 2026-12-20T05:32Z from served `/assets/Config-*.js`, `a=\`3.1.67\``; `/play/` HTTP 200). Prior "Live remains v3.1.60" claim is **stale/wrong** — corrected. Local `main` is **ahead 1** of `origin/main`: `9b6d0820` **v3.1.68** `settings.layout` UIVariants + `settings-layout.test.ts`. **verified:** tests 13/13, `tsc --noEmit` clean. **NOT pushed** — standing hold "never push / never deploy" outranks the ladder. Local `VERSION.md` + `server/VERSION.md` both read **v3.1.68**. |
| T2 | `bobsgameonlinejava` | Prior cycle: gradle build+tests pass at `61629d3`. Not re-verified this tick. |
| T2 | umbrella docs / loop | `report.md` / `prompt-cycle.txt` / HANDOFF transition committed and pushed on root `master`. |
| T3 | `okgame` (C++/SDL3) | Long-horizon port; game target still does not compile at tip. Baseline only. |
| Gate | `steamworks_sdk_164` / staging | Reference-staging only — no build cycles. |

### bobsgameweb dirty-tree findings (this tick)

- `submodules/bobui`: mass **deletions** of large 3rd-party/test/unicode data files plus modified nested `submodules/juce` and `submodules/ultimatepp`. Looks like intentional slimming, **not** dropped feature work — **not force-resolved, not restored, not committed**. Named here so nothing is stranded silently. Needs a human (or a later dedicated pass) to decide keep-vs-restore before any bobui pin bump.
- `scripts/_tmp_uiparity_doc.cjs` (973 bytes, 2026-12-11): leftover one-shot `UI_PARITY.md` editor. Harmless; leave in place (nondestructive hygiene — no delete this tick).
- One UI note: `SettingsScene.ts` documents `settings.layout` as rendering **the SAME sections three ways** (compact/tabs/sidebar). That is organizing, not hiding — consistent with the Dec 18 22:41 One UI by Default ruling. **No feature was found gated behind Simple/Advanced.**

---

## Loop / ops

- Cron job `f531420b` (durable, `*/30 * * * *`) ticks this report + `prompt-cycle.txt`.
- Stale `index.lock` at `C:\Users\hyper\workspace\.git\modules\bg\index.lock` (0 bytes, dated 2026-12-12, no `git` process) was cleared before merge.
- MCP `playwright-mcp` and `mcp-supermemory-ai` were unavailable/timing out this session — Edge CDP `:9222` dual-QA sweep **not run this tick** (no deploy in flight).
- Standing holds that outrank the builder prompt: **no product deploy** of bobsgameweb until Robert lifts the hold; billing/credentials/irreversible actions go to Robert.

---

## Next actions

1. **Robert:** reconcile builder prompt **v3** hash `33c2adec…` (need the exact v3 bytes), and rule on **push/deploy hold** for `bobsgameweb` `9b6d0820` (v3.1.68) — checks pass locally, ladder would push, standing hold says don't.
2. **Robert:** bobui working tree (mass data deletions + juce/ultimatepp mods) — keep slimmed or restore?
3. When hold lifts: push v3.1.68+, dual-agent E2E (Edge CDP + Muse.ai), then versioned deploy (live is v3.1.60).
4. Vault: rotate `OPENROUTER_API_KEY` out of `.env` (location only; values never in chat/repo).
