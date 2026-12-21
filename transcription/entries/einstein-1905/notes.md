# Notes: einstein-1905, "Zur Elektrodynamik bewegter Körper" (pp. 891–921, PDF 115–145)

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md, identifiers.md, the book's conventions.md, and the
  glyph reference; wrote manifest.md (pass 1).
- Pass 2: transcribed the whole entry into `source/entries/einstein-1905.ptx`, from the heading on
  PDF 115 to "(Eingegangen 30. Juni 1905.)" on PDF 145. The prose comes from the OCR text checked
  against the close-ups; all mathematics was read from the close-ups, with 600–1200 dpi zooms wherever
  a glyph was in doubt (the zooms are in `zoom/`). Page comments `<!-- page N (PDF M) -->` mark every
  printed page 892–921. Page 891 is marked at the start of the introduction.
- Pass 3: `./scan validate` is clean, and every reference has its target. HTML and PDF were not built,
  as instructed.
- No macros were added to main.ptx. There are no figures, so no crops.

## Structure

- The unheaded opening is `introduction`. "I. Kinematischer Teil" and "II. Eektrodynamischer Teil"
  are `section`s, and §§ 1–10 are `subsection`s.
- The internal references "§ 1", "§ 3", "§ 5", "§ 6", "§§ 3 und 6" are `xref text="custom"` with the
  printed words, so the printed § numbers stay visible.
- "Operation a)" / "b)" are xrefs to the `li` of the a)/b) list. The display (A) is
  `einstein-1905-eq-A` with `\tag{A}`, and all six citations "(A)" are xrefs with custom text.
- Numbered paragraph runs (1., 2. / a), b) / 1., 2., 3.) are `ol` inside `p`.
- Item 1 of § 10's list includes the paragraph "Diese Beziehung ist …" (PDF 144), which is indented as
  a continuation before item 2.
