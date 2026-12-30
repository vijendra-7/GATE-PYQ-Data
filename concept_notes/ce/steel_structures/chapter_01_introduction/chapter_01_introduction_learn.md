## 1. Why Structural Steel? (Plain-English First)

Imagine building a long-span stadium roof, a railway bridge, or a 40-story skyscraper. You could pour massive reinforced concrete beams — or you could use **structural steel**. Why do engineers love steel for heavy, tall, and long-span structures?

- **High strength-to-weight ratio:** Steel carries far more load per kilogram than concrete or masonry, so beams and columns stay **slim and light** — cutting foundation cost and dead load.
- **Ductility (built-in safety warning):** Unlike brittle glass or unreinforced concrete that snaps suddenly, steel **yields and bends visibly** before collapsing. That warning saves lives and lets overloaded frames redistribute moment.
- **High toughness & erection durability:** Steel resists fracture during handling, transport, and large erection deformations.
- **Long service life & easy retrofitting:** With proper painting/maintenance, steel lasts decades — and strengthening an existing steel frame (welding/bolting extra plates) is far easier than modifying RCC.
- **Highest scrap/resale value & reusability:** Steel members can be unbolted, reused, or melted down and recycled nearly 100%.

**Where does steel struggle? (5 classic disadvantages):**
1. **Corrosion (rust):** Needs protective paint, galvanizing, or weathering steel in exposed/coastal environments.
2. **Fire vulnerability:** Steel loses stiffness and strength rapidly at elevated temperatures — requires fireproofing coatings/encasement (adds cost).
3. **Fatigue under cyclic loading:** Repeated stress reversals (bridges, crane girders, power-plant turbo-generators) initiate cracks well below static yield strength.
4. **Loss of ductility (brittle fracture):** Can occur at sharp stress concentrations, **low temperatures**, or under fatigue loading.
5. **Limited standard sizes:** Unlike RCC where you cast any custom width/depth, steel designers usually pick from **standard hot-rolled sections** published by BIS.

### Mechanical Properties Every CE Student Must Memorize

BIS classifies structural steel primarily by its **minimum yield stress ($f_y$)** or **ultimate tensile stress ($f_u$)** (determined by chemical composition, rolling method, heat treatment, and stress history).

| Property | Standard Value (`IS 800:2007`) | Physical Meaning |
| :--- | :--- | :--- |
| **Young's modulus ($E$)** | `2 × 10⁵ N/mm²` (`200 GPa`) | Stiffness in tension/compression (~7–10× concrete!) |
| **Poisson's ratio ($\mu$)** | **Elastic: `0.3`** · **Plastic: `0.5`** | Lateral contraction ÷ axial elongation (`0.5` = constant volume!) |
| **Shear modulus ($G$)** | `0.77 × 10⁵ N/mm²` (`77 GPa`) | Check: $G = \frac{E}{2(1+\mu)} = \frac{200}{2(1.3)} \approx 76.9\text{ GPa}$ |
| **Mass density ($\rho$)** | `7850 kg/m³` (`78.5 kN/m³`) | Used for self-weight dead-load calculations |
| **Thermal coeff. ($\alpha$)** | `12 × 10⁻⁶ /°C` | Expansion/contraction per °C (matches concrete closely!) |
| **Yield stress ($f_y$)** | `220 – 540 N/mm²` | e.g., `Fe410` (`E250`) has $f_y = 250\text{ MPa}$ |
| **Ultimate stress ($f_u$)** | `≈ 1.2 f_y` *(or grade-specified, e.g., `410 MPa` for `Fe410`)* | Peak engineering stress before necking |

```aside
label: Why μ = 0.5 in the plastic range?
During plastic yielding, steel deforms at constant volume (incompressible flow), which mathematically forces Poisson's ratio to exactly 0.5.
```

```summary
Steel wins on strength-to-weight, ductility, retrofitting, and resale value — and loses on corrosion, fire, fatigue, low-temp brittleness, and discrete rolled sizes.
```

## 2. Standard Rolled Steel Sections & Member Axes

The Bureau of Indian Standards (**BIS**) publishes **IS Handbook No. 1**, listing exact dimensions, weights per metre, areas, and moments of inertia for hot-rolled steel shapes:
- **Shapes used in practice:** I-sections (beams & columns), Channel sections (purlins, built-up columns), Angle sections (trusses, bracings, cleats), Tee-sections (truss chords, web connections), Hollow tubes (`SHS`, `RHS`, `CHS` — excellent in torsion & compression), Solid Bars (round/square), **Flats** (width `≤ 400 mm`), **Plates** (width `≥ 900 mm`), Sheets, and Strips.

