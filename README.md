# voice-cleanup

An open-source agent skill that cleans up a spoken-voice recording:
it trims long silent pauses and normalizes loudness to **-16 LUFS**.

Use it when you have a voiceover or narration recording with awkward
gaps between sentences, or a recording that is too quiet or too loud.

## What it does

- Shortens any quiet pause of 0.3 s or more down to about 0.22 s,
  keeping a natural breath of silence next to the speech
- Cuts leading/trailing silence down to 0.15 s
- Adds a 15 ms fade at every cut, so there are no clicks
- Normalizes loudness to -16 LUFS with the peak kept under -1 dBFS
  (offer -14 LUFS instead for YouTube or Instagram)
- Works in float WAV internally and encodes to MP3 (VBR, `-q:a 2`)
  only once at the end, so quality is not lost to re-encoding

## How to use

This repo is an [agent skill](SKILL.md): clone it into your agent's
skills folder, or point your agent at `SKILL.md` and give it a voice
recording. The agent follows the steps in `SKILL.md` — inspect the
level histogram, pick a silence threshold in the gap between speech
and room noise, trim, then normalize and verify with measurements.

The pause-trimming script is also available on its own:

```bash
python3 scripts/trim.py in.mp3 trimmed.wav -50 0.3 0.22
#                        input  output     |   |    |
#                          silence threshold (dB) |    |
#                              min pause to shorten (s) |
#                                   kept pause length (s)
```

## Requirements

- `ffmpeg` (with `libmp3lame`)
- Python 3 with `numpy` (for `scripts/trim.py`)

## Install

One command, for Claude Code, Antigravity, Gemini CLI and other
agents that read the open Agent Skills format:

```bash
npx skills add rklghhfg-bot/voice-cleanup-skill
```

### Claude

Claude Code (personal, all projects):

```bash
git clone https://github.com/rklghhfg-bot/voice-cleanup-skill.git ~/.claude/skills/voice-cleanup-skill
```

Or inside one project: clone into `.claude/skills/voice-cleanup-skill` instead.
Then type `/skills` in Claude Code to check it loaded.

Claude app (claude.ai / desktop): download this repo as a ZIP
(**Code → Download ZIP** on GitHub), then in Claude go to
**Customize → Skills → + → Create skill → Upload a skill** and
upload the ZIP (code execution must be on in
**Settings → Capabilities**).

### Google Antigravity

Workspace (this project only):

```bash
git clone https://github.com/rklghhfg-bot/voice-cleanup-skill.git .agents/skills/voice-cleanup-skill
```

Global (all projects):

```bash
git clone https://github.com/rklghhfg-bot/voice-cleanup-skill.git ~/.gemini/config/skills/voice-cleanup-skill
```

Then invoke it with `/voice-cleanup-skill` or just describe the task and
Antigravity picks it up.

### Gemini

Gemini CLI:

```bash
gemini skills install https://github.com/rklghhfg-bot/voice-cleanup-skill.git
```

Then run `/skills reload` and `/skills list` inside Gemini CLI to
confirm it loaded. Add `--scope workspace` to install for the
current project only.

Gemini app / AI Studio chat: download this repo as a ZIP
(**Code → Download ZIP** on GitHub), upload the ZIP in the chat and
say "skill attached", then describe your task.

## License

MIT — see [LICENSE](LICENSE).
