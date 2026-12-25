# Manifest: aschkinass-1905, Die Wärmestrahlung der Metalle

Printed pages 960–976, PDF 184–200. Begins under the heading on p. 960 (the page has nothing of
the preceding entry); ends with "(Eingegangen 20. Juli 1905.)" on p. 976 (PDF 200), before Warburg's
article, which begins on p. 977.

## 1. Front matter

- Heading (p. 960): "7. *Die Wärmestrahlung der Metalle;* / *von E. Aschkinass.*" → `title`
  "Die Wärmestrahlung der Metalle", `author` "E. Aschkinass". Number 7 in the `Original` comment.
- No abstract, keywords, date line other than the closing "Charlottenburg, Physik. Inst. d. Techn.
  Hochschule, Juli 1905." and "(Eingegangen 20. Juli 1905.)" on p. 976, kept as closing paragraphs
  (as Einstein's entry does).

## 2. Divisions

None: the article is continuous prose, no sections. The root `chapter` holds paragraphs, two
tables and one figure directly.

## 3. Numbered items

Equations (1)–(21), one run, each the next number, so each is an `mrow` with `number="yes"` and
`xml:id` `aschkinass-1905-eq-N`.

| printed | PDF page | id |
|---|---|---|
| (1)–(4) | 184 | eq-1 … eq-4 |
| (5) | 185 | eq-5 |
| (6)–(8) | 186 | eq-6 … eq-8 |
| (9) | 187 | eq-9 |
| (10) | 188 | eq-10 |
| (11) | 191 | eq-11 |
| (12)–(14) | 192 | eq-12 … eq-14 |
| (15)–(17) | 193 | eq-15 … eq-17 |
| (18), (19) | 194 | eq-18, eq-19 |
| (20), (21) | 200 | eq-20, eq-21 |

Unnumbered displays: PDF 186 (4), 187 (5), 188 (7), 189 (1), 194 (1), 195 (3), 198 (1), 199 (2).
Displays inside footnotes (PDF 189, 190 ×2, 191, 199): inline `m`, since `fn` allows no `md`.

Tables (unnumbered, uncaptioned): PDF 190 (inside footnote 1 of p. 966: Silber/Platin/Stahl/
Manganin, berechnet/beobachtet), PDF 195 (T₂, ε/σ beob., ε/σ ber.).

Figure (unnumbered, uncaptioned): PDF 197, `aschkinass-1905-fig-platinum`, asset
`aschkinass-1905-figure-1`.

Footnotes: 19, ids `aschkinass-1905-fn-*`, printed numbers restarting on each page kept in
`Original` comments.

## 4. Numbering

Journal numbering (`porism.numbering="article"`): equations numbered 1–21 by PreTeXt match the print.

## 5. Macros and notation

No new macros. Decimal comma written `{,}` in mathematics (`0{,}365`). The multiplication point
printed on the line ("c₁ . 0,365") is written `\cdot`. Short radicals cover the one symbol after
them (`\sqrt{w}`, `\sqrt{\lambda}`, `\sqrt{w_0}`); ε is `\varepsilon` (conventions).

## 6. Bibliography

No reference list; citations are footnotes, journal and book titles in `pubtitle`.

## 7. Figures

One graph on PDF 197 (energy distribution of platinum, 802°–1845°), cropped with
`./scan crop 197 134 144 150 266 1`.

## 8. Render risks

- `\text{—}` (em dash) at the end of display (17).
- μ in prose (the main.ptx preamble maps it for LaTeX).

## 9. Unreadable

Nothing unreadable. Worn old-style figures: "p. 888" (PDF 190), "p. 311" (PDF 198).

## 10. What looks wrong in the original (kept as printed)

- (16), PDF 193: the middle member is 1/(2940⁵(e^{4,9651} − 1)) T⁵, without c₁, though the
  right member has c₁ · 3,196 · 10⁻²⁰ T⁵ (the number is right: 1/(2940⁵(e^{4,9651}−1)) = 3,196·10⁻²⁰).
- Footnote, PDF 190: "100 − R = 0,365/√λ · √w", where equation (6) has 36,5.
- "100 − R/100" (PDF 198) and "ε/T₂⁴ − T₁⁴" (PDF 194) printed without brackets.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1905).
