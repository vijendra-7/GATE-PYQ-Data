## 1. Rivets, Bolts & Joint Types

Riveted connection design uses the **gross (hole) diameter**, whereas bolted connection design uses the **nominal bolt diameter** `d`.

- **Rivets:** Mild-steel rivets follow `IS 1929:1982` & `IS 2155:1982`; high-tensile rivets follow `IS 1149:1982`. Max rivet grip length `≤ 4d` (longer grips add flexural stress). Nominal diameter is measured **cold**, before heating.
- **Hot-driven vs Cold-driven:** Hot-driven rivets fill the hole plastically and shrink on cooling (high clamping force, residual tension). Cold-driven rivets have higher material strength but lower clamping force.
- **Bolt grade `x.y`:** `f_ub = 100x` MPa and `f_yb = 0.1y · f_ub` (e.g., Grade `4.6` → `400 / 240 MPa`; `6.8` → `600 / 480 MPa`; `8.8` → `800 / 640 MPa`; `10.9` → `1040 / 940 MPa`; `12.9` → `1220 / 1100 MPa`).

```figure
id: steel_lap_vs_butt
caption: Lap joints carry single shear with eccentricity bending; double-cover butt joints carry concentric double shear with zero eccentricity.
```

| Hole Type (IS 800 Table 19) | Clearance Formula (`M16` example) | Standard Hole Dia `d₀` |
| :--- | :--- | :--- |
| **Standard (STD)** | `d + 2` → `18 mm` | `12–14 mm`: `d + 1 mm` |
| **Oversized (OVS)** | `d + 4` → `20 mm` | `16–24 mm`: `d + 2 mm` |
| **Short-slotted (SSL)** | `d + 6` → `22 mm` length | `> 24 mm`: `d + 3 mm` |
| **Long-slotted (LSL)** | `2.5d × (d+2)` → `40 × 18 mm` | Net area `A_nb ≈ 0.78 A_sb` |

**Common bolt root areas (`A_nb`, mm²):** `M12: 84.3` · `M16: 157` · `M20: 245` · `M22: 303` · `M24: 353` · `M27: 459` · `M30: 561` · `M36: 817`.

```aside
label: Bearing vs HSFG.
Ordinary (black/snug-tight) bolts transfer load by **shear + bearing** after slip; [[HSFG Bolt]]s (`8.8S`, `10.9S`) are tightened to proof load via **turn-of-nut**, **torque-control**, or **load-indicating washers** (`0.4 mm` feeler gauge) and transfer load by **friction** → higher fatigue strength, less net-section load, and zero service slip.
```

```summary
Drilled holes are always preferred over punched holes because punching reduces ductility and toughness, raising brittle fracture risk.
```

## 2. Failure Modes & Joint Specifications

Six bolted-joint failure modes:
1. **Bolt shear** (single plane in lap, double plane in double-cover butt).
2. **Bolt bearing** *(rare — occurs only when very low-grade bolts join very high-grade plates)*.
3. **Plate bearing / shear tear-out / splitting** (avoided economically by increasing **end distance**).
4. **Bolt tension** (fracture at root area `A_nb`, amplified by prying on flexible flanges).
5. **Plate tearing / yielding** (gross-area yielding or net-section rupture).
6. **[[Block Shear]]** (combined shear on one plane + tension on the perpendicular plane).

```figure
id: steel_bolt_pitch_layout
caption: Pitch (p ∥ P), end distance (∥ P), gauge (g ⊥ P), edge distance (e ⊥ P), and staggered net-width zigzag path.
```

