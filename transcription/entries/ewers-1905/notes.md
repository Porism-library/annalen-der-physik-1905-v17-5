# Notes: ewers-1905, "Die Spitzenentladung in ein- und zweiatomigen Gasen" (pp. 781–860, PDF 5–84)

## What was done

- I read the skill's SKILL.md, scans.md, pitfalls.md, identifiers.md and figures.md, the book's
  conventions.md, and a finished sibling entry (einstein-1905) with its review. Then I wrote
  `manifest.md` (pass 1).
- Pass 2: I transcribed the whole entry into `source/entries/ewers-1905.ptx`, from the heading on PDF 5 to
  "(Eingegangen 5. Juni 1905.)" on PDF 84.
  - The prose comes from the OCR (`./scan pagetext`), checked against every page image. Italics,
    letters and doubtful digits were checked on zooms.
  - All mathematics and every table value were read from zooms, which are kept in `zoom/`.
  - Page comments `<!-- page N (PDF M) -->` mark printed pages 781–860. Words broken at a page turn
    are joined with the comment inside the word, as conventions.md asks.
- I cropped twenty figures (`assets/ewers-1905-figure-1` … `-20`, PDF and SVG). Each has a
  `description`. Figs. 1–5 have no printed caption and carry an empty `caption`. None was redrawn.
- No macros were added to main.ptx.
- Pass 3: `./scan validate` is clean, and every reference has its target. HTML and PDF were not built,
  as instructed.
- The files `ocr-*.txt` in this folder are saved OCR output that I used while reading. They are not part
  of the transcription.

## Structure

- The unheaded opening (literature survey, PDF 5–13) is the chapter's `introduction`.
- The bold headings become `section`s, the numbered headings below them `subsection`s, and the letter
  headings `subsubsection`s. The full list is in manifest.md.
- Below the subsubsection level ("1. Bestimmung …", "2. Die Stromcharakteristiken", "a) Positive
  Entladung" under a Reihe, and "a)"/"b)" under the helium and argon parts), the headings are titled
  `paragraphs`. PreTeXt has no further division.
- Three times the original stacks "2. Die Stromcharakteristiken." directly on "a) …" with no text between
  (PDF 61, 65, 73). An empty `paragraphs` does not validate, so the two headings share one title,
  "2. Die Stromcharakteristiken. a) …", with a comment.
- The 31 tables are `table`s with an empty `title`, or a `title` holding the printed pressure line
  ("p = 721 mm"). PreTeXt supplies "Table N" itself. Each table's printed number is in its `Original`
  comment.
  - A table printed across a page turn is one table, with the page comment between its rows
    (Tab. 1, 2, 26, 28, 30).
  - The −189° block that the original sets below a two-column table is kept as further rows of the same
    `tabular`, with a header row.
- The ditto mark „, which the tables print for a repeated power of ten (and in two value lists), is kept
  as a text character in the cells. Every table value was checked against the square root (or 2/3
  power) in its third column, and all agree within rounding except where noted below.
- The four short lists of 10 A on PDF 79 and 80 and the mean free path list on PDF 79 are `tabular`s
  (in `sidebyside` pairs, as printed). They are not numbered tables, since the original gives them no
  number.
- References in the text:
  - "Fig. N", "Tab. N", "(I)", "(II)", "(III)", "(Ia)" are `xref text="custom"` with the printed words.
  - The page references ("vgl. p. 785", "oben p. 788", "Gesetz II von p. 817", …) are `xref`s to the
    paragraph or display on that page. I gave those paragraphs `xml:id`s:
    - `ewers-1905-p-tamm` (p. 785), `-p-verunreinigung` (p. 787), `-p-reinheit` (p. 788),
      `-p-quelle` and `-p-kontrolle` (p. 789), `-p-galvanometer` (p. 790), `-p-drucke` (p. 792),
      `-p-phosphor` (p. 798), `-p-eisenrohre` (p. 800);
    - `-p-tab1-intro` (p. 813), `-p-helium-pos-kreise` (p. 814), `-p-helium-neg-spitze` (p. 816),
      `-p-kolumnen` (p. 817), `-p-stillstand` (p. 835/836), `-p-i23` (p. 840),
      `-p-stickstoff-150` (p. 849).
  - "Gesetz I von p. 815" and "(vgl. p. 815)" point to the display (I).
- (I), (II) and (III) are printed a second time, with their labels, in the summary (PDF 77, 81, 82). The
  repeats carry the same hand label `\tag{}` but no `xml:id`, so every reference goes to the first
  occurrence.
- The italic law on PDF 79 ("Das Produkt aus dem Minimumpotential M … nahezu den gleichen Wert") is a
  paragraph of its own with the display (Ia) inside it. I kept it as `em` text, not as a `principle`
  block, because it is run in after "Dasselbe lautet:" and the original gives it no heading.
  **Reviewer: decide whether the standing rule on unheaded statements should make this a block.**

## Renumbered divisions

No division has a printed label that the text cites, so there is nothing to renumber for references.
PreTeXt numbers the divisions itself:

| printed label | PreTeXt (in chapter 1) | xml:id |
|---|---|---|
| 1. Darstellung des Heliums | 1.2.1 | ewers-1905-helium-darstellung |
| 2. Darstellung des Argons | 1.2.2 | ewers-1905-argon-darstellung |
| 3. Darstellung des Wasserstoffs | 1.2.3 | ewers-1905-wasserstoff-darstellung |
| 4. Darstellung des Stickstoffs | 1.2.4 | ewers-1905-stickstoff-darstellung |
| a), b) (Helium); a)–e) (Argon) | 1.2.1.1–2; 1.2.2.1–5 | ewers-1905-helium-a/-b; ewers-1905-argon-a … -e |
| 1. Bestimmung der Minimumpotentiale (Helium, Argon) | 1.4.1.1, 1.4.2.1 | ewers-1905-helium-minimum, ewers-1905-argon-minimum |
| 2. Die Stromcharakteristiken (Helium, Argon) | 1.4.1.2, 1.4.2.2 | ewers-1905-helium-strom, ewers-1905-argon-strom |

## Conventions to add

- **Powers of ten in tables and text:** the printed "1,35.10^{-7}" is written `1{,}35 \cdot 10^{-7}`
  (decimal comma braced, the printed point as `\cdot`).
- **Ditto marks in tables:** „ is kept as printed, as text in the cell.
- **Disponible Spannung:** `\bar{V}`.
- **Degrees:** `^{\circ}` in mathematics. The Unicode ° is not used, since validation warns about it.
- **Stacked headings with no text between them** at a level PreTeXt lacks share one `paragraphs` title.
- **Table titles:** PreTeXt supplies "Table N". The `title` holds only what the original prints under
  "Tabelle N" (the pressure line), or is empty.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 12: "möglichst **zn** variieren" (zoom p12-zn).
- PDF 23: "eine ungefähre **Vortellung**" (zoom p23-vortellung2).
- PDF 54: "disponible **Spannnung**".
- PDF 57: "gemessene **Leittähigkeit**" (zoom p57-leit2).
- PDF 70: "(vgl. Fig. 18." has no closing parenthesis, and "die **Formell** (II)".
- PDF 56, Tab. 13, −65°, first row: "**945** . 10⁻⁸" with no decimal comma (zoom p56-945). Its square root
  0,972 · 10⁻⁴ belongs to 9,45 · 10⁻⁸.
- PDF 67, first line: "beim Stickstoff¹)" has a footnote mark but there is no footnote on the page. The
  mark is not printed in the transcription; a comment records it.
- PDF 5 (survey note): the date received is "5. Juni 1905" on the page. The survey says 1. Juni.

## Judgments for the reviewer

1. **PDF 9, Tamm's formula for E_x (changes the mathematics).** In this scan the small 2 and 3 look
   alike (conventions.md). The radical's index and the exponent of the brace have the same 3-like shape.
   I read the index as 3 (cube root of V/10⁵) and the exponent as 2. There is a comment in the file.
   Please check against a better copy.
2. **PDF 82, (IIIa) and (IIIa') (changes the mathematics).** The small exponents of a and V̄ are worn
   fractions (zooms p82-exp, p82-exp2). I wrote 3/2 throughout (i = a^{3/2} V̄^{3/2},
   di = (3/2) a^{3/2} √V̄ dV̄), which i^{2/3} = aV̄ requires. In (IIIa') the last dV̄ may lack its bar in
   the print; I wrote it with the bar.
3. **PDF 33, "zwischen den beiden Hähnen H₁ Fig. 5 und H₃ Fig. 2".** The subscript of the second H has
   the 2/3 shape. I read 3, the double-bore tap of Fig. 2 named H₃ in the same sentence (zoom p33-hahnes).
4. **PDF 81, "Stromstärkeeinheiten^{1/2}" and "E.M.E.^{1/2}".** The fraction's denominator is worn
   (zoom p81-exp3). I read 1/2, the unit of the square root of a current.
5. PDF 25: "explos’" is the OCR of a word whose end is broken away in the print (zoom p25-explosiv2).
   I supplied "explosiv" from the sense, with a comment.
6. PDF 48: a stray dot after "c =" in the first list of c (zoom p48-c). It is left out.
7. PDF 62, Tab. 18: the 4 of "4,25 · 10⁻⁶" is broken. Its square root 2,06 · 10⁻³ confirms it.
8. PDF 11: a reader's pencil note in the margin ("? der Spitze") is not transcribed. A comment records
   it.
9. PDF 16, Fig. 2: the right-hand scale note is cut off by the binding ("Maßstab 1:"). The description
   says so.
10. The apparatus letters were checked on zooms, since the OCR reads them as other characters:
    - K, A, H, M, F, B (PDF 19);
    - U, V, G, E, H₄ (PDF 20);
    - G, Q, R, H₄, E₁ (PDF 17);
    - H, J, A, O, S, R, P, K₁–K₃, h, C (PDF 30);
    - R, L, S, C, F, G, P, M, a, H₁–H₃ (PDF 31–33);
    - P₁, P₂, K₁, K₂, R (PDF 14–16).
11. Figure descriptions are my own. Figs. 1–5 have no printed caption, so their `caption` is empty.
12. Display count per page, checked against the file:
    - PDF 9: 5; PDF 39: 1; PDF 41: 1; PDF 48: 3; PDF 51: 1; PDF 63: 1;
    - PDF 65: 2; PDF 67: 2; PDF 74: 1; PDF 77: 1; PDF 79: 1; PDF 80: 2;
    - PDF 81: 1; PDF 82: 3 (one single, two of two lines each); PDF 83: 1.

## Numbering differences

PreTeXt numbers tables and figures on one shared counter and prefixes the chapter number, so the built
"Figure/Table 1.N" numbers do not match the printed "Fig. N" and "Tabelle N". The printed numbers are in
the `Original` comments, and every cross-reference prints the original's own words through `text="custom"`.
Footnotes are numbered by PreTeXt across the entry. The printed numbering, restarting on each page, is in
the `Original` comments.