### Decoding BIS Section Names (Instant Exam Lookup)

| Family | Designations | Primary Role |
| :--- | :--- | :--- |
| **Beams (I-sections)** | `ISJB` (Junior), `ISLB` (Light), `ISMB` (Medium), **`ISHB` (Heavy)**, `ISWB` (Wide Flange) | Flexure (`ISHB` is **mostly used as a column** because wide flanges raise $r_y$!) |
| **Channels** | `ISJC`, `ISLC`, `ISMC`, `ISSC` (Special) | Purlins, crane girders, laced/battened columns |
| **Tee-bars** | `ISJT`, `ISNT` (Normal), `ISHT` (Wide Flange), `ISST` (Long Legged), `ISLT` | Roof trusses, hanger brackets |
| **Angles** | `ISA` (Equal & Unequal legged), `ISBA` (Bulb Angle) | Trusses, gusset bracing, beam-column cleats |
| **Bars / Plates / Sheets** | `ISRO` (Round), `ISSQ` (Square), `ISPL` (Plate), `ISF` (Flat), `ISSH` (Sheet), `ISST` (Strip) | Connections, stiffeners, base plates, tie bars |

```aside
label: Classic GATE/ESE one-liner.
All standard Indian rolled **I-sections and channel sections** have an inner flange-face slope of **$16\tfrac{2}{3}\%$** (1 in 6).
```

### Sign Convention for Member Axes

```figure
id: steel_member_axes
caption: Standard member axes — x-x is longitudinal; y-y and z-z are cross-sectional axes; u-u and v-v are principal axes when asymmetric.
```

- **`x–x`:** Longitudinal axis running **along the length** of the member.
- **`y–y`:** Cross-sectional axis **normal to the flanges** (I/channel) or **normal to the smaller leg** (angles).
- **`z–z`:** Cross-sectional axis **parallel to the flanges** (I/channel) or **parallel to the smaller leg** (angles).
- **`u–u` / `v–v`:** **Major / Minor principal axes** used whenever they do *not* coincide with `z–z` and `y–y` (like single equal/unequal angles!). Remember: **buckling always occurs first about the minor principal axis (`v–v`)**!

```summary
Read section names by prefix: B = Beam, C = Channel, T = Tee, A = Angle — and note ISHB is primarily a column section.
```

## 3. Local Buckling & IS 800:2007 Width-to-Thickness Limits

Take a thin sheet of cardboard and push on its two opposite edges. It doesn't crush — it **pops out sideways into waves**! Structural steel sections are simply thin steel plates joined together (flanges + web). When a plate element under compression is too wide for its thickness ($b/t$ or $d/t_w$ is too high), it suffers **[[Local Buckling]]** *before* the steel can even yield!

**Two ways local buckling hurts a structure:**
1. It can trigger premature **overall failure**, making the buckled plate element ineffective.
2. It forces **stress redistribution** to stiffer adjacent elements, lowering the section's load-carrying capacity.

### Critical Elastic Buckling Stress (Plate Theory)

```formula
f_{cr} = \frac{K\pi^2 E}{12(1-\mu^2)(b/t)^2}
\tau_{cr} = \frac{K\pi^2 E}{12(1-\mu^2)(d/t_w)^2}
\varepsilon = \sqrt{\frac{250}{f_y}}
```

- **$K$** = plate buckling constant (depends on edge support conditions & aspect ratio $a/b$).
- **$b, d$** = plate width / clear web depth; **$t, t_w$** = plate / web thickness.
- Notice **$f_{cr} \propto (t/b)^2$** — doubling plate thickness **quadruples** local buckling stress!
- **Deep insight:** Pure shear buckling ($\tau_{cr}$) is *fundamentally the same* compression buckling — pure shear creates **$45^\circ$ inclined diagonal compression** that pushes the thin web into diagonal waves/folds!

### Internal vs. Outstand Elements (Why Limits Differ!)

- **Internal element:** Supported along **both** longitudinal edges (e.g., web of an I-section, flanges & web of a closed box section). Because both edges hold it steady, it gets **higher** $w/t$ limits (e.g., `29.3ε`–`42ε` for flanges).
- **Outstand (outstanding) element:** Supported along **only one** longitudinal edge — the other edge is completely free to wave out of plane (e.g., flange overhang of an I-section, legs of an angle). Because one edge is free, it buckles much more easily and gets **strictly lower** $w/t$ limits (`8.4ε`–`15.7ε`).

