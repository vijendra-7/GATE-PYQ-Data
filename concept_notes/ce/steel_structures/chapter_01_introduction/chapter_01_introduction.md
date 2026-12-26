## 1. Steel as a Structural Material & Rolled Sections

Steel offers high strength-to-weight ratio, **ductility** (warns by yielding before collapse), easy retrofitting, and high resale/reuse value — but is vulnerable to **corrosion, fire, fatigue**, and limited standard rolled sizes.

| Property | Value (IS 800:2007) |
| :--- | :--- |
| Young's modulus (`E`) | `2 × 10⁵ N/mm²` (`200 GPa`) |
| Poisson's ratio (`μ`) | Elastic **`0.3`** · Plastic **`0.5`** |
| Shear modulus (`G`) | `0.77 × 10⁵ N/mm²` (`77 GPa`) |
| Mass density (`ρ`) | `7850 kg/m³` |
| Thermal expansion (`α`) | `12 × 10⁻⁶ /°C` |
| Yield / Ultimate stress | `f_y = 220–540 MPa` · `f_u ≈ 1.2 f_y` |

```aside
label: Remember.
All standard Indian rolled I and channel sections have a slope of 16⅔% on the inner face of the flange. (Flat: width ≤ 400 mm; Plate: width ≥ 900 mm.)
```

**Key BIS Designations (IS Handbook No. 1):**
- **Beams:** `ISJB, ISLB, ISMB, ISHB` *(mostly used as columns)*, `ISWB`
- **Channels:** `ISJC, ISLC, ISMC, ISSC`
- **T-bars:** `ISJT, ISNT, ISHT, ISST, ISLT`
- **Angles / Bars / Plates:** `ISA, ISBA, ISRO, ISSQ, ISPL, ISF, ISSH, ISST`

```figure
id: steel_member_axes
caption: Member axes notation — x-x longitudinal, y-y normal to flange/smaller leg, z-z parallel, u-u/v-v principal axes.
```

```summary
For unequal angle sections, the principal axes u-u (major) and v-v (minor) do not coincide with the geometric z-z and y-y axes.
```

## 2. Local Buckling & IS 800 Plate Limits

Thin plate elements subjected to compression or shear may suffer **[[Local Buckling]]** before the member reaches yield stress. Adopting thicker plates keeps `w/t` within IS 800:2007 Table 2 limits.

```formula
f_cr = Kπ²E / [12(1−μ²)(b/t)²]   ·   τ_cr = Kπ²E / [12(1−μ²)(d/t_w)²]   ·   ε = √(250 / f_y)
```

- **Internal elements:** attached along **both** longitudinal edges (e.g., web of I-section, flanges & web of box section).
- **Outstand elements:** attached along **one** edge only (e.g., flange overhang of I-section, legs of an angle section).

| Element (Ratio) | Class 1 | Class 2 | Class 3 |
| :--- | :---: | :---: | :---: |
| Outstand flange, **Rolled** (`b/t_f`) | `9.4ε` | `10.5ε` | `15.7ε` |
| Outstand flange, **Welded** (`b/t_f`) | `8.4ε` | `9.4ε` | `13.6ε` |
| Internal flange, bending (`b/t_f`) | `29.3ε` | `33.5ε` | `42ε` |
| Internal flange, axial comp (`b/t_f`) | — | — | `42ε` |
| Web of I/H/box, NA mid-depth (`d/t_w`) | `84ε` | `105ε` | `126ε` |
| Web of I/H/box, axial comp (`d/t_w`) | — | — | `42ε` |
| Web of channel (`d/t_w`) | `42ε` | `42ε` | `42ε` |
| Angle, bending (`b/t, d/t`) | `9.4ε` | `10.5ε` | `15.7ε` |
| Angle, axial (`b/t, d/t, (b+d)/t`) | — | — | `15.7, 15.7, 25ε` |
| Stem of T-section (`D/t_f`) | `8.4ε` | `9.4ε` | `18.9ε` |
| Circular tube, moment (`D/t`) | `42ε²` | `52ε²` | `146ε²` |
| Circular tube, axial comp (`D/t`) | — | — | `88ε²` |

