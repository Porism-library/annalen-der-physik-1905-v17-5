# Notes: warburg-1905

Entry 8, E. Warburg, "Über die Reflexion der Kathodenstrahlen an dünnen Metallblättchen. Nach
Versuchen von S. Williams mitgeteilt", printed pp. 977–985, PDF 201–209.

## What was done

- Pass 1: read every page image with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against 300-dpi zooms; all mathematics,
  subscripts, table numbers and captions read from zooms (600–1200 dpi for doubtful digits).
  Eight sections (§ 1–§ 8, empty titles), 3 numbered and 3 unnumbered displays, 8 footnotes,
  11 figures (Fig. 1, Fig. 2, Kurve 1–9), 1 table in § 5 and the sideways table of p. 984 as
  three tabulars.
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count: p. 980 (PDF 204): 3 printed, 3 in the file; p. 981 (PDF 205): 3 printed
  ((3), the k display, the J display), 3 in the file. No other page has displays.

## Structure and markup judgments (for the reviewer)

1. **Title and byline** (PDF 201): the heading runs on "… mitgeteilt von E. Warburg."; the
   title is kept as in the placeholder, the byline is `<author>E. Warburg</author>`. S. Williams
   stays in the title, as printed ("Nach Versuchen von S. Williams mitgeteilt"); the running
   head names both men.
2. **"(Der Berl. Akad. vorgelegt am 27. April 1905.)"** is a paragraph in an `introduction`
   (sections follow, so a bare `p` is not allowed in the chapter).
3. **Fig. 1** (PDF 202) is cropped with its printed key (two columns of "B = Kasten." …); the key
   is also transcribed word for word in the description. It is placed after the paragraph it
   interrupts (page 978, between "die gleiche" and "Intensität"). Fig. 2 (PDF 203) likewise
   after its paragraph.
4. **Kurven**: each Kurve is a `figure`, caption = printed caption without "Kurve N." (kept in
   the Original comment). PreTeXt numbers the 11 figures 1–11; every reference ("Fig. 1",
   "Fig. 2", "Kurve 1", "Kurven 2–9", "Kurve 2" … in the table) is an `xref text="custom"` with
   the printed words. "Kurven 2—9" (PDF 206) is printed with a long dash; set as `ndash` in a
   range xref (`first`/`last`).
5. **Sideways table** (PDF 208): three blocks side by side in print (Blättchendicke 0,53 μ;
   1,9 μ; 2,44 μ). Transcribed as three tabulars in that order, each with its group headings
   ("V₁ = 11000, r = 0,99. Kurve 2.") as full-width rows. The Bezirk column is printed only in
   the first block; the rows of the others are level with it (said in a comment). Column heads
   as printed: "z cm" in the first block, "z" in the others. Empty cells are blank in print
   (k for Bezirk 1); dashes are printed dashes.
6. **§ 5 table** (PDF 205): the brace over rows F(V), H_I with "daraus" and the k values beside
   it is rendered as tabular, then "daraus" and a two-line display (comment says so).
7. **"(§ 4)"** (PDF 205) stands inside the display; it is `(\S\ 4)` in the math and cannot be an
   xref; a comment names `warburg-1905-sec-4`.
8. **§ 8 conclusions** "1." and "2." are an `ol marker="1."` in the paragraph that introduces
   them; "Diese Ergebnisse …" follows as its own paragraph.
9. **"l. c."** (PDF 209, twice): left as text with a comment that it probably means Warburg's
   paper of footnote 1, p. 977.
10. **Received date** "(Eingegangen 28. Juli 1905.)" is the last paragraph of § 8, as in other
    entries.

## Readings settled on the image

- Equation (2) (PDF 204): `k_{m1}` — the subscript is m followed by a small 1 set slightly
  apart (zoomed at 900 dpi); it matches k₂₁, k₃₁ in (3) and k_{m1} in the table heads. No
  punctuation after it.
- Equation (3) (PDF 205): k₂₁, k₃₁. The small subscript 2 and 3 are cut alike in this scan
  (conventions); read by the pairing with n₂, n₃ and § 5's k₂₁, k₃₁.
- "gleich 25/45 = 0,56" (PDF 205): the second digit of the numerator is worn (5 or 6 on the
  image); read 25, which is what gives 0,56. Faint mark, comment in the file.