| Specification | IS 800:2007 Limit |
| :--- | :--- |
| **Min pitch (`p_min`)** | `2.5 d` |
| **Max pitch (tension / compression)** | `min(16t, 200 mm)` / `min(12t, 200 mm)` |
| **Max pitch (any two adjacent bolts)** | `min(32t, 300 mm)` |
| **Edge-line max pitch (Cl. 10.2.3.3)** | `min(100 + 4t, 200 mm)` |
| **Min edge / end distance** | `1.7 d₀` *(sheared/hand flame)* · `1.5 d₀` *(rolled/sawn/machine)* |
| **Max edge distance** | `12 t ε` where `ε = √(250 / f_y)` |
| **Tacking bolts (plates)** | `≤ min(32t, 300 mm)` · **Weather:** `≤ min(16t, 200 mm)` |
| **Tacking bolts (T / angle / channel)** | `600 mm` *(comp)* · `1000 mm` *(tension)* |

- **Stagger bonus:** For staggered bolts with `g ≤ 75 mm`, pitch limits in tension/compression/edge-line increase by **+50%** (capped at `32t` or `300 mm`).
- **Diamond pattern advantage:** Standard `1–2–3` diamond deducts only **1 hole** at the main plate's outermost critical section (maximizing efficiency); `1–2–2–1` protects both main and cover plates.
- **Unwin's formula:** Empirical nominal rivet diameter `φ = 6.04 √t` (`t` in mm).
- **Table 2.5 quirk:** For a `12 mm` bolt (`d₀ = 13`), standard handbooks print `20 / 19 mm` min edge distance vs strict formula values `1.7×13 = 22.1 / 1.5×13 = 19.5 mm`.

```summary
Combination of fasteners (Cl. 10.1.5): design one type for full load — **exception:** HSFG bolts may share with welds if fully tightened BEFORE welding.
```

## 3. Bearing-Type Strength & Reduction Factors

Partial safety factors: **`γ_mb = 1.25`** (bolt material), **`γ_m0 = 1.1`** (yielding), **`γ_m1 = 1.25`** (rupture).

```formula
V_{dsb} = \frac{f_{ub}}{\sqrt{3}\,\gamma_{mb}}(n_n A_{nb} + n_s A_{sb})\beta_{lj}\beta_{lg}\beta_{pkg}
V_{dpb} = 2.5\,k_b\,d\,t\,\frac{f_u}{\gamma_{mb}}
k_b = \min\!\left(\frac{e}{3d_0},\;\frac{p}{3d_0}-0.25,\;\frac{f_{ub}}{f_u},\;1.0\right)
T_{nb} = 0.9\,f_{ub}\,A_{nb} \le f_{yb}\,A_{sb}\,\frac{\gamma_{mb}}{\gamma_{m0}}
T_{db} = \frac{T_{nb}}{\gamma_{mb}}
```

| Reduction Factor | Trigger | Formula & Limits |
| :--- | :--- | :--- |
| **[[Long Joint]] (`β_lj`)** | `l_j > 15d` | `1.075 − 0.005 (l_j / d)` ∈ `[0.75, 1.0]` |
| **Large Grip (`β_lg`)** | `l_g > 5d` | `8d / (3d + l_g)` · `β_lg ≤ β_lj` · `l_g ≤ 8d` |
| **Packing Plate (`β_pkg`)** | `t_pkg > 6 mm` | `1 − 0.0125 t_pkg` |

- **Plate tension:** Rupture `T_dn = 0.9 A_n f_u / γ_m1`; Yielding `T_dg = A_g f_y / γ_m0`; staggered net area `A_n = [B − n d₀ + Σ(p_i² / 4g_i)] · t`.
- **Joint efficiency:** `η = (Strength of joint / Strength of solid plate) × 100`.

```aside
label: Design check reminder.
tone: warn
Always compare **factored shear** against design strength: $V_{sb} \le V_{dsb}$ and $V_{sb} \le V_{dpb}$ (do not mix up nominal $V_{nsb}$ / $V_{npb}$ with factored load $V_{sb}$).
```

```summary
Long joints suffer non-uniform elastic shear distribution — end bolts take excess load and fail progressively ("unbuttoning").
```

## 4. Verified Worked Examples (2.1 – 2.3)

