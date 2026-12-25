# Notes: wiersch-1905

Entry 11, Edmund Wiersch, "Über die Deutlichkeit akustischer Reproduktionen ...",
printed pages 999–1004 (PDF 223–228). The article runs from the heading on PDF 223 to
"(Eingegangen 2. August 1905.)" on PDF 228. It shares no page with its neighbours.

## What was done

- Pass 1: I read all six page images against `./scan pagetext 223 228` and wrote
  `manifest.md`.
- Pass 2: I wrote `source/entries/wiersch-1905.ptx`. The prose comes from the OCR, checked
  line by line against the images. I zoomed into every italic passage, the list in small
  type, the margin labels, and each doubtful mark. Page comments are at all six page
  starts.
- Pass 3: `./scan validate` reports "validation: clean", and every reference has its
  target.

The article has no mathematics, displays, figures, tables, bibliography or divisions, so
the display count is 0 and 0. It has one footnote (`wiersch-1905-fn-patent`, PDF 226). I
added no macros.

## Structure: the list of results (PDF 226–227)

- The ten numbered results are set in small type.
- Three braces in the left margin group them. Each brace has a label printed sideways:
  - "Eigenton tiefer als gebräuchlich" for 1–5;
  - "Eigenton gebräuch-/licher Höhe" for 6–7;
  - "Eigenton höher als gebräuchlich" for 8–10, on PDF 227.
- I set the list as a `dl` inside the introducing paragraph. The brace labels are the item
  titles. Each result is a `p`, with its number typed as printed ("1.", ... "10.").
- I did not use an `ol` because the run of numbers 1–10 spans three groups, and PreTeXt
  would restart the count in each group.
- Reviewer: please check that this rendering is acceptable.

## Looks wrong in the original (kept as printed)

- PDF 227, last line: "welch erstere beim Vor- und Rückschwingen", where "welche" is
  expected. The zoom confirms the page prints "welch".

## Faint marks (sensible reading kept, commented)

- PDF 228, "gar nichts zu tun hat." The OCR read a comma. The image shows a faint mark at
  the line end, and "Näheres" follows with a capital, so I read it as a full stop.
- PDF 227: the "s" of "als" in the margin label is worn (it looks like "alu"). I read it
  as "als".
- PDF 224: the OCR's "letztere," is "letztere." on the image.
- PDF 225: the OCR's "lieg." is "liegt." on the image.

## Judgments for the reviewer

- **Italics (`em`):**
  - PDF 223: the quoted letter "f", written `<q><em>f</em></q>`.
  - PDF 225–226: two whole sentences.
  - PDF 227: "diese Erscheinung ... Ursprunges."
  - PDF 228: "zweimal", "zwei", and the sounds *sch*, *ch*, *s* (each set in its own
    `em`; the commas between them are roman).
- **Spelling at line ends:**
  - "elektro-/akustischen" (PDF 223, 227) is broken at a line end both times and never
    printed mid-line. I joined it as "elektroakustischen".
  - "Haupt-Doppelschwingung" (PDF 228) is hyphenated mid-line, so I kept the hyphen.
  - "Konsonanten- bez. Zischlautschwingungen" (PDF 224) is a suspended hyphen, kept.
- **"14 mm":** the space is narrow on PDF 226–227 (the OCR gives "14mm"). I wrote
  "14 mm" all three times.
- **Letter-spacing:** "König" in "Königschen" (PDF 224) is letter-spaced. I set it as
  plain text, with a comment, as other entries do.
- **Byline and heading:** the title's closing semicolon and the "von ... ." of the byline
  are recorded in comments.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- A list grouped by margin braces with sideways labels: a `dl` whose titles are the
  labels, with the printed item numbers typed by hand (PDF 226–227).
