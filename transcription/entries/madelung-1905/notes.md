# Notes: madelung-1905

E. Madelung, "Über Magnetisierung durch schnellverlaufende Ströme und die Wirkungsweise des
Rutherford-Marconischen Magnetdetektors", pp. 861–890 (PDF 85–114).

## What was done

- Pass 1: read the OCR of PDF 85–114 and every page image; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/madelung-1905.ptx`. The prose comes from the OCR, checked
  against the page images. The mathematics, the footnote numbers and every doubtful word
  were read from zooms (300–600 dpi). The entry runs from the heading on PDF 85 to
  "(Eingegangen 2. August 1905)." on PDF 114. Einstein's article begins on the next page.
- Figures 1–23 cropped with `./scan crop` into `assets/madelung-1905-figure-1` … `-23`
  (labels "Fig. n." left out of the crops), each in a `figure` with an empty `caption`
  (the original prints only the label) and a `description`. Widths are the crop's share of
  the text block (about 283 pt).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count: PDF 102 has 5 displays, PDF 103 has 3 and PDF 112 has 4. The file has the
  same numbers. No other page has a display.

## Structure

- Articles 1.–13. are `section`s with `<title/>` (`madelung-1905-sec-1` … `-13`). Article 10
  has an `introduction` and four titled `subsection`s, printed as 1.–4. with italic
  run-in titles (`madelung-1905-sec-10-1` … `-10-4`). The build numbers them 10.1–10.4. The
  printed label is in each one's `Original` comment.
- The italic Sätze I., II., III. (PDF 90) are `theorem`s with the titles I, II, III. They
  have no heading in the original.
- Equations (1)–(4) (PDF 102–103) are `number="yes"`, since they are the article's own run.
- The title's footnote 1) ("Auszug aus der Göttinger Dissertation.") hangs on the first
  word of § 1, because PreTeXt allows no footnote in a title.
- The four circuits in 11 (PDF 111) are an `ol` with marker "1.". Fig. 22, which the page
  sets in the middle of item 2, follows the list.

## Renumbered divisions

None. The build's section numbers 1–13 match the print. The subsections of 10 print as
10.1–10.4 where the page has 1.–4.; no reference anywhere points to them.

## Looks wrong in the original (kept as printed, each zoomed)

- PDF 87, footnote 6: "Wilsou" (the text prints "Wilson"). Seen at 600 dpi.
- PDF 87, footnote 2 has "L. Hönig", but the text on PDF 88 has "Warburg und König". Both
  are kept.
- PDF 91: "*c* und *a* wirken gleichsinnig", where the pair *c*, *d* seems meant.
- PDF 98: "von der 5 mm starken Sorte", but Fig. 11's curves are labelled 1,5, 0,7, 0,16.
- PDF 103: the first line of the two-line display ends "+ d(μℌ_w)/dt" with no factor *a*,
  although the derivation above gives a·d(μℌ_w)/dt.
- PDF 103: "ℑ = (ℌ + ℌ_w)." with no function sign before the bracket.
- PDF 107, footnote 1: "W. Wien, l. c." The earlier citation (PDF 87, footnote 5) is by M. Wien.
- PDF 108, footnote 1: "R. Rutherford, l. c." (elsewhere "E. Rutherford").
- PDF 110: "In Fig. 22 sind drei Fälle gezeichnet". The figure meant is Fig. 21; Fig. 22 is
  the circuit of 11. **Judgment:** kept as plain text without an `xref`, with a comment,
  so that the link does not go to the wrong figure. A reviewer may prefer an `xref` to
  `madelung-1905-fig-21` with the printed text "Fig. 22".
- PDF 110, footnote 1: "Vgl. unter 13." (the digit is open like a 3), but the
  magnetometric observations are in 11–12. Linked to § 13 as printed.
- PDF 112: "β = ¼ · w/L"; "L = w²c/2" (from w = 2√(L/C) one would get w²C/4). In the
  same lines the radical has capital *C* and the fraction lowercase *c*, as printed.
- PDF 112: "t/i = i_max. = √(C.L)", set on the line with the slash. The time at which
  *i* reaches its maximum seems meant (t_{i=i_max}).
- PDF 113: "Bei höheren wäre …", with no noun after "höheren".
- PDF 86 footnote 2 / PDF 85 footnote 2: "Phil. Trans. 89." (the volume is 189) is kept as
  printed.
- PDF 85 and elsewhere: "Flemming" for Fleming; PDF 91 "Angström" without the ring, once,
  beside "Ångströmschen". Both are kept.
- PDF 92: "CaWoO₄", kept.

## Faint or broken marks (sensible reading, with a comment)

- PDF 89: "eindeutig". The worn u looks like an n.
- PDF 101: "auch". The u is broken ("ar.ch").
- PDF 109: "DieRutherfordscheMethode," is printed without spaces in a narrow line beside
  Fig. 18. The spaces are restored.
- PDF 112: the exponent of L in √(¼ w²/L² − 1/cL) is cut like a 3. It is read as 2, per the
  conventions' rule on small 2/3.

## Judgments a reviewer should check

1. **Bar over curve letters** (PDF 89–91, 105). A curve defined by a reversal point is
   written with a short stroke over its letter. On the 150-dpi scan the stroke is too
   small to tell a macron from a breve. It is set as `\bar{A}` etc. (PDF 89 text and Fig. 1
   labels).
2. **Ē / F̄ against E / F** (PDF 91, 105). In this italic type the plain E carries a heavy
   top stroke that looks exactly like a bar (compare "E = Spannung", PDF 112). So for E
   and F the bar is set by the sense: a bar where the text names a curve ("Kurve Ē",
   "z. B. Ē und F̄", "der Kurven C̄ und F̄") and none for a point ("von E aus",
   "Punkt F", "wenn F und E die gleiche Ordinate besitzen"). For A–D the bar can be seen
   and was read from the zooms. A sharper scan would settle E and F.
3. **α on PDF 107** ("im Punkte α", and the same letter in Fig. 16): the glyph is open with
   a tail, unlike the closed italic *a* of "Kurve *a*" (PDF 104). It is set as `\alpha`.
4. **J on PDF 103 and 107** ("Da J sehr groß …", "Maximalwerte von J"): italic Latin J,
   not the Fraktur ℑ used elsewhere. It is kept as Latin J, as printed.
5. **Bold words** "Vergrößerung", "Konstanz" (PDF 87) and "Verkleinerung" (PDF 88) are set
   as `<alert>`. The "Für" before "Vergrößerung" is also heavily inked but seems to be ink.
6. **Multiplication dots** printed on the baseline (a . μ . ℌ_w) are written `\,.\,`,
   as greinacher-1905 does. One centred dot on PDF 102 is `\cdot`.
7. "(Vgl. p. 862.)" (PDF 108) links to the paragraph on p. 862 about Rutherford's method
   (`madelung-1905-p-rutherford`). "(p. 881)" (PDF 109) links to Fig. 14, which stands on
   that page.
8. "im vorstehenden Abschnitte" (PDF 101) is an `xref` to § 7 around the printed words,
   following the conventions' rule on references in words.
9. Letter-spaced names (Marconi, Rutherford, Flemming, Bjerknes, Joubert, Braun, Varley,
   Angström, Corbino, Ewing, Joule, Wien, Dina, Maurain, Maxwell, Kohlrausch, Simon, Göttingen,
   and the authors in the footnotes) are plain text, following the other entries.
10. The French quotation (PDF 110) is in `<foreign xml:lang="fr">`, with its italic phrase
    as `<em>`. It has no quotation marks on the page.

## Conventions to add

- Madelung's curve notation: a letter with a bar names the curve that starts at that
  reversal point. Write it `\bar{A}`. In the italic E and F the bar cannot be seen apart
  from the letter, so it is set by sense.
- Bold words in the text (as against letter-spaced ones) are `<alert>`.
- Figure crops leave out the printed label "Fig. n.", and an uncaptioned figure has an
  empty `<caption/>`. This is what greinacher-1905 does already.

## Unreadable

None.
