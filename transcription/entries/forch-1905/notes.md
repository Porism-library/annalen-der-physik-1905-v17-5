# Notes: forch-1905 (Carl Forch, "Das Molekularvolum des gelösten Naphtalins")

Printed pages 1012–1017, PDF 236–241. The entry starts at the top of PDF 236 and ends on PDF 241
with "(Eingegangen 17. Juli 1905.)"; nothing of the neighbouring entries shares its pages.

## What was done

- Pass 1: read all six pages next to the OCR; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against zooms; mathematics and both tables
  from zooms at 300–600 dpi. Six footnotes, two displays (both on PDF 236), two tables.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Checks on the tables

Every value of Table I was read at 600 dpi (the scan's old-style 3 and 8 look alike; the OCR read
123,37 as 128,37, 9,3483 as 9,3488, 103,4 as 108,4 and so on). As a check, the means of Table I's
columns were computed and compared with Table II ("Mittelwerte"): φ_s, φ_w, dφ_s, dφ_w for Toluol,
Chloroform, CS₂ and Äther all agree to the last printed figure (for example Chloroform φ_s:
mean 123,494 → 123,49, which confirms the reading 123,33 in the fourth row; dφ_w: mean 0,1010,
which confirms 0,0983). CS₂ dφ_w gives 0,07166, printed 0,0716 (a matter of rounding, not changed).

## Looks wrong in the original (kept as printed)

- PDF 236, first display: `m_s · φ_s + w_w · φ_w = 1000.` The second factor pair has a printed
  italic **w** where the text defines m_w (checked at 600 dpi: the letter is a w, not an m). Comment in the source.
- Heydweiller, Wied. Ann. 61 is cited as p. 538 (PDF 238, fn 2) and p. 537 (PDF 240, fn 1). Both read at 375–400 dpi.
  They may be two different places; not a certain misprint.
- PDF 239: "von den für die drei anderen Lösungsmitteln gefundenen" (dative -n after "den ... Lösungsmitteln" is as printed).

## Faint or broken marks (kept at their sensible reading)

- PDF 237, Table I, Äther, last φ_w row: the 0 of "103,08" is broken and looks like a C. Written 103,08, with a comment.
- PDF 240: "0,0000516" is printed with a small gap before the 6 (letterspacing); written without it.
  "0,000 155" is printed with a space after the third 0 and kept with that space.

## Judgments for the reviewer

- **Repeated footnote mark** (PDF 236): "Bezeichnen wie früher 1)" prints the mark 1) a second time;
  the page has one footnote 1) (Ann. d. Phys. 12. p. 591), attached to "Arbeit 1)". The second mark is a comment.
- **Multiplication dots** (PDF 236): the first display has centred dots, the second has dots on the
  baseline (`m_s . dφ_s + m_w . dφ_w`). Both written `\cdot` (clarity over typography); a comment records the low dots.
- **Table I layout** (PDF 237): the printed table staggers its rows: m_s, m_w on each concentration's line,
  the values computed from two neighbouring concentrations on a line between them. Kept as alternating rows with empty cells.
  The solvent headings ("Naphtalin in Toluol." etc.) are rows spanning all six columns. The printed table has no caption,
  so the `table` has an empty `title`; PreTeXt numbers it (printed "Tabelle I.").
- **Table II** (PDF 240): the vertical "Naphtalin" with a brace across all four rows is put in the first row's first cell
  (PreTeXt has no row spans); its subtitle "Mittelwerte." is the `title`. The Äther cell "114,3 / bis / 117,4" (three lines) is one cell "114,3 bis 117,4".
  Column heads `d\varphi_{\text{Fl.}}` and `d\varphi_{\text{rein}}` have upright subscripts as printed; CS₂ written `\text{CS}_2`.
- **Zusammenfassung** (PDF 240): an italic run-in "Zusammenfassung." begins the closing paragraph; marked as a `paragraphs`
  titled "Zusammenfassung" that also holds the place line and the "Eingegangen" line.
- **Φ** (PDF 239, 240): the italic capital Phi with subscript s and prime (Φ_s′) and with subscript w (Φ_w) is written `\Phi`.
  φ is the open form, `\varphi`, per the conventions.
- **Spaced names** (Forch, Heydweiller, Kopp, Lossen, Zander, Landolt, Börnstein, Darmstadt): letterspacing, set as plain text.
  Bold volume numbers in the footnotes ("12.", "61.") are typography, set plain.
- **Ranges** "0,2—0,5 Proz." (PDF 238) and "80—100°" (PDF 240) written with `<ndash/>`.
- "±0,10" etc. (PDF 239) written as `<m>\pm 0{,}10</m>`.
- References to the tables ("Tab. I", "Tab. II") are `xref`s with `text="custom"`.
- All footnote references are to works outside this book (no XREF comments needed).

## Renumbered divisions

None.

## Conventions to add

- A table whose printed label is only "Tabelle I." is a `table` with an empty `title` (a subtitle such as "Mittelwerte." becomes the `title`); printed label in an `Original` comment; citations "Tab. I" are `xref text="custom"`.
- Staggered table rows (values computed between two lines) are kept as alternating rows with empty cells.
