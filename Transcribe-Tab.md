# Tab Layout

For generating subtitle files from a video's audio track using Whisper AI — entirely on your own machine, with no internet connection required after model download.

![Transcribe Tab](https://github.com/babcockdavidr/SubForge/blob/master/images/Transcribe_Screenshot.png)

## Workflow

1. Drop a video file onto the drop zone, use **Browse**, or use the **Open in Transcribe →** handoff button from the Embedded Subs tab
2. If the video already has embedded or external subtitle tracks, an orange warning banner appears naming what was found — transcription may be redundant
3. Choose a **Model** (small is a good starting point; large gives the best accuracy)
4. Choose a **Language** (Auto-detect works well for most content)
5. Click **Transcribe Audio** — the model downloads on first use and is cached locally for all future runs
6. When transcription completes, the results appear in an editable table — double-click any text cell to correct the output before saving
7. Use **Save as .srt** to write the subtitle file, or **Remux into video** to add it directly to the video file
8. Check **Include non-speech audio annotations** to include cues like `[Music]` and `(applause)` in the output — unchecking this reduces accessibility for deaf and hard of hearing viewers

> **Note:** faster-whisper must be installed separately: `pip install faster-whisper`. It is not bundled in the Windows installer. When running from the installer, faster-whisper must be installed via pip in a Python environment that is on your system PATH.