# Tab Layout

For loading, inspecting, and cleaning individual subtitle files.

![Single File Tab](https://github.com/babcockdavidr/SubForge/blob/master/images/Single_Screenshot.png)

**Workflow:**
1. Drop one or more subtitle files onto the drop zone, or use **Browse** / **Open Folder**
2. Files are analysed automatically in a background thread — the file queue on the left turns red for files with ads, orange for warnings, or green for clean. The color reflects the file's status at the time it was analyzed; it does not update when the sensitivity slider is moved
3. Each subtitle block is listed with its timestamp, confidence score, and a colour indicator (red = ad, orange = warning, grey = clean)
4. Use the **Sensitivity slider** to adjust the detection threshold — the block list re-colors instantly without rescanning
5. Click any block to see its full text in the detail pane, along with exactly which detection patterns triggered it. The full file report appears in the pane below
6. Use the three action buttons to handle each block:
   - **Mark as Ad** — flags this block for removal in this session (`Delete` key)
   - **Keep Block** — clears any flag, marks it as clean (`Space` key)
   - **Always Mark as Ad…** — opens the Add Pattern dialog (see below)
7. Click **Clean & Save** (`Ctrl+S`) to write the cleaned file — a confirmation dialog shows exactly how many blocks will be removed
8. Use **Prev File** / **Next File** to move through the queue

---

## Shift Timestamps

The **Shift Timestamps…** button in the Single File action bar fixes subtitles that are all off by the same amount — every line arrives too early or too late by a consistent delay.

**When to use it:**
- You downloaded subtitles for a different release of the same film (theatrical vs. extended cut, different encode, different streaming rip)
- A re-encode trimmed or added a few seconds of black at the start of the video
- The subtitles are otherwise correct — the dialogue matches, the pacing is right — but everything is uniformly ahead of or behind the audio

**When *not* to use it:**
- The subtitles start roughly in sync but drift further and further out over time — that is a framerate mismatch. Use **Stretch Timing…** instead (see below)

**Workflow:**
1. Load a subtitle file in the Single File tab
2. Click **Shift Timestamps…**
3. Enter an offset in milliseconds — positive to shift later, negative to shift earlier (e.g. `2000` for 2 seconds later, `-800` for 800 ms earlier)
4. The live preview updates instantly, showing the before and after timestamps for your first three blocks so you can verify the offset is correct before committing
5. Click **OK** — all timestamps in the file are shifted in memory. No file is written yet
6. Review the result in the block list, then click **Clean & Save** (`Ctrl+S`) to write the file

The shift is non-destructive until you save. If you enter the wrong value, simply click **Shift Timestamps…** again and apply a correcting offset, or close the file without saving and reload it.

---

## Stretch Timing

The **Stretch Timing…** button fixes subtitles that start roughly in sync but drift progressively further out of sync as the video goes on — the classic symptom of a framerate mismatch between the subtitle file and the video it was made for.

**When to use it:**
- The first few lines are close but the gap grows — by the end of the film the subtitles are several seconds behind or ahead
- Subtitles were authored at 23.976 fps but the video runs at 25 fps (or any other common mismatch)
- You converted a video between PAL and NTSC frame rates without re-timing the subtitles

**When *not* to use it:**
- Every line is off by the same fixed amount — use **Shift Timestamps…** instead (see above)

**How it works:**

You give SubForge two anchor points — a timestamp near the start of the file and one near the end. For each anchor, you provide the timestamp where that subtitle line currently appears and the timestamp where it should actually appear. SubForge calculates a linear scale factor from those two corrections and applies it to every block in the file, proportionally adjusting everything in between.

The dialog pre-fills both anchors with the first and last block timestamps as a starting point. A live preview shows how the first and last blocks will move so you can verify the correction is reasonable before committing.

**Workflow:**
1. Load a subtitle file in the Single File tab
2. Find a line near the start that you can match to the audio — note its current timestamp and the correct one
3. Find a line near the end and do the same
4. Click **Stretch Timing…**
5. Fill in the four fields: current and correct timestamps for Anchor 1 (near start) and Anchor 2 (near end). Format is `HH:MM:SS,mmm` — e.g. `00:01:23,450`
6. The live preview updates as you type, showing the before/after for the first and last blocks
7. Click **OK** — all timestamps are rescaled in memory. No file is written yet
8. Review the result in the block list, then click **Clean & Save** (`Ctrl+S`) to write the file

Like Shift, the stretch is non-destructive until you save. If the result looks wrong, close the file without saving and reload it.

---

## Always Mark as Ad (Add Pattern Dialog)

The **Always Mark as Ad…** button teaches SubForge to recognise a pattern permanently, so it is automatically flagged in every future file — not just the current one.

![Always Mark as Add dialog](https://github.com/babcockdavidr/SubForge/blob/master/images/Add_Pattern_Screenshot.png)

**Workflow:**
1. Select a flagged or suspicious block in the Single File tab
2. Click **Always Mark as Ad…** — a dialog opens showing the block's original text
3. A regex pattern is auto-suggested based on the text:
   - URLs and domains are extracted and escaped (e.g. `www.somesite.com` → `www\.somesite\.com`)
   - Capitalised proper nouns are wrapped in word boundaries (e.g. `TeamAwesome` → `\bTeamAwesome\b`)
   - Everything else is escaped and boundary-wrapped as a fallback
4. Edit the suggested pattern if needed — it is a standard case-insensitive regex
5. Click **Test match** to verify the pattern actually matches the block text before saving
6. Choose which profile to save it to (defaults to `global.conf` which applies to all languages)
7. Choose the detection level:
   - **PURGE** — any match removes the block outright (+3 points)
   - **WARNING** — any match adds a caution flag (+1 point)
8. Click **Save** — the pattern is written to the `.conf` file, the engine hot-reloads immediately, the current block is marked as an ad, and the open file is re-analysed with the new pattern applied