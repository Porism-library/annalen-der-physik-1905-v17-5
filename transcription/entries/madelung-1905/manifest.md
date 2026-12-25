# Manifest: madelung-1905

E. Madelung, "Über Magnetisierung durch schnellverlaufende Ströme und die Wirkungsweise des
Rutherford-Marconischen Magnetdetektors", Annalen der Physik (4) 17, pp. 861–890
(PDF 85–114). Article 2 of Heft 5.

## 1. Front matter

- Title (PDF 85), with footnote 1) "Auszug aus der Göttinger Dissertation." on the title.
  PreTeXt allows no footnote in a title: hung on the first words of § 1.
- Byline "von E. Madelung." → `<author>E. Madelung</author>`.
- No abstract, keywords, date line at the head. At the end (PDF 114): acknowledgement to
  Prof. H. Th. Simon, place line "Göttingen, Physikalisches Institut der Universität,
  Abteilung für angewandte Elektrizitätslehre, März 1905.", "(Eingegangen 2. August 1905)."

## 2. Divisions

Run-in numbered articles 1.–13. (bold numerals), no titles → `section` with `<title/>`:
`madelung-1905-sec-1` … `madelung-1905-sec-13`. § 10 has four numbered, italic-titled
subdivisions 1.–4. → `subsection` `madelung-1905-sec-10-1` … `-10-4`, with the printed
titles; text before the first is an `introduction`.

| printed | page (PDF) | id |
|---|---|---|
| 1. | 861 (85) | madelung-1905-sec-1 |
| 2. | 862 (86) | madelung-1905-sec-2 |
| 3. | 864 (88) | madelung-1905-sec-3 |
| 4. | 867 (91) | madelung-1905-sec-4 |
| 5. | 868 (92) | madelung-1905-sec-5 |
| 6. | 872 (96) | madelung-1905-sec-6 |
| 7. | 875 (99) | madelung-1905-sec-7 |
| 8. | 877 (101) | madelung-1905-sec-8 |
| 9. | 880 (104) | madelung-1905-sec-9 |
| 10. | 882 (106) | madelung-1905-sec-10 |
| 10, 1. Die Hysteresisfläche bei konstantem Wechselfeld | 882 (106) | madelung-1905-sec-10-1 |
| 10, 2. Magnetischer Effekt eines schnell verlaufenden Stromes | 883 (107) | madelung-1905-sec-10-2 |
| 10, 3. Magnetischer Effekt einer Folge von Wellenzügen | 885 (109) | madelung-1905-sec-10-3 |
| 10, 4. Rutherford-Marconi-Detektor | 886 (110) | madelung-1905-sec-10-4 |
| 11. | 886 (110) | madelung-1905-sec-11 |
| 12. | 888 (112) | madelung-1905-sec-12 |
| 13. | 889 (113) | madelung-1905-sec-13 |

## 3. Numbered items

- Sätze I., II., III. (italic statements, PDF 90): `theorem` with titles I, II, III,
  `madelung-1905-thm-I` … `-III`.
- Equations (1)–(4) (PDF 102–103): `md number="yes"`, `madelung-1905-eq-1` … `-eq-4`
  (the article's own run 1, 2, 3, 4).
- Unnumbered displays: PDF 102 (3 more: d(Li)/dt; iw = …; plus (1)(2)(3)), PDF 103 (two-line
  display, ℑ = (ℌ + ℌ_w)), PDF 112 (Q_t; α, β; three-line w/i_max/t; w, L).
- Figures 1–23, all with label only ("Fig. n."), no caption: `madelung-1905-fig-1` … `-23`.
- Footnotes: 1)–4) restarting on each page; ids `madelung-1905-fn-…`.

## 4. Numbering

Journal volume (`porism.numbering="article"`): sections 1–13, equations 1–4 and figures 1–23
are each the article's run, so PreTeXt's numbers agree with the print.

## 5. Macros and notation

Fraktur ℌ (field), ℑ (magnetization), 𝔅 (induction): `\mathfrak{H}`, `\mathfrak{J}`,
`\mathfrak{B}` per conventions.md. Curves through a reversal point carry a short bar over
the letter (Ā, B̄, C̄, D̄, Ē, F̄): `\bar{A}` etc. No macros added.

## 6. Bibliography

No reference list; all citations are footnotes, kept as printed.

## 7. Figures

23 crops by `./scan crop` (boxes in points, PDF page): 1 (89), 2 (90), 3–4 (92), 5–6 (93),
7–8 (95), 9 (96), 10 (97), 11 (98), 12 (99), 13 (103), 14 (105), 15 (106), 16 (107),
17 (108), 18–20 (109), 21 (110), 22 (111), 23 (113). Labels "Fig. n." left out of the crops;
PreTeXt prints its own.

## 8. Render risks

`\mathfrak` (MathJax and LaTeX both have it); `\bar` over capitals; `1'''`.

## 9. Unreadable

None.

## 10. Looks wrong in the original (kept)

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a 1905 article).
