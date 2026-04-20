# Tab Layout

For scanning PGS (Blu-ray) and VOBSUB (DVD) image-based subtitle tracks using Tesseract OCR.

![Image Subs Tab](https://github.com/babcockdavidr/SubForge/blob/master/images/Image_Subs_Screenshot.png)

# Workflow

1. Drop a video file onto the drop zone, or use the handoff button from Embedded Subs
2. SubForge extracts one bitmap per subtitle event, runs Tesseract OCR, and assembles the text into a subtitle file
3. The detection engine runs on the OCR output unchanged — the same pipeline as text tracks
4. Use the **Sensitivity slider** to adjust the detection threshold
5. After scanning, the detail pane switches to an editable table — double-click any text cell to correct OCR errors before saving
6. Use **Save as .srt** to write the OCR'd subtitle as a standalone file next to the video
7. Use **Remux into video** to add the text track to the video — on MKV, you can choose to replace or keep the original image track alongside it