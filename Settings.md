Click **⚙ Settings** in the toolbar to open the Settings dialog. It has six tabs: [**General**](#general), [**Cleaning Options**](#cleaning-options), [**Paths**](#paths), [**Watch Folders**](#watch-folders), [**Scheduler**](#scheduler), and [**About**](#about). Settings are saved automatically to `settings.json` in SubForge's data directory.

## General

![Settings, General](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_General_Screenshot.png)

### Default sensitivity

Sets the starting sensitivity level (1–5) applied to all tabs when SubForge launches. Drag the slider toward Aggressive to catch more blocks, or toward Conservative to reduce false positives. This is the same slider available in Single File, Batch, and Embedded Subs — changing it here sets what value those sliders start at on next launch. A scan elapsed timer in the status bar shows how long each Batch or Embedded Subs scan takes.

### Language

Changes the interface language. SubForge supports 14 languages: English, Spanish, Dutch, Hebrew, Indonesian, Portuguese, Swedish, French, Arabic, Chinese, Hindi, Russian, Turkish, and Polish. A restart is required to apply the change; SubForge will offer to restart automatically.

### Theme

Choose between Dark (default), Light, High Contrast, and AMOLED Black. Takes effect on restart.

### Font size

Choose Small, Medium, or Large. Scales all UI text globally, including HTML report panels and drop zones. Takes effect on restart.

## Cleaning Options

Cleaning options apply globally across Single File, Batch, and Embedded Subs at the time a file is saved or remuxed. They do not affect detection — only what gets written to disk.

![Settings, Cleaning Options](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_Cleaning_Screenshot.png)

### Content removal

- **Remove music cues** — strips lines that consist entirely of music notation (e.g. `♪ instrumental ♪`)
- **Remove SDH annotations** — removes sound effect descriptions and non-speech cues (e.g. `[LAUGHS]`, `[door slams]`). Carries an accessibility warning — disabled by default
- **Remove speaker labels** — strips leading speaker identifiers (e.g. `JOHN:`, `NARRATOR:`)

### Formatting

- **Strip formatting tags** — removes HTML-style tags such as `<i>`, `<b>`, and `<font color=...>`. When enabled, two sub-options let you preserve `<i>` (italic) and `<b>` (bold) tags individually
- **Remove content between brackets** — five independent options for removing everything inside `{curly}`, `[square]`, `(parentheses)`, `*asterisks*`, or `#hashes#`

### Other

- **Normalize case** — converts all-caps lines to title case
- **Merge duplicate cues** — collapses back-to-back blocks with identical text into a single block

## Paths

Configure where SubForge looks for external tools. Each entry has a Browse button and a live status indicator showing whether the tool was found. Leave any field blank to rely on system PATH.

![Settings, Paths](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_Paths_Screenshot.png)

- **FFmpeg** — required for Embedded Subs, MP4 remux, and the Transcribe tab
- **ffprobe** — required for Embedded Subs and Image Subs track detection
- **mkvmerge** — required for MKV remux across all tabs
- **Tesseract** — required for the Image Subs tab
- **Whisper model directory** — where downloaded Whisper models are cached. Leave blank to use the default location inside SubForge's data folder

## Watch Folders

Add folders for SubForge to monitor continuously while running.

![Settings, Watch Folders](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_Watch_Screenshot.png)

The **Watch Folders** tab in Settings lets you tell SubForge to monitor one or more folders continuously while the app is running. Any new subtitle file that appears in a watched folder is cleaned automatically — no manual intervention needed.

### When to use it

- Your download client saves subtitle files to a known folder — SubForge cleans them the moment they land, before you even open them
- You have separate folders for movies and TV shows on different drives — add them both, since the watch list supports multiple folders
- You want a hands-off cleaning pass on anything that comes in overnight

### How it works

SubForge uses `QFileSystemWatcher`, which receives OS-level directory change notifications — there is no polling and no performance overhead when folders are idle. When a change is detected, SubForge checks for subtitle files it has not seen before in that directory. New files are cleaned in a background thread using the current global cleaning options and the default sensitivity setting from Settings > General. The UI is never blocked.

The status bar shows a green **● Watching N folder(s)** badge whenever any watch folders are active. When a file is cleaned, the status bar shows the filename and how many ad blocks were removed. Errors are shown in the same location.

Watch folder configuration is saved in `settings.json` and restored automatically on the next launch, so you configure them once and forget about them.

### Workflow

1. Open **⚙ Settings** and go to the **Watch Folders** tab
2. Click **Add Folder…** and select a folder to monitor — repeat for each folder you want to watch
3. Click **Save** — SubForge begins watching immediately. The green badge appears in the status bar
4. To stop watching a folder, open Settings > Watch Folders, select it in the list, and click **Remove**, then Save

### Important Notes
- Cleaning uses whatever sensitivity and cleaning options are active at the time the file appears — there is no per-folder configuration
- Watch folders only run while SubForge is open. Files that arrived while SubForge was closed are not retroactively cleaned on the next launch (use the Batch tab for that)
- The same folder can safely be your Batch target and a watch folder at the same time

## Scheduler

Configure folders to be scanned automatically on a flexible recurring schedule.

![Settings, Scheduler](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_Scheduler_Screenshot.png)

The **Scheduler** tab in Settings lets you configure folders to be scanned automatically on a flexible recurring schedule. Unlike Watch Folders (which only react to new files), scheduled scans clean everything in the folder at each run, including files that were there before.

### When to use it

- You want a regular overnight pass on your subtitle library to catch anything that slipped through
- Your download client renames or moves files after delivery, so Watch Folders can't reliably catch them
- You prefer a predictable, time-based approach rather than an event-driven one

### How it works

Each scheduled job has a folder and an interval. You choose from three modes: every X minutes, every X hours, or every X days at a specific HH:MM wall-clock time — with any number you want, no fixed presets. SubForge records the last time each job ran in `settings.json`. A timer checks every 60 seconds whether any schedule is overdue. When one is, the scan runs in a background thread — the UI is never blocked. All subtitle files in the folder are scanned recursively, and any with ad blocks above the current default sensitivity threshold are cleaned and written back in place.

**Startup catch-up:** If SubForge was closed when a scheduled scan was due, it runs immediately on the next launch, before the 60-second timer fires.

**Manual scan priority:** Scheduled scans will not start while a Batch or Embedded Subs scan is already running. The scheduler waits for the manual scan to finish before checking again.

### Workflow

1. Open **⚙ Settings** and go to the **Scheduler** tab
2. Click **Add Schedule…** — a dialog opens with a folder picker and three interval options
3. Browse for the folder you want to scan
4. Select your interval mode and enter a number:
   - **Minutes** — e.g. `30` to scan every 30 minutes
   - **Hours** — e.g. `2` to scan every 2 hours
   - **Days at** — e.g. `1` day at `02:00` to scan nightly at 2 AM
5. Click **OK**, then **Save** — the schedule is active immediately
6. The status bar shows a brief message when a scheduled scan starts and again when it finishes, including how many files were cleaned
7. To remove a schedule, select it in the list and click **Remove**, then Save

### Important Notes

- Cleaning uses the global cleaning options and the default sensitivity from Settings > General at the time the scan runs — there is no per-schedule configuration
- Each job's last-run timestamp is saved immediately when the scan starts, so a crash during the scan will not cause it to re-run on the next launch
- Multiple schedules can overlap (e.g. the same folder can be watched and scheduled) — they operate independently

## About

Shows the current version, author, and links to the GitHub repository and issue tracker.

![Settings, About](https://github.com/babcockdavidr/SubForge/blob/master/images/Settings_About_Screenshot.png)

### Important Buttons

- **What's New** — opens the release notes dialog showing the full changelog
- **View Error Log** — opens a scrollable log of any errors SubForge has encountered, with the log file path shown at the top. Each entry includes the originating tab, a UTC timestamp, and the full traceback. A **Clear Log** button resets the file
- **Open Data Folder** — opens the directory containing `settings.json`, logs, and the Whisper model cache directly in your file manager
- **Report an Issue** — opens the GitHub issue tracker in your browser