### Complete `IS 800:2007` Table 2 — Limiting `w/t` Ratios

| Compression Element | Ratio | Class 1 (Plastic) | Class 2 (Compact) | Class 3 (Semi-Compact) |
| :--- | :---: | :---: | :---: | :---: |
| Outstand flange — **Rolled** | $b/t_f$ | `9.4ε` | `10.5ε` | `15.7ε` |
| Outstand flange — **Welded** | $b/t_f$ | `8.4ε` | `9.4ε` | `13.6ε` |
| Internal flange — comp. due to bending | $b/t_f$ | `29.3ε` | `33.5ε` | `42ε` |
| Internal flange — axial compression | $b/t_f$ | N/A | N/A | `42ε` |
| Web of I/H/box — NA at mid-depth | $d/t_w$ | `84ε` | `105ε` | `126ε` |
| Web of I/H/box — **generally** ($r_1 < 0$) | $d/t_w$ | `84ε/(1+r₁)` *(≤ 40ε)* | `105ε/(1+r₁)` | — |
| Web of I/H/box — **generally** ($r_2 < 0$) | $d/t_w$ | — | `105ε/(1+1.5r₁)` *(≤ 40ε)* | `126ε/(1+2r₂)` *(≤ 40ε)* |
| Web of I/H/box — axial compression | $d/t_w$ | N/A | N/A | `42ε` |
| Web of a channel | $d/t_w$ | `42ε` | `42ε` | `42ε` |
| Angle — compression due to bending *(both)* | $b/t, d/t$ | `9.4ε` | `10.5ε` | `15.7ε` |
| Single / separated double angle — axial *(all 3)* | $b/t, d/t, (b+d)/t$ | N/A | N/A | `15.7ε, 15.7ε, 25ε` |
| Outstand leg (back-to-back double angle / continuous contact) | $d/t$ | `9.4ε` | `10.5ε` | `15.7ε` |
| Stem of T-section (rolled or cut from I/H) | $D/t_f$ | `8.4ε` | `9.4ε` | `18.9ε` |
| Circular hollow tube — moment | $D/t$ | `42ε²` | `52ε²` | `146ε²` |
| Circular hollow tube — axial compression | $D/t$ | N/A | N/A | `88ε²` |
| Rectangular hollow section (RHS) — flange | $b/t$ | `29.3ε` | `33.5ε` | `42ε` |
| RHS — web (NA mid-depth) | $d/t$ | `67.1ε` | `84ε` | `125.9ε` |
| RHS — web (generally) | $d/t$ | `64ε/(1+0.6r₁)` *(< 40ε)* | `84ε/(1+r₁)` *(< 40ε)* | `125.9ε/(1+2r₂)` *(< 40ε)* |

*(Note: **Welded** outstands have stricter limits than **rolled** ones — `8.4/9.4/13.6ε` vs `9.4/10.5/15.7ε` — because welding introduces higher residual stresses and initial imperfections!)*

```aside
label: Minimum thickness rule (IS 800 practice).
tone: warn
IS 800:2007 gives no strict minimum thickness clause, but design practice mandates **6 mm** for main members and **5 mm** for secondary members — plus an extra **+1.5 mm** allowance when steel contacts water/soil or undergoes alternate wetting and drying.
```

```summary
Local buckling is prevented by thickening plate elements so every w/t ratio stays inside its target class limit — and note circular tubes scale with ε², not ε!
```

## 4. The 4 Classes of Cross-Sections (Moment–Rotation Curve)

Why can't we run plastic design on every steel beam? Because plastic analysis assumes the first yielded cross-section behaves like a **ductile hinge** — holding its full plastic moment $M_p$ while rotating smoothly so other parts of the frame can pick up extra load! If a thin flange buckles *during* that rotation, the moment drops suddenly.

```figure
id: steel_moment_rotation_classes
caption: Moment–rotation (M–θ) behavior separating Plastic (Class 1), Compact (Class 2), Semi-Compact (Class 3), and Slender (Class 4).
```