### Example 2.1 · Lap Joint (`300 × 8 mm`, Fe410, M20 Gr 4.6, `160 kN` working)
- Factored load `P = 1.5 × 160 = 240 kN`, `A_nb = 245 mm²`.
- Single shear: `V_dsb = 245 × 400 / (√3 × 1.25) = 45.26 kN` → `n = 240 / 45.26 = 5.3` → **6 bolts**.
- Equating per-pitch plate tearing gives `p = 60.33 mm` → adopt **`p = 65 mm`**, `e = 85 mm`.
- Bearing check: `k_b = min(85/66, 65/66 − 0.25, 400/410, 1.0) = 0.735` → `V_dpb = 96.43 kN > 45.26 kN` ✓ (shear governs).

### Example 2.2 · Diamond Double-Cover Butt (`210 × 10 mm`, Fe410, `435 kN` factored)
- Double shear: `V_dsb = 2 × 45.26 = 90.53 kN`.
- `e = 33, p = 55` → `k_b = min(0.5, 0.583, 0.976, 1.0) = 0.5` *(since `55/66 − 0.25 = 0.583`)*.
- Bearing: `V_dpb = 2.5 × 0.5 × 20 × 10 × 410 / 1.25 = 82.0 kN` (**governs!**) → `435 / 82 = 5.3` → **6 bolts** (`1–2–3` diamond).
- Main plate (1 hole): `T_dn1 = 554.98 kN > 435 kN`; cover plates (3 holes, `t = 20 mm`): `T_dn2 = 850.18 kN > 435 kN` ✓.

### Example 2.3 · Butt Joint with Packing (`20 & 12 mm` plates, `8 mm` covers, `600 kN`)
- `t = min(20, 12, 16) = 12 mm`; packing `t_pkg = 20 − 12 = 8 mm > 6 mm` → `β_pkg = 1 − 0.0125(8) = 0.9`.
- Reduced double shear: `V_dsb = 90.53 × 0.9 = 81.48 kN` → `600 / 81.48 = 7.4` → **8 bolts**.
- Pitch `68` → adopt **`p = 70 mm`**; `k_b = 0.5` → `V_dpb = 98.4 kN > 81.48 kN` ✓.

```summary
Always use **t = min(main plate(s), Σ cover plates)** when computing bolt bearing strength.
```

## 5. Combined Tension/Shear & HSFG Connections

```formula
\left(\frac{V_{sb}}{V_{db}}\right)^2 + \left(\frac{T_b}{T_{db}}\right)^2 \le 1.0
V_{dsf} = \frac{\mu_f\,n_e\,K_h\,F_0}{\gamma_{mf}}
F_0 = 0.7\,f_{ub}\,A_{nb}
```

```figure
id: steel_hsfg_load_deform
caption: HSFG load–deformation curve — friction prevents slip at service loads; after major slip, bearing & shear govern.
```

- **Hole factor `K_h`:** `1.0` (clearance) · `0.85` (oversized, short-slotted, long-slotted ⊥ load) · `0.7` (long-slotted ∥ load).
- **Safety factor `γ_mf`:** `1.1` (service load) · `1.25` (ultimate load).
- **Key [[Slip Factor]] (`μ_f`) values:** untreated `0.20` · clean mill scale `0.33` · sand blasted `0.48` · grit blasted `0.50` · sand blasted light rust `0.52` · hot-dip galvanized / red lead painted `0.10`.
- **Table 2.6 proof loads (`F₀`, kN):** `M12: 47.2/61.3` · `M16: 87/114` · `M20: 137/178` · `M22: 169/220` · `M24: 197/256` · `M27: 257/334` · `M30: 314/408` · `M36: 457/595` *(8.8S / 10.9S)*.

```quiz
q: Q1 — 6 HSFG M20 Gr 8.8 bolts (clearance hole, μ_f = 0.3) in double-cover butt joint at ultimate load. Total shear capacity?
a | 263.47 kN | Incorrect n_e or missed factor.
*b | 395.21 kN | Correct! F₀ = 0.7×800×245.04 = 137.23 kN, n_e = 2, γ_mf = 1.25 ⇒ 6×(0.3×2×1.0×137.23/1.25) = 395.21 kN.
c | 449.10 kN | Uses γ_mf = 1.1 (service load) instead of 1.25 (ultimate load)!
d | 197.60 kN | Uses n_e = 1 (single shear) instead of n_e = 2 (double-cover butt).
```

