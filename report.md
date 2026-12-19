# Builder Loop Report — bg portfolio

**Last Updated**: 2026-12-19 (builder-loop tick)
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

## Portfolio snapshot (this tick)

| Tier | Project | State |
|------|---------|-------|
| T1 | `bobsgameweb` (canonical product) | Live **v3.1.60** (Hetzner). Local notes referenced **v3.1.62** UIParity gates (66/66 tests) **undeployed**. `bobsgameweb/VERSION.md` on disk now reads **v3.1.68** — version drift vs HANDOFF; needs a submodule catch-up pass before any deploy claim. |
| T2 | `bobsgameonlinejava` | Prior cycle: gradle build+tests pass at `61629d3`. Not re-verified this tick. |
| T2 | umbrella docs / submodule pins | Synced this tick (root `master`). |
| T3 | `okgame` (C++/SDL3) | Long-horizon port; game target still does not compile at tip (upstream half-finished shared_ptr refactor). Never starve — leave baseline only. |
| Gate | `steamworks_sdk_164` / staging | Reference-staging only — no build cycles. |

---

## Loop / ops

- Cron job `f531420b` (durable, `*/30 * * * *`) ticks this report + `prompt-cycle.txt`.
- Stale `index.lock` at `C:\Users\hyper\workspace\.git\modules\bg\index.lock` (0 bytes, dated 2026-12-12, no `git` process) was cleared before merge.
- MCP `playwright-mcp` and `mcp-supermemory-ai` were unavailable/timing out this session — Edge CDP `:9222` dual-QA sweep **not run this tick** (no deploy in flight).
- Standing holds that outrank the builder prompt: **no product deploy** of bobsgameweb until Robert lifts the hold; billing/credentials/irreversible actions go to Robert.

---

## Next actions

1. Reconcile builder prompt **v3** hash `33c2adec…` (need the exact v3 bytes from Robert / owning side chat).
2. Submodule catch-up on `bobsgameweb` (`v3.1.68` on disk vs `v3.1.62` in HANDOFF) — inspect, do not deploy.
3. When deploy hold lifts: dual-agent E2E (Edge CDP + Muse.ai) then versioned deploy.
4. Vault: rotate `OPENROUTER_API_KEY` out of `.env` (location only; values never in chat/repo).