| Class | Name | Stress Distribution | Moment Capacity ($M_d$) | Ductility / Hinge Rotation | Primary Design Method |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **1** | **[[Plastic Section]]** | Fully rectangular ($f_y$) | $Z_p f_y$ | Forms hinge **WITH** full rotation capacity | **Plastic analysis & design** (indeterminate frames!) |
| **2** | **[[Compact Section]]** | Fully rectangular ($f_y$) | $Z_p f_y$ | Reaches $M_p$, **inadequate** rotation (buckles early) | All standard structural elements *(not plastic mechanisms)* |
| **3** | **[[Semi-Compact Section]]** | Triangular (elastic) | $Z_e f_y$ | Extreme fiber reaches $f_y$; buckles before $M_p$ | **Elastic design** |
| **4** | **[[Slender Section]]** | Partial ($< f_y$) | $Z_{ee} f_y$ | Buckles **before** even extreme fiber yields | Cold-formed members *(deduct excess plate width!)* |

**Remember the governing rule:** Always classify **every compression element** (flange, web, angle leg) individually — the **worst (highest class number)** governs the entire cross-section!

### Step-by-Step Walkthrough — Classifying 4 Real Sections (`Fe410`)

For `Fe410`: $f_u = 410\text{ MPa}$, $f_y = 250\text{ MPa}$ ⇒ $\varepsilon = \sqrt{250/250} = \mathbf{1.0}$. *(Note: for rolled I-sections, outstand width is half the flange: $b = b_f/2$!)*

1. **`ISLB 350 @ 472 N/m`** ($b_f = 165$, $t_f = 11.4$, $h_1 = 288.3$, $t_w = 7.4\text{ mm}$):
   - Outstand flange: $\frac{b_f/2}{t_f} = \frac{82.5}{11.4} = \mathbf{7.24} < 9.4\varepsilon$ → **Class 1 (Plastic)**.
   - Web (bending): $\frac{h_1}{t_w} = \frac{288.3}{7.4} = \mathbf{38.96} < 84\varepsilon$ → **Class 1 (Plastic)**.
   - **Verdict:** **Plastic (Class 1)**.

2. **`ISHB 400 @ 806 N/m`** ($b_f = 250$, $t_f = 12.7$, $h_1 = 340.1$, $t_w = 10.6\text{ mm}$):
   - Outstand flange: $\frac{250/2}{12.7} = \mathbf{9.84} \in (9.4\varepsilon, 10.5\varepsilon]$ → **Class 2 (Compact)**.
   - Web (bending): $\frac{340.1}{10.6} = \mathbf{32.09} < 84\varepsilon$ → **Class 1 (Plastic)**.
   - **Verdict:** Worst element governs ⇒ **Compact (Class 2)**!

3. **`ISMB 450 @ 710 N/m`** ($b_f = 150$, $t_f = 17.4$, $h_1 = 379.2$, $t_w = 9.4\text{ mm}$):
   - Outstand flange: $\frac{150/2}{17.4} = \mathbf{4.31} < 9.4\varepsilon$ → **Class 1 (Plastic)**.
   - Web (bending): $\frac{379.2}{9.4} = \mathbf{40.34} < 84\varepsilon$ → **Class 1 (Plastic)**.
   - **Verdict:** **Plastic (Class 1)**.

4. **`ISA 80 × 80 × 8`** ($b = d = 80$, $t = 8\text{ mm}$ — check *all 3* axial criteria / both bending criteria):
   - $b/t = 80/8 = \mathbf{10} < 10.5\varepsilon$ (Compact)
   - $d/t = 80/8 = \mathbf{10} < 10.5\varepsilon$ (Compact)
   - $(b+d)/t = 160/8 = \mathbf{20} < 25\varepsilon$ (passes axial Class 3 limit)
   - **Verdict:** **Compact (Class 2)**.

```aside
label: Common exam trap!
If a flange is Semi-Compact (Class 3) and the web is Plastic (Class 1), the section is **Semi-Compact (Class 3)** — and its moment capacity drops from Z_p f_y to Z_e f_y!
```

```summary
Three parameters control section class: (1) yield strength f_y (via ε), (2) web d/t_w, and (3) flange b/t_f. For Slender sections, deduct excess width instead of discarding the whole element.
```

## 5. All 7 Modes of Failure in Steel Beams

When you load a horizontal steel beam, it doesn't just fail in bending — it can fail in **7 distinct ways**, and a safe beam design checks every relevant mode:

```figure
id: steel_beam_bending_stages
caption: Progressive bending stress blocks at mid-span from elastic (below yield) → first yield (M_y) → partially plastic → fully plastic hinge (M_p).
```