```quiz
q: Q2 — A bolt carries shear 30 kN and tension 25 kN. Shear strength is 45 kN. Minimum design tensile strength T_db?
a | 15 kN | Fails interaction check.
b | 23 kN | (30/45)² + (25/23)² = 1.63 > 1 — unsafe!
*c | 34 kN | Correct! T_db ≥ 25 / √(1 − (30/45)²) = 33.54 kN ≈ 34 kN.
d | 42 kN | Safe, but higher than the required minimum.
```

```summary
HSFG design tensile capacity uses $T_{nf} = 0.9 f_{ub} A_{nb} \le f_{yb} A_{sb}(\gamma_{mf}/\gamma_{m0})$ and $T_{df} = T_{nf}/\gamma_{mf}$.
```

## 6. Prying Action & Pin Connections

**[[Prying Action]]** adds an extra tensile force `Q` to bolts when a flexible connected flange bends outward under tension (`T = T_e + Q`). Thick or stiffened flanges eliminate prying.

```figure
id: steel_prying_action_fbd
caption: Flexible T-hanger flange generates prying force Q at flange tips (T = T_e + Q); stiff flange keeps Q ≈ 0.
```

```formula
Q = \frac{l_v}{2l_e}\left[T_e - \frac{\beta\,\eta\,f_0\,b_e\,t^4}{27\,l_e\,l_v^2}\right]
l_e = \min\!\left(\text{end},\;1.1\,t\sqrt{\frac{\beta f_0}{f_y}}\right)
```

where `β = 1` (pretensioned) or `2` (non-pretensioned), `η = 1.5` (LSD), `b_e` = effective width per bolt pair.

### [[Pin Connection]] (Mild Steel, `9–330 mm` dia · Flexure Most Critical!)

| Capacity | Rotation NOT Required / Fixed | Rotation / Removable |
| :--- | :---: | :---: |
| **Shear** | `0.6 f_yp A` | `0.5 f_yp A` |
| **Bearing** | `1.5 f_yp d t` | `0.8 f_yp d t` |
| **Flexure (`M`)** | `1.5 f_yp Z` | `f_yp Z` |

```formula
d = \left(\frac{21.33\,M_u}{\pi\,f_{yp}}\right)^{1/3}
```

```summary
Non-removable pin diameter is sized from bending ($M_u = 1.5 f_{yp} Z$) first, then checked for shear and bearing.
```

## 7. Interactive Numeric Drills

```quiz
q: Q3 — Lap joint (12 & 20 mm Fe410 plates), factored 70 kN, M16 Gr 4.6 (A_nb = 157 mm², e = 30, p = 40). Bolts needed?
a | 1 | Far below 70 kN capacity.
b | 2 | 2 × 29.01 = 58.0 kN < 70 kN — insufficient.
*c | 3 | Correct! V_dsb = 29.01 kN < V_dpb = 77.26 kN (k_b = 0.491). n = 70/29.01 = 2.41 → 3 bolts.
d | 4 | Safe, but 3 already suffices.
```

```quiz
q: Q4 — 16 mm plate between two 10 mm covers, 20 mm bolts (shank shear, f_u = 400 MPa, k_b = 1). Bolt value?
a | 58.04 kN | Single shear — missed the second shear plane!
*b | 116.08 kN | Correct! Double shank shear = 2×(π/4×20²)×400/(√3×1.25) = 116.08 kN < bearing 256 kN.
c | 128.00 kN | Not the governing capacity.
d | 256.00 kN | Bearing capacity — shear governs!
```

```quiz
q: Q5 — If rivet-hole diameter / pitch = 0.25, the tearing efficiency is:
a | 25% | 25% is the fraction of strength LOST, not efficiency.
b | 50% | Incorrect.
*c | 75% | Correct! η = 1 − d_h/p = 1 − 0.25 = 75%.
d | 85% | Incorrect.
```

