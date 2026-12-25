# Notes: greinacher-1905

H. Greinacher und K. Herrmann, "Über eine an dünnen Isolatorschichten beobachtete
Erscheinung", printed pages 922–934, PDF 146–158. The article fills its pages exactly: it
begins at the head of page 922 and ends at the foot of page 934, so no neighbouring text was
involved.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 146 158`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked against the page images line by line, with zooms of
  every table, every number with a power of ten, every fraction and every doubtful line end
  (zooms in `zoom/`). Line-end hyphens joined; page-turn words joined with the page comment
  inside the word (conventions). Running heads, page numbers and the signature lines
  ("Annalen der Physik. IV. Folge. 17." with "60" on PDF 149, "60*" on PDF 151) left out.
- Two figures cropped (`assets/greinacher-1905-figure-1`, `-2`), not redrawn.
- Pass 3: `./scan validate`: clean, every reference has its target.

## Structure

- Byline "von H. Greinacher und K. Herrmann." → two `author` elements.
- § 1 to § 11: untitled `section`s (`greinacher-1905-sec-1` … `-sec-11`), printed label in
  `<!-- Original: § n. -->`. No renumbering: PreTeXt's 1–11 match the printed §§.
- Internal references "(§ 2 bis § 7)", "(vgl. § 8)", "vgl. § 6 Ende und § 8", "der §§ 4
  und 5", "(Fig. 1)", "wie Fig. 2" are `xref text="custom"` with the printed words.
- Ten footnotes, each with `<!-- Original: footnote n, page p -->`. The citations
  (Greinacher's dissertation in Ann. d. Phys. 16, Gaede in Ann. d. Phys. 14, Warburg in
  Wied. Ann. 40) are to works outside this book; the "l. c." notes point to the first.
- No displayed formulas on any page (counted on each of PDF 146–158: zero), so no `md`.
- Eight unnumbered, uncaptioned tables as bare `tabular`s (PDF 147 ×2, 150 ×2, 151, 152,
  156 ×2). Fig. 1 and Fig. 2 as `figure`s with empty caption (the page prints only
  "Fig. n.").
- The closing lines "Berlin, Physik. Institut d. Universität. Juli 1905." and
  "(Eingegangen 3. Juli 1905.)" are plain paragraphs at the end of § 11, like the
  acknowledgement before them.

## Judgments for the reviewer

1. **Fig. 1 placement** (PDF 149): set mid-page, interrupting the sentence "ist aus der |
   Kurve II zu ersehen"; placed after the paragraph, before the table of PDF 150. Comment
   in the source.
2. **Fig. 2 placement** (PDF 152): set at the left beside the text; placed after the large
   table, before "Aus den Zahlen". Comment in the source. The crop includes a short
   horizontal line with a small caret above the drawing, which seems part of the figure.
3. **Large table** (PDF 152): each measurement is two printed lines (two metals and their
   single voltages, joined by a brace to "ber."). Written as two rows, the shared values in
   the first; group labels ("1 Std. 160°" etc., set before braces spanning several
   measurements) in the first row of their group. Rotated headings (column M₁/M₂ and
   "Einzelspannung Volt") set upright. Every "ber." equals the sum of the two single
   voltages' magnitudes, which supports the readings.
4. **Fractions in the last column of the large table** (PDF 152), printed very small, read
   at 600 dpi: 18½, 6⅓, 23⅓, 27⅓, 19⅓, 17⅔, 17¾, 29½, 17⅓, 29½. Denominators 2 (flat foot)
   against 3 (round) settled by shape; the numerators of 17⅔ and 17¾ are too small to see,
   and were read as 2 and 3 because each is wider than a 1 and the fraction is proper.
   **Please check on the scan.**
5. **"5/4 Stunden"** (PDF 157, first line of the page): small numerator, read 5 (flag at
   top), 6 not excluded. Comment in the source.
6. **"1,08" / "1,38" / "1,33"** (PDF 147 tables): 3 and 8 of this face are close; read at
   600 dpi (closed left side = 8). OCR agrees for 1,38; it read 1,08 as printed too.
7. **"elektromotorische Kraft — Aufladespannung"** (PDF 158): a long dash meaning minus,
   kept as `<mdash/>` with a comment.
8. **Fractions of hours in the prose** (¹/₂, 1¹/₂, ³/₄, 1³/₄, 16¹/₂, 21¹/₄, 17¹/₂, 12¹/₂):
   written `\frac{a}{b}` in `m`; "19 stündiger", "½ stündigem", "17½ stündiger" keep the
   printed space before "stündig".
9. Speck after "Verhältnismäßig" (PDF 151) read as dirt (comment).
10. Spaced (gesperrt) names (Greinacher, Gaede, Dolezalek, Warburg, Marckwald) and the
    bold volume numbers of the footnotes set plain, as in the other entries.

## Looks wrong in the original

Nothing found that the page itself prints wrongly. OCR errors corrected from the image
include "Chlorcaleium" (Chlorcalcium), "Zu" (Zn), "gegenübergestell" (gegenübergestellt),
"Metall" (Metalle, PDF 154, end of line in the gutter), "Kur-schließen" (Kurzschließen,
PDF 158).

## Unreadable

None. See judgments 4 and 5 for the smallest numerals.

## Renumbered divisions

None.

## Conventions to add

- **Chemical formulas**: math roman, `\mathrm{P_2O_5}`, `\mathrm{CaCl_2}`, `\mathrm{H_2}`.
- **Primed electrode names** (Ag′, Cu′ = coated with Radiotellur) and ratios like Zn/Ag′:
  `\mathrm{Zn/Ag'}` in `m`; an unprimed lone element symbol (Zn, Pt) stays text.
- **Powers of ten with the baseline dot** ("0,16.10⁻⁹"): `0{,}16\,.\,10^{-9}`.
- **Printed fractions ¹/₂**: `\frac{1}{2}` in `m` (also mixed numbers `18\frac{1}{2}`).
- **Ditto marks** in tables: typed „ (U+201E), since they are not quotation marks.
- **Ranges** "140—170°", "1—3 mm": `<ndash/>`.
