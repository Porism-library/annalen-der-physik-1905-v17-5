# Notes: nernst-1905

Entry 15, "Zur Bestimmung der Gefrierpunkte verdünnter Lösungen (Antwort an Hrn.
Meyer-Wildermann)", by W. Nernst and H. Hausrath; printed pp. 1018–1020, PDF 242–244.

## What was done

- Pass 1: read the three page images with the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed into `source/entries/nernst-1905.ptx`. Prose from the OCR, read against
  the page images; the single display and the footnotes read from zooms (300–464 dpi).
- Pass 3: `./scan validate` clean; every reference has its target.

Contents: 6 paragraphs plus the closing "(Eingegangen 22. Juli 1905.)"; 1 display
(equation (1), PDF 243, `nernst-1905-eq-1`, `number="yes"`, cited once as "Formel (1)" on
PDF 244); 7 footnotes (5 on PDF 242, 1 on PDF 243, 1 on PDF 244); no figures, tables,
divisions or macros. Display count per page: PDF 242: 0, PDF 243: 1, PDF 244: 0, and the
file has the same.

## OCR corrections (read on the image)

- PDF 242: "ürwiderung" → "Erwiderung"; footnote marks read as "!", "}?", "?", "‘", "®".
  Footnote 3 is "3)" (OCR "8)"); footnote 4 "p. 359" (OCR "859"; the old-style 3, same shape as
  the footnote mark 3).
- PDF 243: equation (1) "dt=K(T,- t)dz" → `dt = K(T_0 - t)\, dz`; "£", "&" → *t*; "7,", "Z,," →
  *T*₀; footnote "1. e." → "l. c.".
- PDF 244: "Wiitig" in the imprint (left out anyway).

## Looks wrong in the original (kept as printed)

- PDF 243, last paragraph: "erreicht wurde p. 689 und 690)," — the opening parenthesis is
  missing on the page (zoomed: the line begins "p. 689"). Kept, with a comment.

## Judgments for the reviewer

- PDF 243, equation (1): the last factor is an italic Latin *z* (Nernst's time variable), not
  τ; read at 464 dpi.
- PDF 242 "Nernst-/schen" and PDF 244 "Nernst-/sche" are broken at line ends; joined as
  "Nernstschen", "Nernstsche" (the period's spelling, as "Kahlbaumschen" elsewhere in the
  book). "Nernst-Abeggschen" (PDF 242) is printed with a hyphen mid-line and keeps it.
- PDF 244 "Sy-/stemen" joined as "Systemen" (the old German break before "st").
- PDF 244: a speck before "sinn-/reichen" read as dirt (comment in the source).
- German quotations „…“ are `<q>`; the quoted title of Meyer-Wildermann's paper (PDF 244)
  too, since it is printed as a quotation.
- Letter-spaced names set as plain text, as in the other entries.
- Volume numbers in bold in the footnotes are set plain, as in the other entries; journal
  abbreviations and "Annalen" in the text are `<pubtitle>`.
- "220—221" in footnote 2 (PDF 242) is a page range: `<ndash/>`.
- The printer's imprint "Druck von Metzger & Wittig in Leipzig." under the article (PDF 244)
  closes the Heft and is left out (comment in the source).
- References to Ann. d. Phys. 9 and 16 (footnotes 3 and 5, PDF 242) carry
  `<!-- XREF: ..., not in this book -->` comments.

## Renumbered divisions

None.

## Conventions to add

None needed.

## Unreadable

Nothing.
