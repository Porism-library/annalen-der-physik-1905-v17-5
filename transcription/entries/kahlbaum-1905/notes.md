# Notes: kahlbaum-1905

Article 13, G. W. A. Kahlbaum, "Notiz über die verzerrten Bilder, welche durch Radiumbromid auf
der photographischen Platte hervorgerufen werden", pp. 1009–1011 (PDF 233–235), with Tafel V (PDF 245).

## What was done
- Pass 1: read the three pages and the plate. The OCR text was checked against the page images,
  with 300-dpi zooms of the heading, the quotations, the italic passages and the doubtful words. Manifest written.
- Pass 2: the whole entry is in `source/entries/kahlbaum-1905.ptx`: 13 paragraphs, the place and date line,
  the "Eingegangen" line, and the plate as a figure. It has page comments for 1009, 1010 and 1011. There is
  no mathematics, so there are no displays: 0 on each page, and 0 in the file.
- Plate cropped with `./scan crop 245 70 142 202 210 1` → `assets/kahlbaum-1905-figure-1.{pdf,svg}`
  (photograph only, checked against a zoom of the same box).
- Pass 3: `./scan validate`: clean, and every reference has its target.

## Judgments for the reviewer
1. **Where the plate goes** (PDF 245): the plate is bound at the end of the Heft. I placed it as a `figure` at the end
   of the chapter, after "(Eingegangen …)". The two citations "Taf. V" (PDF 233 heading and PDF 234) are
   `xref text="custom"` to it.
2. **The plate's caption** (PDF 245): the plate has no caption. It prints "Annalen der Physik, IV. Folge, Band 17." and
   "Tafel V." at its head and "G. W. A. Kahlbaum." beneath. These are joined in the caption, with an mdash before
   the name (my addition).
3. **"(Hierzu Taf. V.)"** (PDF 233) is a paragraph, because a chapter has no subtitle. This follows himstedt-1905's practice.
4. **Petri's title** (PDF 233) is an `articletitle` (PreTeXt adds the quotation marks); "Annalen" in "dieser Annalen"
   is a `pubtitle`. The original sets both in roman.
5. **References to Petri's paper**: "Heft 5 dieser Annalen, p. 951. 1905" and "p. 956" (PDF 233, 234) are
   Annalen Bd. 16 (issued 16 May 1905), not this Heft. Bd. 17's pp. 951–956 are Reiger's article. They are marked
   `<!-- XREF: ..., not in this book -->`. The volume number 16 does not appear on the page; it is inferred from the date
   and from the page numbers here belonging to another article, so the comment is "probably" in spirit.
6. **Paragraphing on PDF 234**: "Der kursiv gesetzte Teil …" starts flush left right after the closing quotation mark.
   I took it to be the same paragraph as the quotation. The quotation itself starts with an indent, so it is a paragraph of its own.
7. **Italic in Petri's quotation** (PDF 234): "daß nur bei … auftreten können." is italic, with its full stop.
   `<em>` closes after the full stop, inside the `q`.
8. **Line-end hyphens joined**: "thermoelek-trischen/-trischer" → thermoelektrisch- (PDF 235 prints "thermoelektrischen"
   mid-line). "chimi-ques" → "chimiques". "besprechenden", "aneinander", "Bekanntgabe" and the other words broken at line ends are joined.
9. **Faint marks**: the full stop after "Laborat" (PDF 235) is faint; I read it as a full stop, with a comment.
   "1 cm" (PDF 235): the OCR read "Icm", but the zoom shows the figure 1.

## Letter-spaced words (set as plain text, following the other entries)
"Josef Petri" and every "Petri" (PDF 233–235), "Gieselsches" (PDF 235) and "Basel" (PDF 235).

## Looks wrong in the original (kept as printed; zoom-confirmed)
- "Versuchanordnung" (PDF 233), not "Versuchsanordnung".
- "eine … in den Handel gebrachten Radiographie" (PDF 234): the adjective ending does not agree.
- "an Stelle, welche …" (PDF 234), inside Petri's quotation; it is probably his wording.

## Renumbered divisions
None.

## Conventions to add
- A plate bound elsewhere in the volume (Tafel) goes as a `figure` at the end of the entry that cites it, and its
  citations are `xref text="custom"`. The plate's head line and signature go in the caption.
- "dieser Annalen" is `<pubtitle>Annalen</pubtitle>`.

## Unreadable
Nothing.
