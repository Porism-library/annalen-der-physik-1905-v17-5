# Manifest: ewers-1905, "Die Spitzenentladung in ein- und zweiatomigen Gasen"

Printed pages 781–860, PDF 5–84. Entry before: none (first article of the Heft). Entry after:
madelung-1905 (PDF 85). The article ends on PDF 84 with "(Eingegangen 5. Juni 1905.)".

## 1. Front matter

- Heading (PDF 5): "1. Die Spitzenentladung in ein- und zweiatomigen Gasen; von P. Ewers." Volume head
  "Annalen der Physik. Vierte Folge. Band 17." above it (not part of the entry).
- Author: P. Ewers (`<author>`). No abstract. Dated at the end (PDF 84): "München, 30. November 1904,
  Physik. Inst. d. k. Techn. Hochschule." and "(Eingegangen 5. Juni 1905.)" (the survey's note says
  1. Juni; the page prints 5. Juni).
- Acknowledgement: a closing paragraph to Prof. H. Ebert (PDF 84), kept as a paragraph.

## 2. Divisions

Unnumbered bold headings in the original; PreTeXt numbers them.

| printed heading | element | xml:id |
|---|---|---|
| (opening, unheaded) | introduction | — |
| Apparate | section | ewers-1905-apparate |
| Darstellung der untersuchten Gase | section | ewers-1905-darstellung |
| 1. Darstellung des Heliums | subsection | ewers-1905-helium-darstellung |
| a) Darstellung des Rohheliums | subsubsection | ewers-1905-helium-a |
| b) Das Ausfunken | subsubsection | ewers-1905-helium-b |
| 2. Darstellung des Argons | subsection | ewers-1905-argon-darstellung |
| a)–e) (five stages) | subsubsection | ewers-1905-argon-a … -e |
| 3. Darstellung des Wasserstoffs | subsection | ewers-1905-wasserstoff-darstellung |
| 4. Darstellung des Stickstoffs | subsection | ewers-1905-stickstoff-darstellung |
| Versuchsreihen | section | ewers-1905-versuchsreihen |
| Untersuchung der einatomigen Gase Helium und Argon | section | ewers-1905-einatomig |
| Helium | subsection | ewers-1905-helium |
| 1. Bestimmung der Minimumpotentiale | subsubsection | ewers-1905-helium-minimum |
| 2. Die Stromcharakteristiken | subsubsection | ewers-1905-helium-strom |
| a) Positive Entladung / b) Negative Entladung | paragraphs | ewers-1905-helium-strom-a, -b |
| Argon | subsection | ewers-1905-argon |
| 1. / 2. (as Helium) | subsubsection | ewers-1905-argon-minimum, -strom |
| a) / b) | paragraphs | ewers-1905-argon-strom-a, -b |
| Die zweiatomigen Gase Wasserstoff und Stickstoff | section | ewers-1905-zweiatomig |
| Wasserstoff | subsection | ewers-1905-wasserstoff |
| Reihe I und II bei +18° | subsubsection | ewers-1905-wasserstoff-reihe-1-2 |
| Reihe III bei verschiedenen Temperaturen | subsubsection | ewers-1905-wasserstoff-reihe-3 |
| Reihe IV. Kontrollreihe | subsubsection | ewers-1905-wasserstoff-reihe-4 |
| Stickstoff | subsection | ewers-1905-stickstoff |
| Reihe I bei verschiedenen Temperaturen | subsubsection | ewers-1905-stickstoff-reihe-1 |
| Reihe II bei +18° | subsubsection | ewers-1905-stickstoff-reihe-2 |
| Zusammenfassung der Resultate | section | ewers-1905-zusammenfassung |

Under the Reihe divisions the headings "1. …", "2. …", "a) …", "b) …" are a fifth and sixth level, for
which PreTeXt has no division: they are titled `paragraphs`. Where "2. Die Stromcharakteristiken" and
"a) …" are stacked with no text between, they share one `paragraphs` title.

## 3. Numbered items

- Displays labelled at the left with Roman numerals: (I) p. 815 `ewers-1905-eq-I`; (II) p. 817
  `ewers-1905-eq-II`; (III) p. 839 `ewers-1905-eq-III`; (Ia) p. 855 `ewers-1905-eq-Ia`; (IIIa), (IIa)
  p. 858 `ewers-1905-eq-IIIa`, `-IIa`; (IIIa'), (IIa') p. 858. (I), (II), (III) are printed again with
  their labels in the summary (pp. 853, 857, 858). All hand-labelled with `\tag{}`; none numbered by
  PreTeXt.
- Unlabelled displays: PDF 9 (five), 48 (three arrays of values), 51, 65 (two), 67 (two), 74, 80 (two),
  83.
- Figures 1–20: `ewers-1905-fig-1` … `-fig-20` (crops `assets/ewers-1905-figure-1` … `-20`). Figs. 1–5
  have no caption; Figs. 6–20 have one.
- Tables 1–31 ("Tabelle N"): `ewers-1905-tab-1` … `-tab-31`.
- Footnotes: numbered 1), 2) … afresh on each page; 32 in all, each with an `Original` comment (plus one mark without a note on PDF 67, see notes).

## 4. Numbering

The book's publication file is used as it is. PreTeXt numbers figures and tables on one shared counter
(`figures distinct="yes"` separates them only from blocks), so the built numbers do not match the printed
"Fig. N" and "Tabelle N"; the printed numbers are in the `Original` comments, and every reference uses
`xref text="custom"` with the printed words.

## 5. Macros and notation

No macros added. Decimal comma written `{,}` in mathematics; the printed multiplication point of powers of
ten (`1,35.10^{-7}`) as `\cdot`; degrees as `^{\circ}`; disponible Spannung as `\bar{V}`; chemical
formulas H₂, N₂ as `\mathrm{H}_2`, `\mathrm{N}_2`.

## 6. Bibliography

None as a list; all citations are in footnotes, kept as printed with journal titles in `pubtitle`.

## 7. Figures and tables

Figures cropped from the scan by hand (`./scan crop`), boxes from `./scan lines`. Tables transcribed as
`tabular`; the ditto mark „ for a repeated power of ten is kept as printed; every value was read on a
zoom and checked against the square root (or 2/3 power) in its third column.

## 8. Render risks

None beyond the ordinary: `\varkappa` in (IIa'), `\tfrac`.

## 9. Unreadable

Nothing left unreadable. Worn places: see notes.

## 10–11. Looks wrong / judgments

See notes.md.
