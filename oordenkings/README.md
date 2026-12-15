# Oordenkings

Daily devotionals, read one day at a time. English for now.

```
oordenkings/
  index.html                 list of devotionals (one card each)
  oordenkings.css            shared look + print layout
  the-secret-place/
    index.html               landing page: intro, day list, Continue / Print all
    dag.html                 one page that shows any day: dag.html?d=1  (all days: dag.html?all=1)
    days.json                title, planned total (52), and the list of days
    days/01.json             the text of each day
    pdf/day-01.pdf           the author's original, offered as a download
    banner.jpg, cover.jpg    image from the PDF
```

## Adding a day

1. Put the PDF in `pdf/` as `day-02.pdf` (two-digit number).
2. Add the text as `days/02.json`, the same shape as `01.json`.
3. Add one line to the `days` list in `days.json`:
   `{ "n": 2, "title": "…", "pdf": "pdf/day-02.pdf" }`

The landing page, the "coming soon" line and the next/previous buttons all update by themselves.

## Notes

- Progress (last day read, days marked done) and anything typed into the write-in boxes is stored in the reader's own browser only. Nothing is sent anywhere.
- Print: every day prints on clean white A4 with lines to write on. Anything already typed prints in place of the lines.
- The pages fetch JSON, so open them through the site (or a local server), not by double-clicking the file.