```aside
label: Minimum thickness rule.
tone: warn
IS 800 specifies no hard minimum, but practice uses 6 mm for main members and 5 mm for secondary members; add +1.5 mm when exposed to water, soil, or alternate wetting & drying.
```

```quiz
q: Q.1 — When rolled steel sections are used, local web buckling check is usually not very critical because:
a | Web stiffeners are in-built in rolled sections. | Standard rolled sections do not have built-in stiffeners.
*b | Depth-to-thickness ratio (d/t_w) of the web is appropriately adjusted. | Correct! Standard rolled sections already limit web d/t_w safely.
c | Web depths available are small. | Deep rolled beams (like ISMB 600) do exist.
d | Quality control at the time of manufacture is very good. | Quality control improves uniformity, not slenderness geometry.
```

```summary
Pure shear buckling is fundamentally the same buckling phenomenon caused by inclined diagonal compressive waves.
```

## 3. Classification of Cross-Sections (Classes 1–4)

Cross-sections are classified into 4 classes based on their moment–rotation behavior and susceptibility to local buckling.

```figure
id: steel_moment_rotation_classes
caption: Moment–rotation (M–θ) curves and design moment formulas for Classes 1 to 4.
```

| Class | Stress Block / `M_d` | Key Characteristic & Use |
| :--- | :--- | :--- |
| **1 · [[Plastic Section]]** | Rectangular · `Z_p f_y` | Forms plastic hinge **with** adequate rotation · Plastic design |
| **2 · [[Compact Section]]** | Rectangular · `Z_p f_y` | Develops `M_p`, **inadequate** rotation capacity |
| **3 · [[Semi-Compact Section]]** | Triangular · `Z_e f_y` | Extreme fiber reaches `f_y`; buckles before `M_p` · Elastic design |
| **4 · [[Slender Section]]** | `< f_y` · `Z_ee f_y` | Buckles **before** yield · Deduct excess width |

### Example 1.1 · Classify Sections (`Fe410`: `f_y = 250 MPa`, `ε = 1`)

| Section | Flange / Web Check | Result |
| :--- | :--- | :--- |
| `ISLB 350 @ 472 N/m` | `b/2t_f = 7.24 (< 9.4)` · `h₁/t_w = 38.96 (< 84)` | **Plastic** |
| `ISHB 400 @ 806 N/m` | `b/2t_f = 9.84 (< 10.5)` · `h₁/t_w = 32.09 (< 84)` | **Compact** *(critical governs)* |
| `ISMB 450 @ 710 N/m` | `b/2t_f = 4.31 (< 9.4)` · `h₁/t_w = 40.34 (< 84)` | **Plastic** |
| `ISA 80×80×8` | `b/t = d/t = 10 (< 10.5)` · `(b+d)/t = 20 (< 25)` | **Compact** |

```quiz
q: Q.4 — Cross-section that develops plastic moment M_p but has inadequate rotation capacity for plastic mechanism due to local buckling:
a | Plastic section | Plastic sections DO have sufficient rotation capacity to redistribute moments.
*b | Compact section | Correct! Class 2 (Compact) develops M_p but cannot rotate enough for a plastic mechanism.
c | Semi-compact section | Semi-compact only reaches f_y at the extreme fiber (M_d = Z_e f_y).
d | Slender section | Slender sections buckle locally even before reaching yield stress f_y.
```

```summary
Q.3 takeaway: Section classification depends on ALL three — yield strength (via ε), web d/t_w, and flange b/t_f.
```

## 4. Modes of Failure in Beams

```figure
id: steel_beam_bending_stages
caption: Progressive bending stress distribution from elastic below yield to fully plastic hinge (M_p).
```

| Failure Mode | Where / Why It Occurs |
| :--- | :--- |
| **1. Bending** | Max-moment zone: elastic → yield → partially plastic → plastic hinge |
| **2. Local buckling** | Thin compression flange ripples before reaching `M_p` |
| **3. Shear** | High shear near supports; thin web forms plastic hinges |
| **4. Shear buckling** | Very thin web folds diagonally under inclined compression |
| **5. Web crushing / buckling** | High vertical bearing stress at supports & point loads |
| **6. Lateral torsional buckling (LTB)** | High vertical vs horizontal stiffness → sideways deflection + twist |
| **7. Deflection** | Serviceability limit — occupant discomfort & cracking of finishes |