- The two "Satz" statements (PDF 128 and PDF 141) are run into the sentence ("so erhält man den
  Satz: …", "der folgende wichtige Satz gefolgert werden kann: …"). They are not set off as
  theorem-like statements, so they stay prose. A reviewer may prefer a `theorem`.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. Kinematischer Teil | section 1 | einstein-1905-part-kinematic |
| II. Eektrodynamischer Teil | section 2 | einstein-1905-part-electrodynamic |
| § 1 | 1.1 | einstein-1905-sec-1 |
| § 2 | 1.2 | einstein-1905-sec-2 |
| § 3 | 1.3 | einstein-1905-sec-3 |
| § 4 | 1.4 | einstein-1905-sec-4 |
| § 5 | 1.5 | einstein-1905-sec-5 |
| § 6 | 2.1 | einstein-1905-sec-6 |
| § 7 | 2.2 | einstein-1905-sec-7 |
| § 8 | 2.3 | einstein-1905-sec-8 |
| § 9 | 2.4 | einstein-1905-sec-9 |
| § 10 | 2.5 | einstein-1905-sec-10 |

(PreTeXt cannot number subsections 1–10 continuously across two sections. The alternative was to make
§§ 1–10 sections and drop the part headings as divisions; keeping the printed two-part structure
seemed more faithful. No other entry cites these divisions.)

## Glyph checks (which line settled each)

- **v / ν.** Settled on PDF 135, line "von der Frequenz ν mit / der Geschwindigkeit v" (zooms
  p135-omega-nu, p135-nu-right, p135-nu-big): ν has a pointed bottom, v a round one.
  - PDF 136: "für v = −∞, ν = ∞" (p136-infty), and ν′ = ν√… (p136-nuprime).
  - PDF 138: the display ν″ = ν′ (p138-nu-display).
  - PDF 139: ν‴ = ν″ … = ν … (p139-nu-line, p139-nu-right).
  - All other v in the entry are velocity, with the round form.
- **V.** Capital V throughout (cap height, no curl). This is clear on every page in the close-ups.
- **a / α.**
  - PDF 123: "τ = a(…)" and "wobei a eine … Funktion φ(v)" (p123-tau-a). This is Latin a, with the
    hooked top.
  - PDF 129–130: α in "α = arctg w_y/w_x" (p129-arctg) and "α ist dann" (p130-alpha). This is Greek α,
    with an open bowl and a tail.
  - PDF 134–137: a, b, c (direction cosines) and a′ are Latin (p134-phase, p135-omega-a,
    p136-aprime, p137-ellipsoid-left).
- **ε.** PDF 141, "Ladung ε versehenes" and μ d²x/dt² = εX (p141-eps, p141-motion): two-bowl
  epsilon, written `\varepsilon` as the conventions require. The same form is used on PDF 142–145.
- **φ.** Looped φ everywhere, written `\varphi`. ψ appears only on PDF 132 (p132-psi).
- **κ / x.** PDF 130, "v = V − κ, w = V − λ" (p130-kappa) against "x, y, z, t" (p130-xyzt). The
  kappa has the ϰ form without the x's curls.
- **Relation sign.** PDF 130, "… < V" (p130-ltV): a plain less-than sign.
- **∂z.** PDF 123 (p123-dtau-dz3): the italic z of this font, with a descender.

## Looks wrong in the original (kept as printed; each zoomed)

- PDF 131: the part heading reads "II. **Eektrodynamischer** Teil" (missing l; zoom p131-heading).
  It is kept in the title.
- PDF 132: "((X′, Y′ Z′) und (L′, M′, N′))". The comma between Y′ and Z′ is missing (p132-XYZ).
- PDF 133: the three relations after the inversion print **φ**: φ(v)·φ(−v) = 1, φ(v) = φ(−v),
  φ(v) = 1. The factor introduced on PDF 132 is ψ (p133-phipsi against p132-psi).
- PDF 129: α = arctg **w_y/w_x**, whereas the components are called w_ξ, w_η just above (p129-arctg).
- PDF 139: ν‴ = … = ν (1 − 2(v/V)cos φ + (v/V)²)/**(1 − v/V)²**. The corresponding A‴ line has
  1 − (v/V)² (p139-nu-right).
- PDF 140: in the transformed equations of § 9 the right-hand column (∂L′/∂τ = …, ∂M′/∂τ = …,
  ∂N′/∂τ = …) has no factor 1/V (p140-rightblock). The untransformed system above has it.
- PDF 144: W = ∫εX dx = ∫₀^v β³ v dv = μV²{…}. There is no μ before the second integral (p144-W).
- PDF 134, 135: "Doppelerschen" / "Doppelersche" (p134-doppeler), as printed.
- PDF 120: in "(A und B)" the B is set in roman type, not italic (p120-AB). It is written as math B,
  with a comment.

These are **not** misprints, though they look like them:
- "H-Achse" on PDF 123 and 126 is the capital Greek Eta of the η-axis, as Ξ is used for the ξ-axis on
  PDF 125 and 130. It is transcribed as the H the page shows, with a comment (p123-H-achse).

## Judgments for the reviewer

1. **PDF 143, exponents of β in "μβ³ d²x/dt² …, μβ² d²y/dt² …, μβ² d²z/dt² …".** In this scan the
   small superscripts 2 and 3 are hard to tell apart; the 2 of "d²x" itself looks like a 3 (zooms
   p143-beta1, p143-beta2, p143-beta2b, p143-beta3).
   - The second line is clearly 2. The first and third look like the first numerator's "²".
   - I wrote β³, β², β², the reading that the longitudinal mass μ/(√…)³ and the transverse mass
     μ/(1−(v/V)²) derived just below require. The comment in the file says so.
   - **This changes the mathematics:** please check the third exponent against a better copy.
2. **PDF 138, "durch die Größen A, cos φ, v".** The third quantity is the frequency, ν in all the
   displays that follow. At 1200 dpi (p138-nu-big) its glyph has the round bottom of the Latin v,
   unlike the pointed ν in "ν″ = ν′" on the same page (p138-nu-display). I transcribed it by shape
   as v, with a comment. **The reading changes the sense:** please confirm or change it to ν.
3. PDF 127: the exponent of the outer bracket in x²/(√(1−(v/V)²))² is a worn blob; read 2.
4. PDF 144: the upper limit of ∫β³v dv is a worn dot; read v.
5. PDF 143: "Definition der Kraft". The f is broken at the top and looks like "Kratt"
   (p143-kraft). It is kept as "Kraft" with a comment, since a broken letter does not change the
   meaning.
6. PDF 140: the separator after u_x in "(u_x, u_y, u_z)" looks like a raised point (p140-uvector).
   It is read as a comma.
7. PDF 133: the footnote prints the old not-equal sign (= with a vertical stroke), written `\neq`.
8. PDF 135: "Lichtquelleruhendes" is printed without a space, because the line is tightly justified.
   It is written "Lichtquelle ruhendes".
9. Radicals: √(V² − v²) on PDF 123–124 and √(1 − (v/V)²) in text on PDF 127–128 are printed with
   short or partial overlines. They are given the extent that the same expressions have in the
   displays.
10. Letter-spaced names (Maxwell, Newtonschen, Maxwell-Hertzschen, Lorentzschen, Doppelerschen,
    Besso) are typographic emphasis of names only. Following the survey's notation, they are plain
    text, not `em`.
11. Displays: several printed displays that are vertically stacked equations of one system (e.g. the
    τ, ξ, η, ζ systems; ω′, a′, b′, c′ on PDF 135) are one `md` with an `mrow` per line. Separate
    displays stay separate `md`s. The display count was checked page by page against the scan.

## Conventions to add

- Greek rho, printed in the tailed form ϱ (Einstein § 9, PDF 140): written `\rho`.
- Greek kappa, printed in the ϰ form (Einstein PDF 130): written `\kappa`.
- arctg (PDF 129): `\operatorname{arctg}`.
- The old not-equal sign (= with a vertical stroke): `\neq` (as scans.md says).
- Capital Greek axis names: Ξ (`\Xi`) for the ξ-axis. Capital Eta and Zeta are written H, Z, the
  shapes the page shows.

## Pages

PDF 115 = p. 891 … PDF 145 = p. 921, 31 pages, all read in full.
