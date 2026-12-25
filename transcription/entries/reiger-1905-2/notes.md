# Notes: reiger-1905-2

R. Reiger, "Über das Verhältnis ε/μ bei Kathodenstrahlen verschiedenen Ursprunges",
printed pages 947–959, PDF 171–183. The entry begins at its heading on PDF 171 (the page
holds nothing of the previous article) and ends with "(Eingegangen 3. Juli 1905.)" on PDF 183,
the rest of which is blank; the next article begins on PDF 184.

## What was done

- Pass 1: OCR text of PDF 171–183 read beside every page image; manifest written.
- Pass 2: prose from the OCR checked line by line against the page images; every display,
  every table and the footnotes zoomed (300–1000 dpi). Figures cropped with `./scan crop`
  (`assets/reiger-1905-2-figure-1`, `-2`), not redrawn.
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays: 16 display lines on the pages (950: 2, 951: 4, 952: 3, 954: 2, 956: 1, 957: 2,
  958: 2), 16 `mrow`s in the file.
- Table values checked by arithmetic (they agree with their own columns): Tab. 2 H ber. =
  1,79x + 2,65 and the differences; Tab. 4 and 5 J·r; the means Jr = 3,61 and 1,93;
  (I) from 𝔉 = 27,5 Volt/cm, aa′ = 4,9, ab = 1,6; (I)/(II) giving 1,32·10⁷; Tab. 3 consistent
  with (4a) when V is in absolute units. None of this was used to change a reading.

## Structure decisions (for the reviewer)

- Chapter title: ε/μ set as the characters ε/μ (as the placeholder had), not `<m>`, because
  a chapter title with mathematics needs a `shorttitle` (validation warning). Section titles
  use `<m>\varepsilon/\mu</m>`. PDF 171.
- Subtitle line "(Auszug aus einem Kapitel meiner Erlanger Habilitationsschrift.¹)" is the
  first paragraph of the `introduction` (a chapter takes no subtitle), with footnote 1 on it,
  as other entries of this book do. PDF 171.
- The list 1.–7. (PDF 171–172) is an `ol` with `marker="1."` inside a paragraph; item 7 runs
  onto page 948, whose page comment is inside the list.
- The italic run-in headings "Aufstellung der Gleichung für ε/μ. —" (PDF 174) and
  "Bestimmung von ε/μ. —" (PDF 177) are titled `paragraphs`; the first runs to the second,
  the second to the end of section 1. Tables 1–3 and the displays sit inside them.
- The italic "Satz" on PDF 183 ("Überall, wo in der Natur Kathodenstrahlen auftreten, …
  der Materie.") is set without a heading, introduced by "der Satz gelten:". Following the
  standing rule it is a block: `principle` (a general law, not a proved theorem), so PreTeXt
  adds a heading the original lacks. A reviewer may prefer `theorem` or plain prose.
- Equations (1), (2) on PDF 174 are one `md` with two numbered `mrow`s (printed as two
  numbered lines one after the other); likewise (1a), (2a) on PDF 175, hand-tagged.
- Tables 1–6: `table` with empty `title`, the printed "Tabelle N." kept in an `Original`
  comment; references "Tab. N" are `xref text="custom"`. Table 6's braces (PDF 182) are not
  reproduced; recorded in a comment.
- Fig. 2's crop includes the printed "Fig. 2." because it stands between the labels of the
  drawing (PDF 179).

## References

- PDF 173, footnote 1: "Ann. d. Phys. 17. p. 935. 1905" is the preceding article of this Heft
  (reiger-1905, printed 935–946): `xref ref="reiger-1905"` on "p. 935".
- "l. c." footnotes (PDF 171 fn 7 → Starke, fn 6; PDF 173 fn 1, 3; PDF 178 fn 1, 2; PDF 179
  fn 1; PDF 181 fn 2) refer to earlier-cited works outside the book (Reiger's Sitzungsberichte /
  Habilitationsschrift); left as printed.
- "im dritten Abschnitt" (PDF 172) → `xref` to section 3, custom text.
- "(Gleichung (1) und (2), p. 950)" (PDF 182) → xrefs to eq-1, eq-2, and "p. 950" as a custom
  xref to eq-1.
- "Formel (5)" (PDF 176) has no target: kept as printed, with a comment.

## Readings a reviewer should check

- PDF 176, (4a): "88 . 10⁻⁶"; the small exponent digit is round like a 6 at 1000 dpi; 8 is
  the other candidate. −6 agrees with Tab. 3 when V is taken in absolute units (volts × 10⁸).
- PDF 176, (4a): exponent of J cut like a 3; read as 2 per the conventions (small 2 cut like 3);
  Tab. 3 confirms J².
- PDF 182: "i = 4,75 . 10⁻³ Amp."; the small exponent looks like 3 but this type cuts a small
  2 the same way; the sense does not settle it. Raised as a question.
- PDF 171, footnote 1: "7. p. 123" (OCR read 128); PDF 171 fn 2 "p. 877", "p. 293", "p. 739":
  digits 3/8 read on 600-dpi zooms.
- PDF 177, Tab. 3: "1,08 . 10⁷" (closed 8, not 3).
- PDF 183: "(Eingegangen 3. Juli 1905.)": read as 3 (OCR read 8).
- PDF 178 and 180: the Fraktur electric field read as 𝔉 (`\mathfrak{F}`, "Feld"); its shape
  is close to Fraktur J. PDF 174–175: the Fraktur letters are 𝔤 (velocity) and ℌ (field).
- PDF 175, (4): integral limits 0 and s (the s is very small); radical before the integral
  printed short, over s alone.
- Letters U, E, α, β, K, A, C, a, a′, b, b′ in the text are italic; the figure labels U (script)
  and the I., II. of the spaces are described in Fig. 1's description.

## What looks wrong in the original (kept as printed)

- PDF 176: "Formel (5)": no display (5) exists (the integral is in (4)).
- PDF 182: "p. 950": last digit damaged (a 0 with a bar through it); read 950, which is where
  (1) and (2) stand. Comment in the source.
- PDF 181: "A. Skinner" in the text, "C. A. Skinner" in the footnote.
- PDF 177: "Leidener Flaschen" then "Leidner Flaschen".

## Faint marks (no question)

- PDF 179: a speck between "Kapillare" and "austretenden"; not a mark of the text.

## Renumbered divisions

None (sections 1–4 keep their printed numbers).

## Conventions to add

- Fraktur F for the electric field (Reiger, PDF 178, 180): `\mathfrak{F}`; Fraktur g for velocity
  (PDF 174–182): `\mathfrak{g}`.
- The low multiplication point before a power of ten ("1,32 . 10⁷") written `1{,}32\,.\,10^7`,
  as greinacher-1905 does.
- An italic general law printed without a heading ("der Satz") is a `principle`.
