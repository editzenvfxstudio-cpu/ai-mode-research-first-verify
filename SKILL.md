---
name: research-first-verify
description: >-
  Use whenever researching solutions online (including "go online", "find out",
  or "check the web"), solving unfamiliar bugs, tuning APIs/plugins/audio/video
  tools, or evaluating options, workflows, or recommendations. Searches ONLY via
  Google AI Mode in Brave (`brave-devtools` MCP on `127.0.0.1:9223`), discovers
  2-3 proven candidates from official docs and real community sources, verifies
  them locally on real workspace data/UI/media before advising, and explicitly
  reports both the winning tested fix and every candidate or web claim that failed.
---

# Research First, Then Verify Locally

Online search finds **candidates** — local testing proves **truth**. Never trust a single web snippet or guess from memory.

## 4-Step Workflow

1. **Google AI Mode Research (ONLY — Even for "go online" / "find out"):**
   - Run **ALL** online research — including quick **"go online"**, **"find out"**, **"search online"**, and **"check the web"** requests — through **Google AI Mode in Brave** via `brave-devtools` MCP (`--browserUrl=http://127.0.0.1:9223`, using a dedicated persistent Brave profile signed into Google):
     - **Auto-recovery if `127.0.0.1:9223` refuses connection:** restart your Brave remote-debugging launcher (for example, on macOS if configured as a LaunchAgent: `launchctl kickstart -k "gui/$(id -u)/<your-brave-agent-label>"`), wait ~3s until `http://127.0.0.1:9223/json/version` responds, then retry.
     - Open a **normal signed-in background tab**: `new_page(url="https://www.google.com/search?udm=50&authuser=0&arv=4&q=<encoded>", background=true)`.
     - **Do NOT use `"Temporary thread"`** (`veil.goog` iframe hides/locks `Carbon` and `Neon` — only disabled `Hydrogen` appears) and **do NOT use `--isolated`** (blank temp profile logs you out of Google).
     - **Model selection:**
       - **`Carbon • Most complex work` (`arv=4`) — Default:** deeper multi-angle reasoning and wider ecosystem/site coverage. *Caveat:* can occasionally mix bounds across related apps or versions — **always verify exact numeric bounds/specs locally**.
       - **`Neon • Deeper analysis` (`arv=5`) — Fast cross-check / fallback:** faster and refuses to fabricate missing specs when official docs omit exact bounds.
     - Structure prompts to cover **2–3 angles** (official docs/version changes, real community fixes/gotchas, and failure modes for your exact edge case).
     - **Do NOT use generic `search_web` in place of AI Mode.** Only use `search_web` to (a) cross-check a specific number/citation AI Mode returned, or (b) fall back if your Brave debug instance on `127.0.0.1:9223` is unreachable/signed out (and say so explicitly).
     - **Lean token extraction (save ~50%+ input tokens):** Do **NOT** read the full raw `wait_for` / `take_snapshot` accessibility dump (sidebar history, `uid=` tree, header/footer — measured **49.1% wasted tokens** on a real AI Mode run). After `wait_for` confirms `"AI Mode response is ready"`, extract **only** the reply text via `evaluate_script` on `pageId` (or strip everything outside `"AI Mode reply for" .. "Try without personalization"` when reading a saved snapshot file).
     - Close temporary research tabs cleanly with `close_page` when done.

2. **Collect 2–3 Competing Candidates (Not One Dogmatic Guess):**
   - Extract the top 2–3 distinct approaches with concrete claims (exact settings, limits, ranges, or flags).
   - Drop obviously outdated, deprecated, or mismatched-version snippets immediately.

3. **Verify Locally on Real Data / UI / Media (Mandatory Before Advising):**
   - Check every numerical claim, UI range, API flag, and workflow step against the **actual workspace files, live app/UI screenshots, or installed runtime** (e.g., measure on real clips/stems and listen/view rendered outputs directly for media).
   - Treat **live measured data and user screenshots** as higher truth than web snippets or model memory.
   - If a candidate genuinely cannot be tested right now (missing tool, closed app, no sample), mark it explicitly as **`UNTESTED`**.

4. **Report Both What Won AND What Failed:**
   - Present the **winning verified solution** with exact measured evidence (and exact test output/file checked).
   - Explicitly list **every candidate, web snippet, or own draft hypothesis that FAILED** (with exact failure numbers and *why* it broke — e.g., stale web parameter range, false positives on real data, or edge-case crash).
   - Keep a concise **Verification Footer**: what was verified (`files/tests` + `web checked`) vs anything still `UNTESTED`.

## Validation Checklist Before Sending Advice
- [ ] Used **Google AI Mode in Brave** (persistent profile on `:9223`, `background: true`, non-temporary tab, closed afterward) instead of generic `search_web`?
- [ ] Checked at least 2 angles online (official + failure-mode / community)?
- [ ] Verified every recommended number/setting/idea on live local data, UI, or media (or labeled `UNTESTED`)?
- [ ] Showed failed candidates / wrong web claims alongside the passing winner?
- [ ] Zero duplicated fluff or hardcoded unverified guesses?