1. **Bending (flexural yielding):** At the maximum-moment section, outer fibres yield first ($M_y$). Further loading drives yielding inward until the whole depth hits $f_y$ — forming a **plastic hinge** ($M_p$). Unloading from Stage 1/2 leaves the beam straight; unloading from Stage 3 leaves permanent set.
2. **Local flange buckling:** The **compression flange** (top flange in sagging) ripples laterally/vertically like a thin sheet before reaching $M_p$.
3. **Shear failure:** Near **supports** where shear force $V$ is huge, a thin web yields in shear and forms plastic hinges at the ends of the shear panel.
4. **Shear buckling:** If the web is *very* thin, the $45^\circ$ diagonal compression component of pure shear forces the web to **fold into diagonal buckles** before shear yielding.
5. **Web crushing & web buckling (bearing):** Under concentrated point loads or over end supports, extreme vertical compressive stress either **crushes (yields)** the web root immediately above the flange, or **buckles** the entire web column-style sideways.
6. **Lateral torsional buckling (LTB):** An I-beam is very stiff vertically ($I_z$) but flexible sideways ($I_y$). When the compression flange isn't restrained by a concrete slab or bracing, the beam **sways sideways AND twists** out of plane (classic failure of long unrestrained cantilevers!).
   - *Nominal torsional restraint at supports* is provided by connecting the **web** using **web cleat angles**, **end plates**, or **fin plates**.
7. **Excessive deflection (serviceability):** Even if the beam carries the load safely without collapsing, too much sagging cracks flooring/finishes and causes occupant discomfort.

```summary
Think by zone: Bending & LTB hit mid-span · Shear & Shear Buckling hit supports · Web Crushing/Buckling hit supports & point loads · Deflection governs serviceability!
```

## 6. Loads, Design Criteria & Limit State Design (LSD)

In structural engineering, loads are **actions** and the structure's response produces **reactions** (internal forces & moments).

| Action Type | Examples | Governing Indian Code |
| :--- | :--- | :--- |
| **Direct Action** *(forces applied directly)* | Dead Load (DL), Live/Imposed Load (LL), Wind Load (WL), Snow Load, Load Combinations | **`IS 875` Parts I – V** |
| **Direct Action (Seismic)** | Earthquake lateral ground-motion forces | **`IS 1893`** |
| **Indirect Action** *(induced deformations)* | Temperature change, differential support settlement, shrinkage/creep deformations | Included in analysis/combinations |

**Quick Wind-Speed Factors (`IS 875 Part 3`):**
- **$k_1$** = **Risk / probability factor** (depends on mean probable design life & hazard class).
- **$k_2$** = **Terrain, height & structure size factor**.
- **$k_3$** = **Topography factor** (hills, cliffs, ridges).

### Strength vs. Stiffness Design Criteria

Every structural design must satisfy **two** independent families of criteria:
- **Strength criteria (Limit State of Collapse):** Prevents yielding, buckling, fatigue, brittle fracture, and corrosion collapse. Design philosophies: *Working Stress Method (WSM)*, *Ultimate Load Method (ULM)*, and **Limit State Method (LSM)**.
- **Stiffness criteria (Limit State of Serviceability):** Keeps deflection, vibration, distortion, sagging, and ponding within comfortable, non-damaging limits under *working loads*.

### The Core Rule of [[Limit State Design]]

```formula
\text{Design Action } (\gamma_f \cdot \text{Characteristic Load}) \;\le\; \text{Design Strength } \left(\frac{f_k}{\gamma_m}\right)
```

- **Partial safety factor for loads ($\gamma_f$):**
  - Strength limit state (collapse): e.g., `1.5` for DL+LL combinations (amplifies uncertain loads).
  - **Serviceability limit state:** **`γ_f = 1.0`** (checked under unfactored working loads!).
- **Why LSD beats WSM (Advantages):** Recognizes that loads and material strengths are **random variants**; applies **different weightages/safety factors** to different load types (DL vs LL vs WL) and failure modes (yielding vs rupture).
- **Disadvantage:** More complex theory raises the likelihood of **design calculation errors** compared to WSM.
- **Note on `IS 800:2007`:** Primarily based on **Limit State Method (LSM)**, yet it **still retains the Working Stress Design (WSD)** approach as an optional chapter.

```summary
Never forget: a steel member passing Strength check (collapse) is NOT complete until it also passes Serviceability check (deflection, vibration, γ_f = 1.0), plus overturning/sway stability!
```
