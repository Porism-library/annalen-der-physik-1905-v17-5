# Notes: reiger-1905

R. Reiger, "Lichtelektrische Zerstreuung an Isolatoren bei Atmosphärendruck", printed pages
935–946, PDF 159–170. File: `source/entries/reiger-1905.ptx`.

## What was done

- Pass 1: manifest (`manifest.md`), from the OCR text (`./scan pagetext 159 170`) and the page
  images, with line positions from `./scan lines`.
- Pass 2: every paragraph checked against a 300-dpi zoom of the page; every table read
  at 600 dpi, and each doubtful 3 / 8 at 1200 dpi. Prose from the OCR, corrected where the
  image differs ("Zerstreuuny" → Zerstreuung, "gesetst" → gesetzt, "lsolatoren" → Isolatoren,
  "verschieden" → verschiedene at a line end, "luft." → luft-, "Kreusier" → Kreusler, and the
  OCR's 3/8 slips in the footnotes: Wied. Ann. 33, p. 398, p. 433, 1903, p. 359, p. 273).
- Figures: Fig. 1 (PDF 160) and Fig. 2 (PDF 167) cropped (`assets/reiger-1905-figure-1`, `-2`),
  with `description`s; no caption is printed, so `<caption/>`.
- Pass 3: `./scan validate`: clean, every reference has its target.

## Structure

- Introduction (two paragraphs before a), and the line under the byline,
  "(Auszug aus einem Kapitel meiner Erlanger Habilitationsschrift.¹)", as a paragraph, as in
  kahlbaum-1905 and himstedt-1905).
- Six sections a)–f), `reiger-1905-sec-a` … `-sec-f`.
- Six tables `reiger-1905-tab-1` … `-tab-6` (printed "Tabelle 1." … "Tabelle 6.", no captions:
  `<title/>`); two figures `reiger-1905-fig-1`, `-fig-2`. Figures and tables are numbered
  apart, so PreTeXt's numbers agree with the printed ones.
- Two unnumbered displays: PDF 161 (i = C dV/dt) and PDF 168 (e = E − iw.). Counted: one on
  each page, as in the file.
- 22 footnotes, ids `reiger-1905-fn-PAGE-N` (printed page, printed number).
- The run-in "1." (PDF 165) and "2." (PDF 166) of section d) are italic statements, kept as the
  first words of their paragraphs.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| a) Versuchsanordnung | Section 1 | reiger-1905-sec-a |
| b) Die wirksamen Strahlen | Section 2 | reiger-1905-sec-b |
| c) Unipolarität der Wirkung | Section 3 | reiger-1905-sec-c |
| d) Lichtelektrische Zerstreuung an Glasplatten | Section 4 | reiger-1905-sec-d |
| e) Darf das Potential … gesetzt werden? | Section 5 | reiger-1905-sec-e |
| f) Lichtelektrische Zerstreuung an verschiedenen Isolatoren | Section 6 | reiger-1905-sec-f |

No text in the book refers to these sections by letter.

## Questions for the reviewer (readings that change a number)

3 and 8 are close in this face (as greinacher-1905's notes found too): the 3 is open on the
left with a ball terminal, the 8 closed with a waist. Each was read at 1200 dpi where it mattered.

1. **PDF 166, Tabelle 4, Glaspl. Nr. 9 at −2 Volt: "< 0,01*".** The last digit is broken (a short
   stem with a dot above it). Read 1; the OCR reads "+", which could be a broken 4. Marked
   `UNREADABLE` in the source.
2. **PDF 166, Tabelle 4, Glaspl. Nr. 9 at −20 Volt: "1.3".** Printed with a full point (kept); the
   last digit is less open than other 3s; 1.8 is possible. Fig. 2 is too coarse to decide.
3. **PDF 165, Tabelle 3, row 12: "18,1"** (closed digit), against row 4 "13,1" (open). The OCR
   read neither.
4. **PDF 169, Tabelle 6, Ebonit 5,07 mm: "33,5", Siegellack: "35,2".** Read as 3s (ball terminal,
   no waist, unlike the 8s of "18,8" on the next line); the OCR read "88,5" and "85,2".
5. **Exponent −13** in Tabellen 2–6 (PDF 165, 166, 169): the small 3 is cut like an 8, as the
   conventions say of small exponents. Read 13, which the text on PDF 170 prints clearly
   ("1 . 10⁻¹³ Amp.").
6. **PDF 162, Tabelle 1:** "0,03" (Glimmer), "3 Proz.", "3,07", "3,83", "3,00" read with open 3s.

## What looks wrong in the original (kept as printed)

- PDF 162, Tabelle 1, last row: "Qnarz III" for Quarz (a turned u; zoomed at 600 dpi).
- PDF 159: the footnote mark 3) is printed twice (after both mentions of G. C. Schmidt); the note
  is attached to the first, the second recorded in a comment.

## Faint or broken marks (kept at the sensible reading)

- PDF 160: "Kreusler" in the text: the l is broken and looks like an i at low magnification; its
  stem reaches the ascender line. Comment in the source.
- PDF 165, Tabelle 3, row 4: the ditto mark is broken (".,"). Comment in the source.
- PDF 163: a speck before "leuchtenden" (line 3 from the foot of the text); PDF 160 a speck over
  the l of "Isolators"; PDF 166 "beob achten" with a damaged a. Not transcribed.

## Judgments

- Lettered sections a)–f) are `section`s titled with their headings, the letter in the
  `Original` comment. Title of e) keeps its question mark.
- Fig. 2 is set inside the paragraph "Die Kurven zeigen … Strömung³) dar"; placed after it.
- Tabelle 4: the three group heads ("Glaspl. Nr. 9 J = 4,2." …), printed above the top rule,
  are a first head row with `colspan="2"`. Tabelle 2 and 5: a head that spans two head rows
  on the page is split over the two rows ("Pot. der Glasplatte" / "(Volt)"), since PreTeXt
  has no row span.
- Leader dots in the first column of Tabellen 1, 3 and 6 kept (as greinacher-1905 does); ditto
  marks typed „ (as greinacher-1905).
- "¹/₂ mm" (PDF 168) written `\tfrac{1}{2}`.
- Ranges "1,9—2,5" (Tabelle 1) and "12—13 cm" (PDF 166) written with `<ndash/>`.
- Italic letters of the apparatus (a, b, A, B, G, C, L, qq, q'q', ww, WW, w'w', mm, r, d, J, V,
  V₁, V₂, E, e, i, w) are mathematics.
- Italic sentences that carry a footnote mark (PDF 164, 170): the `em` is closed before the `fn`
  and reopened after it, so the comma or space between is upright.
- The footnotes "l. c. p. 7", "l. c. p. 15", "l. c. p. 17", "l. c. p. 120 ff." (PDF 162, 169, 170)
  most likely cite the Habilitationsschrift of footnote 1 (PDF 159), which is outside the book;
  plain text, no XREF.
- Letter-spaced names (Schmidt, Wiedemann, Ebert, Kreusler, Hallwachs, Heräus, Lecherschen,
  Baker, Warburg, Ihmori, Elster, Geitel, Lenard, Schweidler, Townsend, Stark, Ohmsche, Erlangen)
  are plain text, as in the other entries.
- Bold volume numbers in the footnotes are plain, as in the other entries.

## Conventions to add

- A fraction printed with a slash in small figures in the text (¹/₂) is `\tfrac{1}{2}`.
- A range printed with a dash between numbers (12—13) is `<ndash/>`.
