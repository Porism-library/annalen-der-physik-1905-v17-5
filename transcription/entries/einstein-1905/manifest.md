# Manifest: einstein-1905, "Zur Elektrodynamik bewegter Körper"

Annalen der Physik, 4. Folge, Band 17, Heft 5, article 3; printed pages 891–921, PDF 115–145.
The entry begins with its heading at the top of PDF 115 and ends with "(Eingegangen 30. Juni 1905.)"
on PDF 145; the rest of PDF 145 is blank, and the next entry (greinacher-1905) begins on PDF 146.

## 1. Front matter

- Heading (PDF 115): "3. Zur Elektrodynamik bewegter Körper; von A. Einstein." → `chapter/title`
  "Zur Elektrodynamik bewegter Körper", `chapter/author` "A. Einstein".
- No abstract, date line at the end: "Bern, Juni 1905." and "(Eingegangen 30. Juni 1905.)" (PDF 145),
  kept as the last two paragraphs.
- Acknowledgement to M. Besso: last ordinary paragraph of § 10 (PDF 145).

## 2. Divisions

| printed | page (PDF) | element | xml:id | PreTeXt number |
|---|---|---|---|---|
| unheaded introduction | 891 (115) | `introduction` | — | — |
| I. Kinematischer Teil | 892 (116) | `section` | einstein-1905-part-kinematic | 1 |
| § 1. Definition der Gleichzeitigkeit | 892 (116) | `subsection` | einstein-1905-sec-1 | 1.1 |
| § 2. Über die Relativität von Längen und Zeiten | 895 (119) | `subsection` | einstein-1905-sec-2 | 1.2 |
| § 3. Theorie der Koordinaten- und Zeittransformation … | 897 (121) | `subsection` | einstein-1905-sec-3 | 1.3 |
| § 4. Physikalische Bedeutung der erhaltenen Gleichungen … | 903 (127) | `subsection` | einstein-1905-sec-4 | 1.4 |
| § 5. Additionstheorem der Geschwindigkeiten | 905 (129) | `subsection` | einstein-1905-sec-5 | 1.5 |
| II. Eektrodynamischer Teil (sic) | 907 (131) | `section` | einstein-1905-part-electrodynamic | 2 |
| § 6. Transformation der Maxwell-Hertzschen Gleichungen für den leeren Raum. … | 907 (131) | `subsection` | einstein-1905-sec-6 | 2.1 |
| § 7. Theorie des Doppelerschen Prinzips und der Aberration | 910 (134) | `subsection` | einstein-1905-sec-7 | 2.2 |
| § 8. Transformation der Energie der Lichtstrahlen. … | 913 (137) | `subsection` | einstein-1905-sec-8 | 2.3 |
| § 9. Transformation der Maxwell-Hertzschen Gleichungen mit Berücksichtigung der Konvektionsströme | 916 (140) | `subsection` | einstein-1905-sec-9 | 2.4 |
| § 10. Dynamik des (langsam beschleunigten) Elektrons | 917 (141) | `subsection` | einstein-1905-sec-10 | 2.5 |

## 3. Numbered items

- One labelled display: (A), PDF 142, a system of three equations under a left brace →
  `md xml:id="einstein-1905-eq-A"` with `\tag{A}`; cited "(A)" on PDF 143, 144 (three times), 145.
- No other numbered displays, no theorems, no figures, no tables.
- Unnumbered lists: synchronism relations 1., 2. (PDF 118); the two principles 1., 2. (PDF 119);
  operations a), b) (PDF 119–120, ids einstein-1905-operation-a/-b, cited "Operation a)", "b)");
  "1. … (Alte Ausdrucksweise.) 2. … (Neue Ausdrucksweise.)" (PDF 133–134); properties 1., 2., 3.
  of the electron's motion (PDF 144–145).
- Footnotes (numbered 1) on each page): PDF 117 (einstein-1905-fn-simultaneity), PDF 120
  (einstein-1905-fn-zeit), PDF 127 (einstein-1905-fn-kugel), PDF 133 (einstein-1905-fn-symmetry).

## 4. Numbering

Journal volume (`porism.numbering="article"`). The only label, (A), is not part of a run 1, 2, 3,
so it is a hand label `\tag{A}`.

## 5. Macros and notation

No macros needed. V light speed, v velocity (Latin), ν frequency (Greek, §§ 7–8), φ looped
(`\varphi`), ε charge (`\varepsilon`), ϱ printed in the tailed form, written `\rho`; κ in the
ϰ form (PDF 130), written `\kappa`; Ξ for the ξ-axis, H (= capital Eta) for the η-axis, Z for the ζ-axis
(written as the Latin capitals H, Z the page shows); arctg as `\operatorname{arctg}`.

## 6. Bibliography

None (no citations in the article).

## 7. Figures and tables

None.

## 8. Render risks

`\left\{\begin{aligned}…\end{aligned}\right.\tag{A}` inside a single-line `md` (PDF 142): check in
both builds that the alignment ampersands are accepted and the tag shows.

## 9. Unreadable

Nothing unreadable. Worn marks: exponent of the denominator on PDF 127 (read 2); exponents of β
on PDF 143 (2 and 3 look alike; see notes); upper limit of the integral on PDF 144 (read v).

## 10. What looks wrong in the original (kept as printed)

See notes.md, "Looks wrong in the original".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (public-domain journal article of 1905).
