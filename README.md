# ai-mode-research-first-verify

An agent skill for **Google AI Mode research in Brave** paired with mandatory **local verification** before giving advice.

> Online search finds **candidates** — local testing proves **truth**.

## What It Does

1. **Routes online research through Google AI Mode in Brave** (`udm=50`, `brave-devtools` / Chrome DevTools MCP on `127.0.0.1:9223`) using a dedicated persistent signed-in profile.
2. **Picks the right AI Mode model automatically:**
   - `Carbon • Most complex work` (`arv=4`) — default for deeper multi-angle reasoning and wider ecosystem coverage (verify exact numeric bounds locally).
   - `Neon • Deeper analysis` (`arv=5`) — fast cross-check / fallback.
3. **Uses lean token extraction** (reads only the reply text via `evaluate_script` instead of the full accessibility snapshot, saving ~50% input tokens).
4. **Collects 2–3 competing candidates** instead of stopping at one snippet.
5. **Requires local verification** against real workspace files, live UI, or media before recommending anything (or explicitly labels untestable items `UNTESTED`).
6. **Reports both winners and failures** with concrete evidence.

## Prerequisites

- **Brave Browser** signed into your Google account in a dedicated profile (for example `~/.brave-agent`).
- **Chrome DevTools MCP** (registered as `brave-devtools`) connected to `--browserUrl=http://127.0.0.1:9223`.

### Starting Brave with Remote Debugging

**macOS:**
```bash
/Applications/Brave\ Browser.app/Contents/MacOS/Brave\ Browser \
  --user-data-dir="$HOME/.brave-agent" \
  --remote-debugging-port=9223 \
  --no-first-run
```

**Linux:**
```bash
brave-browser \
  --user-data-dir="$HOME/.brave-agent" \
  --remote-debugging-port=9223 \
  --no-first-run
```

**Windows (PowerShell):**
```powershell
& "C:\Program Files\BraveSoftware\Brave-Browser\Application\brave.exe" `
  --user-data-dir="$HOME\.brave-agent" `
  --remote-debugging-port=9223 `
  --no-first-run
```

Sign into Google once in that profile. Verify the debugging endpoint is up:

```bash
curl http://127.0.0.1:9223/json/version
```

> **Note:** Avoid `--isolated` (blank temp profile logs you out of Google) and avoid Google AI Mode `"Temporary thread"` (hides/locks `Neon` and `Carbon`).

## Install the Skill

Copy `SKILL.md` into your global skills directory:

```bash
mkdir -p ~/.gemini/config/skills/research-first-verify
curl -fsSL https://raw.githubusercontent.com/editzenvfxstudio-cpu/ai-mode-research-first-verify/main/SKILL.md \
  -o ~/.gemini/config/skills/research-first-verify/SKILL.md
```

Or clone the repo into your skills folder:

```bash
git clone https://github.com/editzenvfxstudio-cpu/ai-mode-research-first-verify.git \
  ~/.gemini/config/skills/research-first-verify
```

## Optional: Set as Global Rule

To make your agent always use this skill for any online lookup, add this line to `~/.gemini/GEMINI.md`:

```markdown
- **Web Research:** For any online lookup, activate `research-first-verify` (`~/.gemini/config/skills/research-first-verify/SKILL.md` — Google AI Mode in Brave on `127.0.0.1:9223`, **`Carbon` `arv=4` default**; verify exact numeric bounds locally, `Neon` `arv=5` fast fallback).
```

## Notes

- If your Google account uses a different index than `authuser=0`, update `authuser=0` in `SKILL.md`.
- If you run Brave via a macOS `launchd` service, replace `<your-brave-agent-label>` in `SKILL.md` with your actual LaunchAgent label.
