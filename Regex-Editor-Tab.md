# Tab Layout

For managing and editing the regex profiles that drive ad detection.

![Regex Editor Tab](https://github.com/babcockdavidr/SubForge/blob/master/images/Regex_Screenshot.png)

# Workflow

1. Choose a profile from the dropdown (e.g. `global.conf`, `english.conf`)
2. Edit patterns in the PURGE_REGEX or WARNING_REGEX sections
3. Click **Save** — the engine hot-reloads immediately and all open files are re-analysed
4. Use **+ New Profile…** to create a language-specific profile
5. Use **Test** to verify a pattern against sample text before saving