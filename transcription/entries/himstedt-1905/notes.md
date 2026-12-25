# Notes: himstedt-1905

F. Himstedt und G. Meyer, "Über die Bildung von Helium aus der Radiumemanation", Zweite Mitteilung. Printed pages 1005–1008, PDF 229–232. The entry begins at the heading on PDF 229 (the page has no earlier entry's text) and ends with "(Eingegangen 14. Juli 1905.)" on PDF 232; the rest of that page is blank, and kahlbaum-1905 begins on PDF 233.

## What was done

- Pass 1: read all four pages against the OCR text; manifest in `manifest.md`.
- Pass 2: prose taken from the OCR and read against the page images, with zooms of the heading, the footnote, and every chemical formula. OCR errors corrected: "@. Meyer" (G. Meyer), "Heliam" (Helium), "RaBr," / "BaBr," / "CO," / "SO,KH" / "D,-Linie" (subscripts), "222f," (222f.).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: no displays, figures, tables or equations; 1 footnote; 4 page comments (1005–1008).

## Judgments for the reviewer

1. **Subtitle and source line** (PDF 229). PreTeXt allows no `subtitle` in a `chapter` (validation refused it), so "Zweite Mitteilung." and "(Aus Freib. Ber. 16. p. 10. 1905.)" are the first two paragraphs, with a comment saying they are centred small type. "Freib. Ber." is marked as a `pubtitle`. The bold volume number 16 is plain, as in the other entries' references.
2. **Numbered paragraphs 1. to 4.** (PDF 229, 229, 230, 231). The page runs the numbers into the paragraph text with no heading and nothing in the text cites them, so they stay as words of the paragraphs. They are not made into sections. If the reviewers want sections with empty titles (as greinacher-1905 did for its §§), the opening paragraph would go in an `introduction`.
3. **Bold paragraph** (PDF 231). "Nach 6 Wochen konnte in diesem Rohre, … Helium nachgewiesen werden." is set entirely in bold. It is marked `<alert>`, which renders bold/emphasized, with a comment. No other entry so far has bold text in its prose.
4. **Subscript 2 in RaBr₂ and BaBr₂** (PDF 229, 230, 231). The small subscript is cut like a 3, as the conventions file describes. It is written as 2 (radium and barium bromide), with a comment at its first occurrence. The subscript of D₃ (PDF 230) is a real 3: it is the helium D₃ line, and its shape matches.
5. **Letter-spaced words** "Kahlbaumschen" (PDF 230) and "Freiburg" (PDF 232) are plain text with a comment, following the other entries' practice.
6. "Radium" (PDF 231, line 1) and "trotzdem" (PDF 231) look heavier in the 150-dpi image. At 600 dpi they match the weight of their neighbours, so they are plain (uneven ink).
7. Footnote "p. 222f. 1904." (PDF 229): the space between "222" and "f." is very narrow, so it is written closed up.
8. The semicolon that ends the printed title before the byline is left out of the `title`, with a comment.

## Looks wrong in the original

Nothing.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Text set in bold in the prose is `<alert>` (PDF 231).
- Chemical formulas with subscripts are inline `\mathrm{...}` (`\mathrm{RaBr_2}`), as greinacher-1905 already does (`\mathrm{P_2O_5}`). Element symbols standing alone in the prose (Ra, He, "Ra-Linien") are plain text.
- A subtitle printed under an article's heading ("Zweite Mitteilung.") is a paragraph, because a chapter has no `subtitle`.
