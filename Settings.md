Click **⚙ Settings** in the toolbar to open the Settings dialog. It has six tabs: **General**, **Cleaning Options**, **Paths**, **Watch Folders**, **Scheduler**, and **About**. Settings are saved automatically to `settings.json` in SubForge's data directory.

# General

![Settings, General](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_General_Screenshot.png)

- **Default sensitivity** — sets the starting sensitivity level (1–5) applied to all tabs when SubForge launches. Drag the slider toward Aggressive to catch more blocks, or toward Conservative to reduce false positives. This is the same slider available in Single File, Batch, and Embedded Subs — changing it here sets what value those sliders start at on next launch. A scan elapsed timer in the status bar shows how long each Batch or Embedded Subs scan takes.
- **Language** — changes the interface language. SubForge supports 14 languages: English, Spanish, Dutch, Hebrew, Indonesian, Portuguese, Swedish, French, Arabic, Chinese, Hindi, Russian, Turkish, and Polish. A restart is required to apply the change; SubForge will offer to restart automatically.
- **Theme** — choose between Dark (default), Light, High Contrast, and AMOLED Black. Takes effect on restart.
- **Font size** — choose Small, Medium, or Large. Scales all UI text globally, including HTML report panels and drop zones. Takes effect on restart.

# Cleaning Options

Cleaning options apply globally across Single File, Batch, and Embedded Subs at the time a file is saved or remuxed. They do not affect detection — only what gets written to disk.

![Settings, Cleaning Options](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_Cleaning_Screenshot.png)

**Content removal:**
- **Remove music cues** — strips lines that consist entirely of music notation (e.g. `♪ instrumental ♪`)
- **Remove SDH annotations** — removes sound effect descriptions and non-speech cues (e.g. `[LAUGHS]`, `[door slams]`). Carries an accessibility warning — disabled by default
- **Remove speaker labels** — strips leading speaker identifiers (e.g. `JOHN:`, `NARRATOR:`)

**Formatting:**
- **Strip formatting tags** — removes HTML-style tags such as `<i>`, `<b>`, and `<font color=...>`. When enabled, two sub-options let you preserve `<i>` (italic) and `<b>` (bold) tags individually
- **Remove content between brackets** — five independent options for removing everything inside `{curly}`, `[square]`, `(parentheses)`, `*asterisks*`, or `#hashes#`

**Other:**
- **Normalize case** — converts all-caps lines to title case
- **Merge duplicate cues** — collapses back-to-back blocks with identical text into a single block

# Paths

Configure where SubForge looks for external tools. Each entry has a Browse button and a live status indicator showing whether the tool was found. Leave any field blank to rely on system PATH.

![Settings, Paths](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_Paths_Screenshot.png)

- **FFmpeg** — required for Embedded Subs, MP4 remux, and the Transcribe tab
- **ffprobe** — required for Embedded Subs and Image Subs track detection
- **mkvmerge** — required for MKV remux across all tabs
- **Tesseract** — required for the Image Subs tab
- **Whisper model directory** — where downloaded Whisper models are cached. Leave blank to use the default location inside SubForge's data folder

# Watch Folders

Add folders for SubForge to monitor continuously while running.

![Settings, Watch Folders](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_Watch_Screenshot.png)

Any new subtitle file that appears in a watched folder (including subfolders) is automatically cleaned in the background using the current global cleaning options and default sensitivity. Uses OS-level file system notifications — no polling, no CPU overhead while idle. A green badge in the status bar shows how many folders are active. Watch folder errors appear in both the status bar and the error log.

When you add a folder that already contains subtitle files, a confirmation dialog lists the file count and the current sensitivity level and asks you to confirm before running an immediate recursive clean pass on the existing files.

Watched folders and their configuration persist in `settings.json` and are restored automatically on the next launch. See the **Watch Folders** section below for full workflow details.

# Scheduler

Configure folders to be scanned automatically on a flexible recurring schedule.

![Settings, Scheduler](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_Scheduler_Screenshot.png)

When adding a schedule, choose from three interval modes:

- **Minutes** — scan every X minutes (e.g. every 30 minutes)
- **Hours** — scan every X hours (e.g. every 2 hours)
- **Days** — scan every X days at a specific HH:MM wall-clock time (e.g. every 1 day at 02:00)

Enter any positive number — there are no fixed presets. Each scheduled job runs in the background using the current global cleaning options and default sensitivity. On startup, any overdue jobs run immediately. Scheduled scans are deferred while a manual Batch or Embedded Subs scan is in progress. The status bar shows a message when each scheduled scan starts and when it completes.

Schedule configuration, including the last-run timestamp for each job, persists in `settings.json`. See the **Scheduled Scanning** section below for full workflow details.

# About

Shows the current version, author, and links to the GitHub repository and issue tracker.

![Settings, About](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_About_Screenshot.png)

Four buttons:

- **What's New** — opens the release notes dialog showing the full changelog
- **View Error Log** — opens a scrollable log of any errors SubForge has encountered, with the log file path shown at the top. Each entry includes the originating tab, a UTC timestamp, and the full traceback. A **Clear Log** button resets the file
- **Open Data Folder** — opens the directory containing `settings.json`, logs, and the Whisper model cache directly in your file manager
- **Report an Issue** — opens the GitHub issue tracker in your browser