```aside
label: Nominal torsional restraint.
At beam supports, nominal torsional restraint is provided by connecting the web via web cleat angles, end plates, or fin plates.
```

```summary
Floor/slab framing restrains a beam laterally against LTB; unrestrained cantilevers and long spans must always be checked for sideways twist.
```

## 5. Loads & Limit State Design (LSD)

| Action Type | Examples & Indian Standard Codes |
| :--- | :--- |
| **Direct Action** | Dead, Live, Wind, Snow (`IS 875 Parts I–V`) · Earthquake (`IS 1893`) |
| **Indirect Action** | Temperature change, support settlement, imposed deformations |

- **Strength design criteria:** yielding, buckling, fatigue, brittle fracture, corrosion (WSM, ULM, LSM).
- **Stiffness design criteria:** serviceability — deflection, vibration, distortion, sagging, ponding.

```formula
Design Action (Factored Load = γ_f × Characteristic Load)  ≤  Design Strength (f_k / γ_m)
```

In **[[Limit State Design]]**, `IS 800:2007` adopts LSM as its primary basis while still retaining the Working Stress Design (WSD) approach.

```quiz
q: Q.2 — For calculating design wind speed (IS 875 Part 3), the k₁ factor is called:
*a | Risk factor | Correct! k₁ = Risk/probability factor, k₂ = Terrain/height/structure size factor, k₃ = Topography factor.
b | Terrain, height factor | Terrain, height & structure size factor is k₂.
c | Topography factor | Topography factor is k₃.
d | Importance factor | Importance factor belongs to seismic design (IS 1893), not wind k₁.
```

```quiz
q: Q.5 — Partial factor of safety for the limit state of serviceability in steel design is:
*a | 1 | Correct! Serviceability checks use unfactored working loads (γ_f = 1.0).
b | 1.15 | 1.15 is γ_m for steel material yielding in RCC (IS 456), not serviceability γ_f.
c | 1.5 | 1.5 is γ_f for strength limit state DL + LL combinations.
d | None of these | Option A (1) is exact.
```

```summary
LSD treats loads and strengths as probabilistic variants with separate partial safety factors — though more complex theory increases design-error risk vs WSM.
```

## 6. Objective Brain Teasers (Q.1 – Q.8)

```quiz
q: Q.6 — Fire resistance of a steel member is a function of: (1) Mass, (2) Geometry, (3) Support condition, (4) Actions subjected:
a | 1 and 2 | Incomplete — support conditions and applied actions also govern fire resistance.
b | 1, 2 and 3 | Also depends on applied actions/stress level.
c | 1, 2 and 4 | Also depends on end support/restraint conditions.
*d | 1, 2, 3 and 4 | Correct! All four factors govern fire resistance of a steel member.
```

```quiz
q: Q.8 — Assertion (A): Transverse & longitudinal frames take equal earthquake forces. Reason (R): Earthquake force ∝ floor mass.
a | Both true, R explains A | Book key marks B — R does not explain why orthogonal directions are equal.
*b | Both true, R does NOT explain A | Matches book answer key (B): R states mass proportionality only.
c | A true, R false | Book treats both statements as true.
d | A false, R true | Book treats both statements as true.
```

**Complete Book Answer Key (p. 15):** `1.(b)  2.(a)  3.(d)  4.(b)  5.(a)  6.(d)  7.(a)*  8.(b)`

```aside
label: *Book check on Q.7.
tone: warn
Statement I says "A through type truss bridge is supported at the level of upper chord" — structurally, a through-type bridge carries its deck at the LOWER chord (deck-type is at the upper chord). The book prints key (a), so note this discrepancy!
```

```summary
End of Chapter 1! Open the Short Note for the 1-page IS 800:2007 cheat sheet.
```
