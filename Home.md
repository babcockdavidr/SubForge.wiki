# <img src="https://github.com/babcockdavidr/SubForge/blob/master/subforge.png" alt="SubForge Logo" width="40"/> SubForge
**Clean, scan, and create subtitle files — all in one place, all on your machine.**

SubForge is the ultimate cross-platform, GUI-enabled, multi-format subtitle cleaning and creation tool. Supports `.srt` · `.ass` · `.ssa` · `.vtt` · `.ttml` · `.sami` · `.sub` · and embedded subtitles inside `.mkv` · `.mp4` · and more — including PGS and VOBSUB image-based tracks via OCR, and audio transcription via Whisper AI.

SubForge's ad-detection engine is built on a regex-based scoring system, incorporating elements from the original detection logic in [KBlixt/subcleaner](https://github.com/KBlixt/subcleaner), and extended far beyond it: a full [[GUI|GUI Overview]], multi-format support, [[batch processing|Batch Tab]], [[embedded subtitle scanning|Embedded Subs Tab]], [[image track OCR|Image Subs Tab]], [[MKVToolNix|Installing MKVToolNix]] and [[ffmpeg|Installing FFmpeg]] integration, [[AI audio transcription|Transcribe Tab]], and an in-app [[regex profile editor|Regex Editor Tab]].

---

## Why SubForge

Subtitle files downloaded from the internet are frequently polluted with ads, distributor watermarks, credit lines, website URLs, and promotional text embedded directly into the subtitle stream. These can range from harmless to extremely inappropriate. SubForge detects and removes all of it automatically, across entire libraries, in seconds.

But SubForge is more than a cleaner. It can scan image-based subtitle tracks that no text-based tool can touch, OCR them into editable text, and feed the result through the same detection engine. It can transcribe audio directly from a video file into a subtitle track using Whisper AI — entirely offline, with no API keys or cloud services involved. Whatever the subtitle problem is, SubForge solves it.

### What makes SubForge different

**Compared to manual editing:** Finding and removing junk blocks by hand in a text editor across hundreds or thousands of files is tedious and error-prone. SubForge automates detection across entire libraries in one pass.

**Compared to the original subcleaner:** SubForge shares subcleaner's foundational detection approach — regex profiles scored against subtitle blocks — but has been extended into a completely different application. SubForge adds a [[full graphical interface|GUI Overview]], support for every major subtitle format (subcleaner only handles `.srt`), [[batch processing|Batch Tab]] with a live sensitivity slider, [[embedded subtitle scanning|Embedded Subs Tab]] via [[ffprobe|Installing FFmpeg]], [[MKVToolNix|Installing MKVToolNix]] and [[ffmpeg|Installing FFmpeg]] remuxing, [[PGS and VOBSUB OCR via Tesseract|Image Subs Tab]], [[Whisper AI audio transcription|Transcribe Tab]], [[format conversion|Convert Format Tab]] across SRT/ASS/SSA/VTT/TTML/SAMI/MicroDVD, an in-app [[regex editor|Regex Editor Tab]], and 14 language packs. The detection engine itself has been significantly expanded with additional scoring logic, contextual punishers, structural detectors, and cleaning options that go well beyond what subcleaner provides.

**Compared to online subtitle cleaners:** Online tools require uploading your files to a third-party server. SubForge runs entirely on your machine. No files ever leave your computer. No accounts. No internet connection required during use. No ads. To this author's knowledge, no online subtitle tool supports recursive folder scanning, embedded subtitle cleaning, image-track OCR, or AI audio transcription — all of which SubForge handles natively.

### Key properties

- **Fully local** — zero network calls, zero telemetry, zero data collection. SubForge never contacts any server for any reason. The only optional exception is the opt-in Check for Updates button.
- **Cross-platform** — written entirely in Python and PyQt6, SubForge runs on Windows, macOS, and Linux without modification. The same code, the same interface, everywhere.
- **Open source** — every line of code is visible and auditable. The detection patterns are plain text `.conf` files you can read, edit, and extend yourself.
- **No subscription, no license, no expiry** — SubForge is free software. There is no paid tier, no feature gating, and no nag screens.
- **Non-destructive by default** — SubForge asks for confirmation before writing any file. Dry-run mode lets you preview exactly what would be removed without touching anything.
- **Scriptable** — the full [[CLI|CLI Reference]] is available for automation, cron jobs, and integration with other tools, with no GUI dependency.

---

## Requirements

**If using the installer or standalone executable:** no additional requirements to use the subtitle cleaning or conversion features — just download and run. However, to edit embedded subtitles or use OCR or transcription features, additional tools are required. SubForge will prompt you to install these additional dependencies on first run and will detect the dependencies at their default installation locations. If you install the dependencies in a non-default location, you can link to them in Settings > Paths.

**If running from source:**
- Python 3.10 or newer
- [[FFmpeg|Installing FFmpeg]] (optional — only needed for Embedded Subs and MP4 remux)
- [[MKVToolNix|Installing MKVToolNix]] (optional — only needed for Clean & Remux on MKV files)
- Tesseract OCR (optional — only needed for the Image Subs tab)
- faster-whisper (optional — only needed for the Transcribe tab)

```bash
pip install -r requirements.txt
```

`requirements.txt` installs: `PyQt6`, `pysubs2`, `pytesseract`, and `Pillow`. Note that `pytesseract` and `Pillow` are only required for the Image Subs tab, and `faster-whisper` is only required for the Transcribe tab — the rest of SubForge works without them.

To install faster-whisper separately:

```bash
pip install faster-whisper
```

---

## Launching

**Installer / standalone executable:** double-click the Windows installer to install SubForge — the GUI opens directly by double-clicking `SubForge.exe`.

**From source:** navigate to the repo folder and run:

```bash
# Open the GUI (default — or just double-click the executable)
python subforge.py

# Open the GUI with a file pre-loaded
python subforge.py movie.en.srt

# See all CLI options
python subforge.py --help

# CLI only — no GUI needed
python subforge.py movie.en.srt
```