- "b₁ und b₂" (PDF 203): arabic subscripts, confirmed at 600 dpi, though b_I, b_II follow two
  lines later and in the key. Kept as printed (comment).
- Fig. 1 key prints "Galvameter" (600 dpi): kept, in the description.
- μ after the thicknesses (survey left it unzoomed): it is Greek μ (PDF 203, 206, 207, 209).
- "noch• die" (PDF 209): a speck, not a mark; left out (comment).
- Roman subscripts I, II on K, r, s, f, b, C, J, H, i: upright `\mathrm{I}`, `\mathrm{II}`;
  spectrum regions I₁, II₁ etc.: `\mathrm{I}_1`.

## Doubtful digits in the sideways table (PDF 208) — reviewer please check

The type is small and worn and 3 and 8 are hard to tell apart; each was zoomed at 1200 dpi and
compared with a sure 3 and a sure 8 in the same column.

| place | read | other reading | evidence |
|---|---|---|---|
| block heading, first block | Blättchendicke 0,53 μ | 0,58 | last digit worn; 0,53 in § 3, § 8 and captions of Kurven 2–5 |
| Kurve 2, Bezirk 3, z | 3,3 | 3,8 (OCR) | second digit open like the first 3; series 2,3 / 2,8 / 3,3 |
| Kurve 2, Bezirk 3, V | 5350 | 5850 (OCR) | second digit open on one side (3) |
| Kurve 3, Bezirk 3, V | 7850 | 7350 | second digit closed (8) |
| Kurve 3, Bezirk 3, k | 0,188 | 0,183 | both last digits closed (8); OCR also 0,188 |
| Kurve 4, Bezirk 2, k | 0,831 | 0,331 | first digit after the comma closed (8); OCR missed the number |
| Kurve 6, Bezirk 3, z | 3,1 | 8,1 (OCR) | first digit open (3) |

r values read on zooms (OCR differed): Kurve 7 r = 0,77 (OCR 0,71), Kurve 8 r = 0,65 (OCR 0,85),
Kurve 9 r = 0,91 (OCR 0,9), Kurve 5 r = 0,30.

## What looks wrong in the original (kept as printed)

- PDF 205, § 5: 0,518 + 0,616·0,518 + 0,787·0,237 = 1,024, but the page prints 1,006 (and
  1,006/1,728 = 0,58 as printed). Also k₂₁ = 0,178/0,601 · 182,6/110,1 = 0,491, printed 0,518
  (k₃₁ = 0,237 checks). Digits read at 375–600 dpi.
- PDF 207 vs PDF 208/209: caption of Kurve 8 "Entladungspotential 21800 Volt.
  Blättchendicke = 2,55 μ." and of Kurve 9 "… 27800 Volt. Blättchendicke = 2,55 μ."; the table
  on p. 984 has Kurve 8 as V₁ = 27800, r = 0,65 under Blättchendicke 1,9 μ and Kurve 9 under
  2,44 μ, and § 8 speaks of 2,44 μ. Kurve 6 and 7 captions say 1,90 μ, the table 1,9 μ.
- PDF 202: "Galvameter" in the key of Fig. 1.
- PDF 203: b₁, b₂ beside b_I, b_II (see above).

## Figures

Crops (points, `./scan crop`): figure-1 Fig. 1 with key (PDF 202), figure-2 Fig. 2 (PDF 203),
figure-3…6 Kurve 1–4 (PDF 206), figure-7…11 Kurve 5–9 (PDF 207). Each crop checked by eye; Kurve
crops include the axis numbers and leave out the caption. Values given in the descriptions are
read off the grid and approximate.

## Renumbered divisions

None (§ 1–§ 8 become sections 1–8).

## Conventions to add

- Multiplication dot printed low (n₂ . k₂₁, 0,616 . 0,518) is written `\cdot`, like the centred
  dot. (Greinacher's entry wrote `\,.\,`; the book should pick one.)
- Roman-numeral subscripts (K_I, r_II) are upright: `K_{\mathrm{I}}`.
- A range of figures printed with a long dash ("Kurven 2—9") is an xref with first/last and
  `ndash`.
- A table set sideways with blocks side by side may be split into one tabular per block, with a
  comment on how the rows align.
