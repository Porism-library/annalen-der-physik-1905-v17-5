# Notes: olszewski-1905-2 (Weitere Versuche, das Helium zu verflüssigen)

Printed pages 994–998, PDF 218–222. The entry starts at the top of p. 994 and ends with
"(Eingegangen 2. August 1905.)" on p. 998; nothing of the neighbouring entries is on its pages.

## What was done

- Pass 1: read the five page images with the OCR text beside them; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/olszewski-1905-2.ptx`. Prose from the OCR, checked line by
  line against the page images; the source line, the French quotations, the footnotes, the
  degree figures, cm³, "(O₂ = 32)", the table and the low comma on p. 998 checked on zooms
  (300–600 dpi). Page comments at the start of each printed page; words broken at a page
  turn joined with the comment inside (`ver<!-- page 995 -->neinte`).
- Pass 3: `./scan validate` is clean, and every reference has its target.

Contents: 17 paragraphs (counting the source line, the three French quotations and the dateline), 5 footnotes, 1 table (no number, no caption), no displays, no
figures, no divisions, no macros added.

## Display count

The pages set no formula on a line of its own. The only set-off matter is the table on
PDF 222, transcribed as a `tabular`. The French quotations on PDF 218 and 219 are indented
paragraphs and are paragraphs here.

## Judgments for the reviewer

- PDF 218: the source line "(Aus dem „Bulletin International … Cracovie“. Juli 1905.)" is a
  paragraph (a chapter has no subtitle), with the journal name as `pubtitle` inside `q`,
  because the page prints the quotation marks.
- PDF 218, 219: the French quotations, printed in italic inside „ “, are
  `<q><foreign xml:lang="fr">…</foreign></q>`. `foreign` sets italic, as in madelung-1905.
  Dewar's article title is `<articletitle><foreign>…</foreign></articletitle>`, and
  `articletitle` supplies the quotation marks. Footnote 2 of p. 994 hangs after the title,
  where the page puts the mark (after the closing quotation mark).
- PDF 221: "(0₂ = 32)": the first character is cut as narrow as the digits 3 and 2, so it
  looks like the digit 0. It means oxygen and is written `\mathrm{O}_2`, with a comment.
- PDF 222: "des Heliums, wahrscheinlich": the comma sits low, with a speck under it. Kept as
  a comma, with a comment (the meaning does not change).
- PDF 222, table: ditto marks „ are typed in the cells, as in greinacher-1905. Rules
  are approximated: `major` above and below the header (the page has double rules) and
  `minor` between columns. The values check by subtraction: each Celsius value plus 273
  gives the printed absolute value.
- Letter-spaced names (Laplace, Poisson, Dewar, Dewarschen, Travers, Jaquerod, Cailletetschen,
  Ramsay, Coomaraswamy, Plückerschen, Olszewski in the French quotation, Krakau) are plain
  text, with one comment, as kahlbaum-1905 does.
- "in meiner eingangs zitierten Arbeit aus 1896" (PDF 220) refers to footnote 1 on p. 994.
  It is left as plain words, not an `xref`, because it is not a page reference or a division.
  A reviewer may want an `xref text="custom"` to `olszewski-1905-2-fn-olszewski-1896`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 218: "une tube étroit" (French: un tube).
- PDF 218: "l'Academie" without accent in the source line.
- PDF 219: "que hydrogène" (no article), "de refraction" (no accent).
- PDF 220: "Die … Röhre hatte in seinem unteren Teile" (seinem, not ihrem); comment in the source.
- PDF 221: "außer des charakteristischen Stickstoffspektrums" (genitive after außer).
- PDF 221: "nämlich das das Helium abschließende Quecksilber" is correct German (not a doubled word).

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- **Negative temperatures**: a temperature with a minus sign, and an equality such as
  "−259° = 14° abs.", is mathematics: `<m>-259^{\circ} = 14^{\circ}</m> abs.`. A positive degree
  figure in prose keeps `<degree/>` (`20,5<degree/>`), as aschkinass-1905 does.
- **Units with an exponent**: cm³ is `<m>\mathrm{cm}^3</m>`. The Unicode ³ is not used, so the PDF font cannot lose it.
- **Chemical formulas** in the text (O₂): `<m>\mathrm{O}_2</m>`.
- **French quotations** in italic: `<q><foreign xml:lang="fr">…</foreign></q>`.
