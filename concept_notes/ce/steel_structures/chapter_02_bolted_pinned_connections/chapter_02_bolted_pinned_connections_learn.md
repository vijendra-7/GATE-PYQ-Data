## 1. Riveted Connections — Foundations & Terminology

Steel buildings aren't carved from one giant block — they're built from plates, angles, beams, and columns joined together by **connections**. Historically, **rivets** came first; today, **bolts** and **welds** dominate, though old bridges and GATE/ESE questions still test rivets heavily!

A **rivet** is a mild-steel rod with a preformed head (snap, pan, pan countersunk, or round countersunk) and a cylindrical **shank**. You heat it glowing red, insert it through aligned plate holes, and hammer a second head on the far side.

- **Nominal diameter ($\phi$):** diameter of the **unheated (cold)** rivet shank before driving. *(Measured cold — classic exam trap!)*
- **Gross diameter ($d$ or $d'$):** diameter of the **rivet hole** (when driven hot, the rivet expands plastically to fill the hole completely!).
- **Grip length:** distance between the undersides of the two heads (total thickness of connected plies). **Max rivet grip length $\le 4\phi$** — longer grips bend inside the hole, adding unwanted **flexural stress** on top of shear and bearing.

| Rivet Driving Type | How It Works | Key Trade-off |
| :--- | :--- | :--- |
| **Hot-driven** *(shop or field)* | Heated uniformly (`Cl. 17.4.1`), fills hole plastically, **shrinks on cooling** | High **clamping force** (plate compression) + unknown residual shank tension |
| **Cold-driven** | Driven at room temperature | **Higher material strength** than hot-driven, but lower clamping force (no shrinkage) |
| **Hand-driven** | Small diameters hammered manually | Less uniform compaction than power-driven shop/field rivets |

- **Indian standards (`IS 800:2007 Cl. 2.3`):** Mild-steel rivets follow `IS 1929:1982` & `IS 2155:1982`; high-tensile rivets follow `IS 1149:1982`.
- **Site rules:** For multi-rivet joints, place a **service bolt** in every 3rd or 4th hole (`Cl. 17.4.2`) to hold plates tight before riveting. Cut out and replace any loose, burnt, or defective rivets before loading (`Cl. 17.4.4`).
- **4 Rivet Patterns:** *Chain*, *Diamond*, *Staggered Chain*, *Staggered Diamond*.
- **Design diameter distinction:** **Riveted** design uses the **gross (hole) diameter**; **bolted** design uses the **nominal bolt diameter**! Pitch and edge rules are identical.

```aside
label: Reading rivet drawing symbols.
**Open circle** = shop rivet · **Solid black circle** = field rivet. Adding 4 outer diagonal ticks = countersunk (CSK) near side · inner `×` = CSK far side · protruding `×` = CSK both sides.
```

```summary
Nominal diameter is measured COLD; hot-driven rivets shrink to clamp plates and fill the hole, so design uses the gross (hole) diameter.
```

## 2. Bolted Connections — Types, Grades, Holes & HSFG Bolts

Why did **bolts** replace rivets almost everywhere? Bolts install faster, quieter, with less skilled labour, require no heating equipment, allow easy disassembly/inspection, and — in **high-strength friction-grip (HSFG)** form — deliver far higher clamping force and fatigue life!

### Washers, Hole Making & Classification

- **Steel washers (`Cl. 17.5.1`):** Placed under the head and/or nut to spread clamping pressure uniformly and prevent **threads from entering the bearing thickness/shear plane** unless explicitly accounted for.
- **Drilled vs. Punched holes:** Punching is faster and cheaper, **but** tears the steel grain around the rim — lowering ductility and toughness and increasing brittle fracture risk. **Drilled holes are always preferred!**
- **3 ways to classify bolted connections:**
  1. *By load line:* **Concentric** (passes through CG — axial members) vs. **Eccentric** (misses CG — brackets, moment-resisting & seat connections).
  2. *By force type:* **Tension** (hanger), **Shear** (lap/butt), **Combined Shear + Tension** (inclined bracing to column bracket).
  3. *By transfer mechanism:* **Bearing-type** (slip-type) vs. **Friction-type** (slip-critical / non-slip).

### Ordinary (Unfinished / Black) Bolts & Property Classes

- Low-carbon/mild steel, square or hexagonal head (hex gives better grip and less turning space; square costs less). Used for static loads & secondary members (purlins, bracings) — *not* impact, vibration, or fatigue. Tightened with spud wrenches to the **snug-tight** condition. Prevent loosening with a **castellated nut + cotter pin**.
- **Decoding property class `x.y`:**
  - **$x$** $\approx \frac{1}{100} f_{ub}$ (MPa) ⇒ **$f_{ub} = 100x$ MPa**
  - **$0.y$** $\approx \frac{f_{yb}}{f_{ub}}$ ⇒ **$f_{yb} = 0.1y \cdot f_{ub}$**
  - *(Check Grade `4.6`: $f_{ub} = 400\text{ MPa}$, $f_{yb} = 0.6 \times 400 = 240\text{ MPa}$. Check Grade `6.8`: $f_{ub} = 600\text{ MPa}$, $f_{yb} = 0.8 \times 600 = 480\text{ MPa}$.)*

| Grade | Min $f_{yb}$ (MPa) | Min $f_{ub}$ (MPa) | Min Elong. % |
| :---: | :---: | :---: | :---: |
| `3.6` | 180 | 330 | 25 |
| **`4.6`** *(common)* | **240** | **400** | 22 |
| `4.8` | 320 | 420 | 14 |
| `5.6` | 300 | 500 | 20 |
| `5.8` | 400 | 520 | 10 |
| `6.8` | 480 | 600 | 8 |
| **`8.8`** *($d<16$ / $d>16$)* | **640 / 660** | **800 / 830** | 12 |
| `9.8` | 720 | 900 | 10 |
| **`10.9`** | **940** | **1040** | 9 |
| `12.9` | 1100 | 1220 | 8 |

### Net Tensile Area (`A_nb`) & Bolt Hole Clearances (`IS 800 Table 19`)

| Bolt Size $d$ (mm) | 12 | 16 | 20 | 22 | 24 | 27 | 30 | 36 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Root area $A_{nb}$ (mm²)** | 84.3 | 157 | 245 | 303 | 353 | 459 | 561 | 817 |
| **Shank area $A_{sb}$ (mm²)** | 113 | 201 | 314 | 380 | 452 | 572 | 706 | 1017 |
| **Standard hole $d_0$ (mm)** | 13 | 18 | 22 | 24 | 26 | 30 | 33 | 39 |

- **Fallback root area (`IS 1367 Part 1`):** **$A_{nb} \approx 0.78 \times \frac{\pi}{4} d^2 = 0.78\,A_{sb}$**.
- **Hole types (illustrated for `M16`):** Standard (`d + 2 = 18 mm`) · Oversized (`d + 4 = 20 mm`) · Short-slotted (`d + 6 = 22 mm` length) · Long-slotted (`2.5d = 40 mm` length × `18 mm` width).

### [[HSFG Bolt]]s — High-Strength Friction-Grip (`IS 3757`, `IS 4000`)

Quenched-and-tempered alloy/medium-carbon steel (`8.8S`, `10.9S`; `S` = high strength) with hard carburized steel washers, tightened to **proof load** ($\ge 2\times$ ordinary bolts) so **friction** between faying surfaces resists slip:
- **3 Tightening Methods:** (1) **Turn-of-nut (part-turning)** — snug + half turn, (2) **Torque-control** wrench, (3) **Load-indicating washers** (crushed projections checked with a **`0.4 mm` feeler gauge**).
- **Advantages over black bolts:** zero slip at service load, **much higher fatigue strength**, uniform tension prevents loosening under vibration, **less load passes through net section at bolt hole** (friction acts outside the hole!), quieter, fewer bolts needed.
- **Typical Slip Factor [[Slip Factor]] ($\mu_f$) — `Table 2.4`:**
  - Untreated: **`0.20`** · Hot-dip galvanized / red lead painted: **`0.10`** · Zinc spray metallized (50–70 μm): **`0.25`**
  - Ethylzinc / alcalizinc silicate coat: **`0.30`** · Clean mill scale: **`0.33`**
  - Sand blasted: **`0.48`** · Grit/shot blasted (no pitting) / aluminium spray: **`0.50`** · Sand blasted after light rusting: **`0.52`**.

```summary
WSM bonus note: permissible stresses in steel & connections increase by +33.33% for wind load and +25% for earthquake load!
```

## 3. Lap vs. Butt Joints, Failure Modes & Specifications

```figure
id: steel_lap_vs_butt
caption: Lap joints have eccentricity e producing bending & single shear; double-cover butt joints are collinear with zero eccentricity & double shear.
```

- **Lap joint:** Plates overlap one on top of the other → **1 shear plane** (single shear, $V = P$). Because the two forces are offset by plate thickness, they create a **bending couple ($P \cdot e$)**! **Min overlap (`Cl. 10.5.1.2`):** $\max(4t_{\text{thinner}},\; 40\text{ mm})$.
- **Single-cover butt joint:** Main plates butt end-to-end with one cover plate → still single shear with eccentricity!
- **Double-cover butt joint:** Main plates butt with cover plates on **both** faces → **zero eccentricity (no bending)** and **2 shear planes** (double shear, $V = P/2$ each)!

### All 6 Failure Modes of a Bolted Joint

Think about pulling two bolted steel plates apart until something breaks — what can give way first?
1. **Bolt shear failure:** Shank slices cleanly along 1 plane (lap) or 2 planes (double-cover butt).
2. **Bolt bearing (crushing) failure:** Bolt shank itself gets squashed — **rare**, happens only if **very low-grade bolts** join **very high-grade plates**!
3. **Plate bearing / shear tear-out / splitting failure:** Plate metal crushes in front of the bolt or tears out toward the free end. *Economical fix for splitting:* **increase end distance**!
4. **Bolt tension failure:** Bolt snaps at its weakest section (root area $A_{nb}$), amplified by prying on flexible flanges.
5. **Plate tension failure:** Gross-section yielding ($A_g$) or net-section tearing rupture ($A_n$) across a line of bolt holes.
6. **[[Block Shear]] failure:** A whole rectangular chunk tears out of the plate/gusset via **shear along one plane + tension along the perpendicular plane** (high risk with high-strength bolts, few bolts, or short end distance).

### Joint Geometry & `IS 800:2007` Spacing Limits

```figure
id: steel_bolt_pitch_layout
caption: Pitch (p ∥ load), End distance (∥ load), Gauge (g ⊥ load), Edge distance (e ⊥ load), and staggered zigzag net-width path.
```

| Rule | `IS 800:2007` Limit | Why It Exists |
| :--- | :--- | :--- |
| **Min pitch ($p_{\min}$)** | **`2.5 d`** *(nominal dia)* | Prevents bearing failure between holes, washer overlap & tear-out |
| **Max pitch — Tension** | `min(16t, 200 mm)` | Prevents gap opening, buckling/corrosion between plies |
| **Max pitch — Compression** | `min(12t, 200 mm)` | Stricter to prevent plate buckling between bolts! |
| **Butting face (comp.)** | `4.5d` for `1.5 × width` from face | Concentrates bearing transfer cleanly near end |
| **Max pitch — Any 2 adjacent** | `min(32t, 300 mm)` | Absolute global spacing cap |
| **Edge-line max pitch (`Cl. 10.2.3.3`)** | `min(100 + 4t, 200 mm)` | Keeps free plate edges sealed tightly together |
| **Staggered bonus ($g \le 75\text{ mm}$)** | **+50%** on T/C/edge pitch *(capped at `32t` / `300 mm`)* | Zigzag keeps plies tightly stitched |
| **Min edge / end distance** | **`1.7 d₀`** *(sheared/hand flame)* · **`1.5 d₀`** *(rolled/sawn/machine)* | Prevents end tear-out / splitting (smooth edges crack less!) |
| **Max edge distance** | **`12 t ε`** where $\varepsilon = \sqrt{250/f_y}$ | Prevents edge curling, moisture ingress & rust |
| **Tacking / Stitch bolts (plates)** | `≤ min(32t, 300)` · **Weather:** `≤ min(16t, 200)` | Non-load-carrying bolts keeping plates acting in unison |
| **Tacking bolts (T/angle/ch.)** | **`600 mm`** *(comp)* · **`1000 mm`** *(tension)* | Prevents local separation of back-to-back sections |

- **Unwin's formula (empirical rivet size):** $\phi = 6.04\sqrt{t}$ ($t$ in mm).
- **Combination of fasteners (`Cl. 10.1.5`):** Design one fastener type to carry the **entire load**. *Sole exception:* fully tensioned HSFG bolts may share load with welds if bolts are fully tightened **before** welding.

```summary
Memorize the 3-way pitch pattern: 12t (comp) · 16t (tension & weather tacking) · 32t (global max & normal tacking) — capped at 200 / 200 / 300 mm!
```

## 4. Bearing-Type Design Formulas & Worked Examples (2.1 – 2.3)

All `IS 800:2007` partial safety factors for bearing-type joints: **$\gamma_{mb} = 1.25$** (bolt), **$\gamma_{m0} = 1.1$** (yielding), **$\gamma_{m1} = 1.25$** (ultimate rupture).

```formula
V_{dsb} = \frac{f_{ub}}{\sqrt{3}\,\gamma_{mb}}(n_n A_{nb} + n_s A_{sb})\beta_{lj}\beta_{lg}\beta_{pkg}
V_{dpb} = 2.5\,k_b\,d\,t\,\frac{f_u}{\gamma_{mb}}
k_b = \min\!\left(\frac{e}{3d_0},\;\frac{p}{3d_0}-0.25,\;\frac{f_{ub}}{f_u},\;1.0\right)
T_{nb} = 0.9\,f_{ub}\,A_{nb} \le f_{yb}\,A_{sb}\,\frac{\gamma_{mb}}{\gamma_{m0}}
T_{db} = \frac{T_{nb}}{\gamma_{mb}}
```

- **Why $\sqrt{3}$?** Von Mises shear-yield criterion relates pure shear strength to tensile strength: $\tau_u = f_u / \sqrt{3}$.
- **Why $n_n A_{nb} + n_s A_{sb}$?** Threads cutting across a shear plane reduce cross-section to root area $A_{nb}$; plain shank keeps full area $A_{sb}$. *(Assuming threads in the shear plane is always conservative!)*
- **What thickness $t$ in $V_{dpb}$?** Aggregate thickness of connected plates bearing in the **same direction** — in a double-cover butt joint, take **$t = \min(t_{\text{main}},\; \Sigma t_{\text{cover}})$**!
- **Plate tensile capacity & Net Area:**
  - Chain: $A_n = (B - n d_0) t$ · Staggered zigzag: **$A_n = \left[B - n d_0 + \sum \frac{p_i^2}{4g_i}\right] t$**
  - Rupture: $T_{dn} = 0.9 A_n \frac{f_u}{\gamma_{m1}}$ · Gross yield: $T_{dg} = A_g \frac{f_y}{\gamma_{m0}}$
  - **Efficiency:** $\eta = \frac{\text{Joint Strength}}{\text{Solid Plate Strength}} \times 100\%$ *(simplified tearing efficiency: $1 - d_0/p$)*.
- **Diamond pattern intuition:** Standard `1–2–3` diamond puts only **1 hole** at the main plate's outermost section (maximizing main-plate net area!). Placing `3` holes at the inner section only hits cover plates (which can be thicker). Using `1–2–2–1` protects *both* main and cover plates!

### The 3 Shear Reduction Factors (Physical Reason!)

| Factor | Condition | Formula & Bounds | Why We Reduce Capacity |
| :--- | :--- | :--- | :--- |
| **[[Long Joint]] ($\beta_{lj}$)** | $l_j > 15d$ | $1.075 - 0.005\frac{l_j}{d} \in [0.75, 1.0]$ | Elastic shear distribution is U-shaped — **end bolts overload & fail first ("unbuttoning")!** *(Skip if shear is uniform, e.g., web-flange girder weld.)* |
| **Large Grip ($\beta_{lg}$)** | $l_g > 5d$ | $\frac{8d}{3d+l_g}$, with $\beta_{lg} \le \beta_{lj}$, $l_g \le 8d$ | Long bolt shanks bend inside thick plies, adding flexural stress |
| **Packing ($\beta_{pkg}$)** | $t_{pkg} > 6\text{ mm}$ | $1 - 0.0125\,t_{pkg}$ | Extra filler plates shift shear planes apart, increasing bolt bending |

*(Remember: design check is always factored load **$\le$** design strength: $V_{sb} \le V_{dsb}$ and $V_{sb} \le V_{dpb}$!)*

### Complete Step-by-Step Worked Examples

**Example 2.1 — Lap Joint** (`300 × 8 mm` Fe410 plates, `M20 Gr 4.6`, working load `160 kN`):
1. Factored load $P = 1.5 \times 160 = \mathbf{240\text{ kN}}$; $f_u = 410$, $f_{ub} = 400$, $A_{nb} = 245\text{ mm}^2$, $d_0 = 22\text{ mm}$.
2. Single shear: $V_{dsb} = \frac{400 \times 245}{\sqrt{3} \times 1.25} = \mathbf{45.26\text{ kN}}$ → Bolts $= \frac{240}{45.26} = 5.3 \to \mathbf{6\text{ bolts}}$.
3. Equating per-pitch plate tearing (2 bolts per pitch): $\frac{0.9 \times 410}{1.25}(p - 22)(8) = 2(45.26 \times 10^3) \Rightarrow p = 60.33 \to$ adopt **$p = 65\text{ mm}$** ($> 2.5d = 50$). Edge $e = (300 - 2\times 65)/2 = 85\text{ mm}$.
4. Verify bearing: $k_b = \min\!\left(\frac{85}{66}=1.288,\; \frac{65}{66}-0.25=0.735,\; \frac{400}{410}=0.976,\; 1.0\right) = \mathbf{0.735}$.
5. $V_{dpb} = 2.5(0.735)(20)(8)\frac{410}{1.25} = \mathbf{96.43\text{ kN}} > 45.26\text{ kN}$ ✓ (shear governs — design is safe!).

**Example 2.2 — Diamond Double-Cover Butt** (`210 × 10 mm` Fe410 plates, `10 mm` covers, `M20 Gr 4.6`, factored `435 kN`):
1. Double shear: $V_{dsb} = 2 \times 45.26 = \mathbf{90.53\text{ kN}}$.
2. Min $e = 33$, adopt $p = 55\text{ mm}$ → $k_b = \min\!\left(\frac{33}{66}=0.5,\; \frac{55}{66}-0.25=\mathbf{0.583},\; 0.976,\; 1.0\right) = \mathbf{0.5}$.
3. Bearing ($t = \min(10, 10+10) = 10\text{ mm}$): $V_{dpb} = 2.5(0.5)(20)(10)\frac{410}{1.25} = \mathbf{82.0\text{ kN}}$ (**< 90.53 → bearing governs!**).
4. Bolts $= \frac{435}{82} = 5.3 \to \mathbf{6\text{ bolts}}$ (`1–2–3` diamond).
5. Main plate (1 hole): $T_{dn1} = \frac{0.9 \times 410}{1.25}(210 - 22)(10) = \mathbf{554.98\text{ kN}} > 435$ ✓. Covers (3 holes, $t=20$): $T_{dn2} = \frac{0.9 \times 410}{1.25}(210 - 66)(20) = \mathbf{850.18\text{ kN}} > 435$ ✓. *(Gross yield $T_{dg} = 210 \times 10 \times 250 / 1.1 = 477.27\text{ kN} > 435$ ✓.)*

**Example 2.3 — Butt Joint with Packing** (`20 mm` & `12 mm` plates, two `8 mm` covers, Fe410, `M20 Gr 4.6`, factored `600 kN`):
1. $t = \min(20, 12, 8+8) = \mathbf{12\text{ mm}}$. Packing thickness $t_{pkg} = 20 - 12 = 8\text{ mm} > 6\text{ mm}$ → $\beta_{pkg} = 1 - 0.0125(8) = \mathbf{0.9}$.
2. Reduced double shear: $V_{dsb} = 90.53 \times 0.9 = \mathbf{81.48\text{ kN}}$ → Bolts $= \frac{600}{81.48} = 7.4 \to \mathbf{8\text{ bolts}}$.
3. Per-pitch check gives $p = 68 \to$ adopt **$p = 70\text{ mm}$**; $k_b = \min(0.5, 0.811, 0.976, 1.0) = \mathbf{0.5}$.
4. Bearing: $V_{dpb} = 2.5(0.5)(20)(12)\frac{410}{1.25} = \mathbf{98.4\text{ kN}} > 81.48\text{ kN}$ ✓ (shear governs!).

```summary
Elastic theory overloads end bolts in long joints; plastic theory redistributes load via yielding so all bolts share load EQUALLY at collapse!
```

## 5. Combined Tension & Shear + Slip-Critical (HSFG) Behavior

In inclined bracing attached to a column flange, bolts feel **both** shear ($V_{sb}$) and direct tension ($T_b$) at the same time. `IS 800:2007 Cl. 10.3.6` enforces a smooth **circular/parabolic interaction curve**:

```formula
\left(\frac{V_{sb}}{V_{db}}\right)^2 + \left(\frac{T_b}{T_{db}}\right)^2 \le 1.0
V_{dsf} = \frac{\mu_f\,n_e\,K_h\,F_0}{\gamma_{mf}}
F_0 = 0.7\,f_{ub}\,A_{nb}
```

### How HSFG Actually Behaves as Load Increases

```figure
id: steel_hsfg_load_deform
caption: Friction resists service load with zero slip; once friction is exceeded, major slip occurs and the bolt acts like a bearing-type bolt to ultimate failure.
```

1. **Stage 1 (Service Load):** Clamping force $F_0$ generates friction $F = \mu_f F_0$ per interface ($n_e$ interfaces) — **zero slip**!
2. **Major Slip:** External shear exceeds $\mu_f n_e K_h F_0$ — plates slide slightly until the shank hits the hole wall.
3. **Stage 2 (Ultimate Load):** Bolt now transfers load by **bearing + shear** just like an ordinary bolt! That's why bearing capacity must *still* be checked for ultimate limit state.

- **Hole Factor $K_h$:** **`1.0`** (standard clearance) · **`0.85`** (oversized, short-slotted, or long-slotted loaded **perpendicular** to slot) · **`0.7`** (long-slotted loaded **parallel** to slot).
- **Safety Factor $\gamma_{mf}$:** **`1.1`** (slip resistance at **service load**) · **`1.25`** (slip resistance at **ultimate load**).
- **HSFG Tension Capacity:** $T_{nf} = 0.9 f_{ub} A_{nb} \le f_{yb} A_{sb}(\gamma_{mf}/\gamma_{m0})$, $T_{df} = T_{nf}/\gamma_{mf}$.

| Bolt Size (mm) | `M12` | `M16` | `M20` | `M22` | `M24` | `M27` | `M30` | `M36` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Proof load $F_0$ — `8.8S` (kN)** | 47.2 | 87 | 137 | 169 | 197 | 257 | 314 | 457 |
| **Proof load $F_0$ — `10.9S` (kN)** | 61.3 | 114 | 178 | 220 | 256 | 334 | 408 | 595 |

```summary
Read HSFG prompts carefully for two triggers: (1) service vs ultimate load (sets γ_mf = 1.1 vs 1.25), and (2) lap vs double-cover butt (sets n_e = 1 vs 2)!
```

## 6. Prying Action & Pin Connections

### What Is [[Prying Action]]? (Crowbar Analogy!)

Pull straight up on the web of a **T-hanger** bolted through a **thin, flexible flange**. The middle lifts up while the outer flange tips stay pressed down against the support — acting just like two **crowbars** prying the bolts harder! That extra hidden tensile force is the **prying force $Q$**, making total bolt tension **$T = T_e + Q$** (instead of just $T_e$).

```figure
id: steel_prying_action_fbd
caption: Flexible flange bends outward creating prying force Q at flange tips (T = T_e + Q); a stiff or stiffened flange eliminates Q.
```

```formula
Q = \frac{l_v}{2l_e}\left[T_e - \frac{\beta\,\eta\,f_0\,b_e\,t^4}{27\,l_e\,l_v^2}\right]
l_e = \min\!\left(\text{end},\;1.1\,t\sqrt{\frac{\beta f_0}{f_y}}\right)
```

- $l_v$ = bolt centerline to fillet-weld toe (or half root radius on rolled sections).
- $l_e$ = bolt centerline to prying reaction point at flange edge.
- $\beta = 1$ (pretensioned) or `2` (non-pretensioned) · $\eta = 1.5$ (LSD) · $b_e$ = effective flange width per bolt pair.
- **Two limit states of a T-hanger:** (a) **flange bending failure** (plastic hinges at stem face + bolt line), (b) **bolt tensile failure**. **Fix:** thicken or stiffen the flange so $Q \to 0$!

### [[Pin Connection]] — When You Need a True Hinge

A **pin connection** uses a single large mild-steel cylinder (`9 mm` to `330 mm` dia; forged, drilled, or undrilled) to create a **hinged joint** (reducing static indeterminacy). Because small clearances separate connected bars to prevent friction, **flexural bending — NOT shear — is the most critical mode!**

| Limit State | Rotation NOT Required & Non-Removable | Rotation Required OR Removable |
| :--- | :---: | :---: |
| **Shear** | $0.6\,f_{yp}\,A$ | $0.5\,f_{yp}\,A$ |
| **Bearing** *($f_{yp} = \min$ of pin & plate)* | $1.5\,f_{yp}\,d\,t$ | $0.8\,f_{yp}\,d\,t$ |
| **Flexure ($M$)** *($Z = \frac{\pi d^3}{32}$)* | $1.5\,f_{yp}\,Z$ | $1.0\,f_{yp}\,Z$ |

**4-Step Pin Design Procedure:** (1) Check whether removable/rotating, (2) Compute ultimate pull & bending moment $M_u$, (3) Size diameter $d$ from flexure:

```formula
d = \left(\frac{21.33\,M_u}{\pi\,f_{yp}}\right)^{1/3}
```

(4) Verify that $d$ passes **shear** and **bearing** capacities!

```summary
Now you have every concept, formula, and worked derivation in Chapter 2 — jump to the Practice tab to drill ALL 43 unique objective questions + 2 full WSM design problems!
```
