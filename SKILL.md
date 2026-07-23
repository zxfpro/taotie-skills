---
name: ascii2
description: "ASCII art generation: text banners (pyfiglet), static art, video/audio-to-ASCII."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [ASCII, art, banners, video, pyfiglet, figlet, creative]
---

# ASCII Art & Video

Generation of ASCII art — text banners, static art, and video/audio-to-ASCII conversion.

## What This Skill Covers

| Type | Tools | Purpose | Reference |
|------|-------|---------|-----------|
| **Static ASCII** | pyfiglet, cowsay, boxes, image-to-ascii | Text banners, decorative text, image conversion | `references/ascii-art.md` |
| **Video ASCII** | ffmpeg, Python imaging | Convert video/audio to colored ASCII MP4/GIF, audio visualizers | `references/ascii-video.md` |

## Quick Commands

### Text Banners (pyfiglet)
```bash
pip install pyfiglet
python -c "import pyfiglet; print(pyfiglet.figlet_format('Hello'))"
# List available fonts
python -c "import pyfiglet; print('\n'.join(pyfiglet.FigletFont.getFonts()[:20]))"
```

### Cowsay
```bash
# Install if needed: brew install cowsay (macOS) or apt install cowsay (Linux)
cowsay "Hello World"
# List characters
cowsay -l
```

### ASCII Video
```bash
# Convert video to ASCII (see references/ascii-video.md for full pipeline)
# Uses ffmpeg + Python to produce MP4/GIF output
```

## Pitfalls

- **pyfiglet** may require `pip install --break-system-packages pyfiglet` on newer systems
- ASCII video needs `ffmpeg` — install via `brew install ffmpeg` (macOS) or `apt install ffmpeg` (Linux)
- Large videos produce large ASCII output — time-slice with `--start` and `--duration`