```quiz
q: Q6 — Max 16 mm bolts in one row on a 200 mm wide flat strip (d₀ = 18, p_min = 40, e_min = 27)?
a | 2 | Too few.
b | 3 | Check: 2(27) + 3(40) = 174 ≤ 200 mm fits 4 bolts.
*c | 4 | Correct! 2(27) + (n−1)40 = 200 ⇒ n = 4.65 → 4 bolts.
d | 5 | Needs 54 + 160 = 214 mm > 200 mm.
```

```summary
Quick checks: 4 bolts × 60 kN on a 250 kN plate ⇒ η = 240/250 = **96%** · Unwin's diameter for t = 25 mm ⇒ 6.01√25 = **30.05 mm**.
```

## 8. High-Yield Conceptual Traps & Practice

```quiz
q: Q7 — Which statements about tacking bolts are CORRECT? (1) Max pitch in line ≤ min(32t, 300 mm). (2) Exposed to weather ≤ max(24t, 200 mm). (3) Comp. members ≤ 600 mm. (4) Tension members ≤ 1000 mm.
a | 1, 2, 3 and 4 | Statement 2 is wrong — exposed plates use min(16t, 200 mm), NOT max(24t, 200 mm).
b | 1, 2 and 3 | Statement 2 is false and statement 4 (1000 mm tension) IS true.
*c | 1, 3 and 4 | Correct! Weather-exposed plates tighten the limit to min(16t, 200 mm).
d | 1 and 3 | Statement 4 (1000 mm for tension members) is also correct.
```

```quiz
q: Q8 — In a multi-fastener double-cover butt joint loaded axially, how is load shared among the fasteners?
a | In elastic theory all fasteners carry equal forces | False — elastic shear distribution concentrates load on the outer fasteners.
*b | In plastic theory all fasteners carry equal forces | Correct! Ductile yielding redistributes load so all fasteners reach capacity equally at collapse.
c | Equal in both elastic and plastic theories | Only plastic theory gives equal sharing (elastic overloads end fasteners).
d | In plastic theory outer fasteners carry more | Backwards — that describes elastic theory before yielding.
```

```quiz
q: Q9 — Bearing failure in bolts themselves is practically possible ONLY if:
a | Low-grade bolts & low-grade plates | Both yield together; typically plate bearing governs first.
b | Low-grade plates & high-grade bolts | Plate crushes immediately — bolt stays intact.
*c | Very low-grade bolts & very high-grade plates | Correct! Only then is bolt bearing weaker than plate bearing (rare in practice).
d | Very high-grade bolts & very high-grade plates | Both resist bearing well; shear or tearing governs.
```

| Exam Concept | One-Line Rule to Remember |
| :--- | :--- |
| **HSFG at ultimate loads** | Can be designed as slip-resistant *or* bearing-type; after slip it acts as **bearing-type**. |
| **Hanger connection** | Classic **tension** connection (watch for prying action!). |
| **Rivets through > 2 shear planes** | Legacy IS 800:1984 trap caps rivet shear strength at **double shear** (`2×`). |
| **Splitting failure** | Avoided economically by increasing **end distance**. |
| **Packing rivets rule (WSM)** | Increase rivets by **`2.5%` per `2 mm`** of packing above `6 mm`. |
| **Nominal rivet diameter** | Measured **cold** before heating (not after heating!). |
| **Black bolt properties** | `A_nb/A_sb ≈ 0.78` and proof stress `f_0 = 0.7 f_ub` (black bolts are *not* G-grade). |
| **Worked design benchmarks (WSM)** | Diamond butt (`500 kN`): `6` rivets (`1–2–3`), `η = 90.6%` · Staggered `ISA 150×75×12`: `304 kN`. |

```summary
End of Chapter 2! Open the Short Note for every bolt, HSFG, prying, and pin formula on one page.
```
