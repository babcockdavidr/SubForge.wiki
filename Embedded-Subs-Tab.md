For scanning, editing, and cleaning embedded subtitle tracks inside video files without extracting them first.

![Embedded Subs Tab](https://github.com/babcockdavidr/SubForge/blob/master/images/Embedded_Screenshot.png)

# Workflow
1. Click **Add Folder** to choose a folder — SubForge scans recursively for `.mkv`, `.mp4`, `.m4v`, `.avi`, `.ts`, and other container formats
2. Click **Scan** — [[ffprobe|Installing FFmpeg]] reads each file's subtitle streams. Text tracks are analysed immediately; image tracks are flagged for OCR
3. Each video appears in the left list with a color-coded summary of its subtitle tracks
4. Click a track to see its subtitle blocks in the detail pane — the pane switches to an editable table showing every block. Double-click any text cell to correct it before saving
5. Check the box next to any flagged track to select it for cleaning, then use **Clean & Remux** to write a new video with the cleaned subtitle replacing the original
6. To permanently remove a subtitle track from a video, click the **✕** button on the right side of that track row. Marked tracks are excluded from the output on the next remux — useful for removing unwanted language tracks or clearing all existing subtitles
7. For image tracks, use **Open in Image Subs →** to hand the file off to the [[Image Subs tab]] for OCR
8. For videos with no subtitle tracks of any kind and no external subtitle file detected, use **Open in Transcribe →** to hand the file off to the [[Transcribe tab]] for audio transcription
9. Videos with no embedded tracks but with an external subtitle file sitting alongside them are labelled "no embedded subtitle tracks — external subtitle file(s) detected" so you can distinguish them at a glance from videos that truly have nothing
10. The **Clean & Remux** button shows a count when multiple videos are involved (e.g. **Clean & Remux (4)**) and processes them all in sequence