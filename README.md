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

## License

MIT — see [LICENSE](LICENSE).
