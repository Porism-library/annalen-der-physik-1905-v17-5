# Notes: aschkinass-1905, Die Wärmestrahlung der Metalle (pp. 960–976, PDF 184–200)

## What was done

- Pass 1: read every page image of PDF 184–200 next to `./scan pagetext`; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/aschkinass-1905.ptx`. Prose from the OCR checked against the page images.
  Every display read from 300-dpi zooms (600 dpi where it was dense: PDF 187, last integral; PDF 193, (16)).
  The constants were checked by recomputing them, which supported the readings: (9)→(13), (10)→(14),
  (12)'s 0,0221 = 0,365/√273, (16), (17), (18) 2396, (19) 2895, 8810 = 2895/√0,108, Γ(4,5) and Z = 12,2680,
  and the ε/σ ber. column on PDF 195. No digit was changed because of these checks.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Figure: cropped with `./scan crop 197 134 144 150 266 1` → `assets/aschkinass-1905-figure-1.{pdf,svg}`.
  I did not view the crop itself. **The reviewer should check its edges** (the box was read off the
  150-dpi page image: x 280–590 px, y 300–855 px).
- No macros added to `main.ptx`.

## Counts

- 21 numbered displays, (1)–(21), `number="yes"`, ids `aschkinass-1905-eq-1` … `-eq-21`. There are also
  24 unnumbered displays in the text. I counted them page by page against the scan: 184: 4, 185: 1,
  186: 7, 187: 6, 188: 8, 189: 1, 191: 1, 192: 3, 193: 3, 194: 3, 195: 3, 198: 1, 199: 2, 200: 2.
- 5 displays printed inside footnotes (PDF 189, 190 ×2, 191, 199) are inline `<m>`, each with a comment:
  PreTeXt's schema allows no `md` in `fn` (I tried it, and validation rejected it).
- 19 footnotes, 2 tables, 1 figure.

## Judgments for the reviewer

1. **The long footnote on p. 966–967 (PDF 190–191)** holds two displays, a table and a third display.
   `fn` can hold neither a display nor a table. The formulas are inline `m`. The table
   (Silber / Platin / Stahl / Manganin; berechnet / beobachtet) is a `tabular` placed after the main-text
   paragraph that ends "… bei 0° C. verstanden wird." (PDF 191). Comments in the note and before the table
   say where the page prints the table. Inside the note, a comment marks where its text continues at the
   foot of p. 967.
2. **Figure placement** (PDF 197): the graph is set beside the text of p. 973. It is placed after the
   paragraph that ends "… durch Kreuze markiert." (p. 974), the paragraph that cites it as "in der Figur".
   That citation is an `xref` with `text="custom"`. The figure has no printed number or caption, so its
   `caption` is empty and a comment says so. The PDF will probably still print "Figure 1".
3. **Letter-spaced names** (Planck, Stefan-Boltzmann, Kirchhoff, Lummer, Kurlbaum, Pringsheim, Hagen,
   Rubens, Drude, Maxwell, Ohm, Wien, Euler, Holborn, Wiedeburg, Zeeman, Königsberger, Henning,
   Charlottenburg) are plain text, as in Einstein's entry (its notes, item 10).
4. **Italics** → `em`: nicht (PDF 184), allgemein and einfache (185), Maximalenergie der sechsten and die
   Gesamtstrahlung der fünften Potenz der absoluten Temperatur (192; the "und" between them is roman,
   checked at 600 dpi), absolute (193), ausnahmslos (198), Wurzel (199, footnote).
5. **Multiplication point.** The page sets "c₁ . 0,365" and "const. . T⁵" with a point on or near the line.
   Following the standing rule "clarity over exact typography", it is written `\cdot`. Einstein's entry
   kept `.` in one display. See "Conventions to add".
6. **Short radicals** (√λ, √w, √T, √π) cover the one symbol after them. √w₀ is `\sqrt{w_0}`. In the
   footnote on PDF 190, √w₃₇₃° and √w₂₉₁° have long overlines covering the subscripted w, and are written
   that way.
7. **ε** (PDF 194–196) is `\varepsilon`, following the conventions.
8. **The exponent x^{3,5}** (PDF 187, last display, and the three Z displays on PDF 188) and **3!**
   (PDF 188): these are old-style figures, where 3 and 8 look alike. The substitution forces 3,5, since
   λ^{−5,5} dλ gives T^{4,5} x^{3,5} / c₂^{4,5}, and Γ(4) = 3!. The glyphs agree with these readings.
9. **Display (17)** ends "T⁴ —," with a dash that belongs to the sentence (the sentence continues
   "so ergeben sich" on p. 970). It is kept inside the display as `\;\text{—},`.
10. **Numbers in prose**: "14600" (PDF 184) is printed with a thin space, "14 600", and is written without it.
11. The table on PDF 190 has a double rule after its first column and single rules between the others.
    It is set with a major rule after the first column and minor rules after the others.

## Faint or worn marks (kept at their sensible reading, with comments)

- PDF 189, footnote 2: a speck after "zwischen". Read as dirt.
- PDF 197: a speck above the line after "Formel (12).". Read as dirt.
- PDF 198: a single dot over the u of "durch" ("dürch" in the OCR). It is not an umlaut, so the word is
  written "durch".
- PDF 198: "Deutlich." at a line end is the hyphen of "Deutlich-keit". Written "Deutlichkeit".
- PDF 190, last line: "p. 888." The last digit could also be read as 3. Hagen and Rubens' paper begins on
  p. 873 of volume 11, so either page is possible. Written 888, as the page reads best.
- PDF 198, footnote 3: "p. 311" (OCR "811"). The first digit has the same old-style shape as the 3 of
  "p. 314" in footnote 1, so it is written 311.

## What looks wrong in the original (kept as printed)

- PDF 193, equation (16): the middle member has 1 in its numerator where c₁ belongs. The right member
  has c₁, and its number 3,196 · 10⁻²⁰ is the value of the middle member without c₁. Confirmed at 600 dpi.
- PDF 190, footnote: "100 − R = 0,365/√λ · √w", where equation (6) has 36,5. Confirmed on the zoom.
- PDF 198 "100 − R/100" and PDF 194 "ε/T₂⁴ − T₁⁴" are printed without brackets. Kept as printed.

## OCR errors corrected (the page prints the right word)

Teinperaturgrenzen, Tiemperaturgrenze (PDF 193), Ten-peratur (198), oflenbar (195), Platine (199),
Energiemasimum (190), swischen (191), the garbled "Dulolane der Bezieh g" (191: "schlechtesten der
Beziehung"), 1,45 (189: "1,4 μ"), and the many formula misreadings.

## Words joined at page turns

unter<!-- -->halb (967/968), über<!-- -->einstimmen (970/971), Beob<!-- -->achtungen (973/974),
pro<!-- -->portional (974/975). Each has the page comment inside the word.

## Renumbered divisions

None. The entry has no divisions.

## References to other entries

None. All the citations are to the outside literature.

## Conventions to add

- **Decimal comma in mathematics**: write `0{,}365`, so that TeX does not add space after the comma.
  In prose the comma stays plain ("0,91").
- **Multiplication point printed on the line** (c₁ . 0,365, const. . T⁵): write `\cdot`.
- **Degrees in prose**: `<degree/>` (PreTeXt's validation warns about the bare U+00B0). In mathematics,
  `^\circ`.
- **Displays in footnotes**: PreTeXt allows no `md` in `fn`, so such formulas are inline `m` with a
  comment. A table printed inside a footnote goes after the paragraph that carries the note, with a comment.
- **Uncaptioned, unnumbered figure**: `<caption/>` plus a comment.
