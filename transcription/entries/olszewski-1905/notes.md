# Notes: olszewski-1905

K. Olszewski, *Ein Beitrag zur Bestimmung des kritischen Punktes des Wasserstoffs*,
printed pages 986–993, PDF 210–217. File: `source/entries/olszewski-1905.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext 210 217`) beside each page image; manifest in
  `manifest.md`.
- Pass 2: transcribed the whole entry, from the heading on PDF 210 to
  "(Eingegangen 2. August 1905.)" on PDF 217. Prose from the OCR checked line by line
  against 300-dpi zooms; every number, temperature and footnote reference read on a zoom
  (600 dpi where a digit was in doubt). Page comments for 986–993.
- Pass 3: `./scan validate` is clean, and every reference has its target. HTML and PDF
  were not built (left to the worker and reviewer).

Contents: an `introduction` (the opening text, 986–988), two `section`s for the two
unnumbered headings, a titled `paragraphs` for the italic run-in *Anmerkung.*, two closing
paragraphs (place, date received). Four bare `tabular`s, 15 `fn`, 1 `tn`. There are no
displayed formulas on these pages (0 displays on every page; the file has 0 `md`) and no
figures. No macros were added to `main.ptx`.

## Settled readings (checked on zooms)

- PDF 210, fn 2: "Wied. Ann. 56. p. 133." (OCR "138"); the period after the second "p"
  (before 202) is faint, kept as "p." with a comment.
- PDF 211, fn 2: "Ann. Chim. Phys. 23. p. 423. 1901." (OCR "28", "428"; the 3 of this face
  has a flat top, as in "23.").
- PDF 212: the 1895 table reads Siedetemperatur −243,5° (agrees with the 9° difference
  from −252,5° stated on PDF 213).
- PDF 213: "Siedetemperatur" — the u is broken and looks like v; written u, with a comment.
  fn 3 ends "Ann. d. Phys." with a period.
- PDF 214: calibration table values 100, 80, 52,3, 45,3, 35,9 Ohm (OCR "4,3" for 45,3).
- PDF 215: "Meniskus des" (a hyphen-like speck after Meniskus), "Diese" (speck over e).
- PDF 216: "Metallmanometers." ends with a period (OCR comma); "gefundenen" with a speck.
- PDF 217: Wróblewski column "ber. 1888" (OCR "1838"); −240,4° and −240,8° with commas.
- Wróblewski is printed with ó (acute) everywhere in this article, in the German text as
  in the French quotation (OCR "Wröblewski").

## Looks wrong in the original (kept as printed)

- PDF 210: "pressien critiques" in the French quotation (for "pression"); "detente" with no
  accent (beside "méthode", "été", "dès" accented); "appeller" as printed.
- PDF 211, fn 3: "M. W. Trawers" (the text spells Travers).
- PDF 214: "diesem Widertande" (for "Widerstande"); "mit Hife" (for "Hilfe").
- PDF 210: "Litteraturangabe" and, on PDF 211, "Literatur": both as printed.

## Judgments for the reviewer

1. **Negative temperatures** ("— 223°") are written `<m>-\,223^{\circ}</m>`, decimals with
   `{,}`; values without a degree sign (calibration table, "−208,5 bis") as `<m>-\,208{,}5</m>`.
   Positive ones stay in prose with `<degree/>` (29,5°, 0°, 9°), as forch-1905 does. The
   page prints some negatives with a space after the dash and some without (table on
   PDF 212, "−242°" on PDF 216); all are written alike. (Conventions to add.)
2. **Headings**: the two unnumbered bold headings (PDF 212, 215) are `section`s; PreTeXt
   numbers them 9.1 and 9.2, which the original does not print. Nothing refers to them.
3. **Anmerkung** (PDF 217): italic run-in head, made a `paragraphs` titled "Anmerkung"
   (PreTeXt sets the title bold, not italic). A `remark` would print "Bemerkung".
4. **Footnote in a table** (PDF 214, fn 1 on the last row of the calibration table): PreTeXt
   allows no `fn` in a `tabular`, so it is a `tn`; it will be lettered and set below the
   table instead of numbered at the page foot.
5. **French quotation** (PDF 210): set in italic on the page; written `<q><em>…</em></q>`.
   The page uses double low-high marks „ “ for both the outer and the inner quotation
   ("méthode de la detente"); both are `<q>`, so the build may set the inner one as single
   quotes.
6. Journal titles printed in quotation marks (the source line "„Bulletin International …“"
   and Mathias' "„Le point critique des corps purs“") are `<q><pubtitle>…</pubtitle></q>`.
7. **Ditto marks** („) under "Ohm" and "Atm." in the tables are kept as the character „,
   as greinacher-1905 does.
8. **Meniskus table** (PDF 215): a brace joins both labels to "des Meniskus", printed once
   between the rows; written in the first row's middle cell, the second left empty.
9. "nicht gleich kamen" (PDF 213, line 1): printed as two words, line-broken without hyphen;
   kept as two words.
10. Letter-spaced names (Dewar, Mathias, Cailletet, Wróblewski, Travers, Jaquerod,
    Witkowski, Natanson, Zakrzewski, Krakau, ...) are plain text; italic *Druckes*,
    *Temperatur* (PDF 216) are `<em>`.
11. The source line "(Aus dem … Juli 1905.)" is a paragraph at the start of the
    `introduction` (a chapter has no subtitle), as himstedt-1905 does.

## Unreadable

Nothing.

## References

No references to other entries and no page references within the book. "die eingangs
angeführten Arbeiten" refers to the footnotes of PDF 210 in words only; "Abhandlung
p. 1356" is a page of Wróblewski's paper, outside the book.

## Renumbered divisions

None (the two sections carry no printed label).

## Conventions to add

- Negative temperatures and other signed numbers in prose: `<m>-\,223^{\circ}</m>`,
  `<m>-\,208{,}5</m>`; positive temperatures `29,5<degree/>` in text.
- A footnote anchored in a table becomes a `tn` (schema forbids `fn` in `tabular`).
