# Transcription conventions: Annalen der Physik, Fourth Series, Volume 17, Number 5

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/annalen-der-physik-1905-v17-5-glyphs.png`.

## Glyphs

- **v / ν**: Italic Latin v (velocity) is round at the bottom with a curl at the top right; Greek ν (frequency, Einstein § 7) comes to a point at the bottom with a hooked left stem. Both stand in ν' = ν (1 − cos φ · v/V)/√(1 − (v/V)²) on PDF 135. Write: `v, \nu`. (see PDF 135, 136)
- **V / v**: Einstein's light speed V is a capital italic V (cap height, sharp serifs, no curl); velocity v is x-height with a curl. Never write c for V. Write: `V, v`. (see PDF 124)
- **ε / e / ∈**: The charge of the electron (Einstein § 10) and the ratio ε/μ (Reiger) are a Greek epsilon of the two-bowl form (like a reversed 3), not a Latin e and never the element sign ∈. Write: `\varepsilon`. (see PDF 143, 171)
- **φ / ϕ**: Einstein's function φ(v) and angle φ are printed in the open, looped form. Write: `\varphi`. (see PDF 124, 135)
- **Small superscript 2 / 3**: In this scan the small exponent 2 is often cut like a 3 (d²x/dt² on PDF 141 shows the 3-shape in its x and z lines). Do not settle an exponent 2 against 3 by shape alone; where the sense is clear write it, with a comment, and leave a real doubt as a question. (see PDF 141, 143)
- **Fraktur H, B (J)**: Madelung writes field and induction in Fraktur H (with subscript w for the eddy-current field) and Fraktur B, probably also Fraktur J; Latin italic k, w, b, a stand beside them. Write: `\mathfrak{H}, \mathfrak{B}, \mathfrak{J}`. (see PDF 103)

## Text

- **Words broken at a page turn**: Join them like any line-end hyphen, with the page comment inside the word and no space around it: `Anfangs<!-- page 900 (PDF 124) -->punkt`. (see PDF 123–124)
- **Printed numbers**: Parts (I., II.), the § labels running 1 to 10 across both parts, and footnote marks starting again at 1) on each page are kept in `<!-- Original: ... -->` comments. PreTeXt's own numbering prints whatever it prints. (see PDF 116, 120)
- **References in words**: A reference to a division within the entry, such as "im letzten Paragraph" for § 7, is an `xref` with `text="custom"` around the printed words. (see PDF 138)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
