## 1. Foundations, Safety Factors & Joint Types (Q1–Q9)

Complete **100% Chapter 2 Practice Deck** — all **43 unique** objective questions (2 exact duplicates merged) renumbered sequentially `Q1–Q43` with step-by-step explanations and exam traps, plus both worked conventional WSM design problems at the end!

```quiz
q: Q1 — The partial safety factor γ_mb for bolt material (IS 800:2007) is:
a | 1.1 | 1.1 is γ_m0 (yielding of structural steel / gross section), not bolt material.
b | 1.0 | 1.0 is used for serviceability checks, not ultimate bolt capacity.
c | 1.5 | 1.5 is γ_f for DL+LL strength load combinations (or concrete γ_m in RCC).
*d | 1.25 | Correct! γ_mb = 1.25 for bearing-type bolts (and γ_m1 = 1.25 for ultimate rupture).
explain:
- IS 800:2007 Table 5 partial safety factors: γ_m0 = 1.10 (yield), γ_m1 = 1.25 (rupture), γ_mb = 1.25 (bolts), γ_mf = 1.10 (HSFG service) / 1.25 (HSFG ultimate).
```

```quiz
q: Q2 — Slip-resistant (HSFG) connections at ultimate loads may behave as:
a | slip critical connection | At service load they remain slip-critical; at ultimate load friction is exceeded.
b | pin connection | Clamped multi-bolt connections do not act as hinges.
*c | bearing type connection | Correct! Once ultimate load exceeds frictional resistance, major slip occurs and shanks bear on hole walls.
d | cannot be said with certainty | Their post-slip behavior is well-defined: bearing + shear!
explain:
- On the HSFG load–deformation curve, Stage 1 is friction (no slip at service loads).
- At ultimate overload, major slip brings bolt shanks against plate hole edges ⇒ Stage 2 acts as a bearing-type connection!
```

```quiz
q: Q3 — Slip-critical connections are designed primarily for:
a | Bearing between connecting member and bolt | Bearing governs only after major slip (ultimate bearing check).
*b | Friction between the connecting members | Correct! Pretension F₀ clamps faying surfaces so friction (μ_f · n_e · K_h · F₀) resists shear.
c | Compression in bolts | Bolts carry tension (pretension), never compression.
d | Shear in bolts | Bolt shank shear acts only after slip occurs.
explain:
- HSFG bolts clamp connected plies with proof load F₀ = 0.7 f_ub A_nb so shear transfers via interface friction F = μ_f F₀ without slipping.
```

```quiz
q: Q4 — Which of the following fasteners is primarily designed for flexure (bending)?
a | Rivet | Rivets carry primarily shear and bearing (grip ≤ 4d limits bending).
b | Bolt | Bolts carry shear, bearing, and axial tension.
*c | Pin | Correct! Clearances between connected eye-bars/forks create lever arms, making flexure the critical mode in pin connections.
d | All of these | Only pins are primarily governed by flexure.
explain:
- Pin connections are sized from M_u = 1.5 f_yp Z (fixed) or f_yp Z (rotating), giving d = (21.33 M_u / π f_yp)^(1/3), then checked for shear and bearing.
```

```quiz
q: Q5 — Diamond pattern of bolting is beneficial over chain and staggered bolting because:
a | It transmits maximum force | Capacity depends on bolt count and size, not layout alone.
*b | It has maximum efficiency | Correct! Putting only 1 bolt at the main plate's outermost section maximizes net area A_n and joint efficiency η!
c | It is easy to fabricate | Chain bolting is actually simpler to mark and drill.
d | None of the above | Option (b) is exact.
explain:
- In a 1–2–3 diamond butt joint, the main plate's critical section (1)-(1) loses only 1 bolt hole instead of 2 or 3, preserving maximum solid-plate tensile strength.
```

```quiz
q: Q6 — Which type of bolted connection has zero eccentricity with respect to the load line?
a | Single cover butt joint | Only one cover plate offsets the load line, creating bending.
*b | Double cover butt joint | Correct! Symmetric cover plates on both faces keep the resultant force collinear with the main plate centroid.
c | Lap joint | Offset plates create bending couple P · e.
d | Insufficient data | Joint symmetry determines eccentricity directly.
explain:
- Lap and single-cover butt joints transfer load in single shear with an eccentricity couple; double-cover butt joints are symmetric ⇒ zero eccentricity and double shear!
```

```quiz
q: Q7 — Prying action is associated with:
a | additional compressive force on bolts due to flexibility of connecting members | Prying adds TENSILE force to bolts, while compression develops only at the outer flange tips.
b | reduction in flexure force on bolts | Prying INCREASES bolt tension (T = T_e + Q).
c | additional shear force on rivets | Prying is a tensile phenomenon, not shear.
*d | additional tensile force on bolts due to flexibility of connecting members | Correct! Bending of thin/flexible T-hanger flanges creates lever-action tip forces that add Q to bolt tension.
explain:
- Total bolt tension = T_e + Q, where Q ≈ T_e l_v / (2l_e) (IS 800:2007 Cl. 10.4.7).
- Thickening or stiffening the flange kills prying deformation (Q ≈ 0).
```

```quiz
q: Q8 — Which type of bolt hole is more preferable?
a | Punched hole | Punching damages surrounding grain structure, reducing ductility & toughness (brittle fracture risk).
*b | Drilled hole | Correct! Drilled holes leave smooth, undamaged edges with full ductility.
c | Both (a) and (b) | Drilled is strictly superior structurally.
d | Depends on force nature and bolt material | Regardless of material, drilling avoids punching embrittlement.
explain:
- Punching is faster/cheaper for thin plates, but cold-worked microcracks around punched edges hurt fatigue life and ductility — drilled holes are always preferred.
```

```quiz
q: Q9 — A hanger connection is a type of:
a | Compression connection | Columns/struts carry compression, not hangers.
*b | Tension connection | Correct! Hangers suspend loads vertically, putting bolts in axial tension (watch for prying action!).
c | Shear connection | Lap/butt joints are shear connections.
d | None of these | Hanger = tension connection.
explain:
- T-hanger and bracket hanger joints carry direct tensile pull along the bolt axis, which is also the classic textbook setup for prying action!
```

## 2. HSFG Bolts, Interaction & Slip Resistance (Q10–Q17)

```quiz
q: Q10 — When a bolt is subjected to combined tension and shear, the IS 800:2007 interaction check is:
*a | (V_sb / V_db)² + (T_b / T_db)² ≤ 1 | Correct! Smooth parabolic/elliptical interaction envelope (Cl. 10.3.6).
b | (V_sb / V_db)^1.4 + (T_b / T_db)^1.4 ≤ 1 | Incorrect exponent (1.4 is confused with the old WSM linear sum limit).
c | (V_sb / V_db) + (T_b / T_db) ≤ 1.4 | That is the older WSM (IS 800:1984) linear interaction check, NOT LSM.
d | (V_sb / V_dsb)² + (T_b / T_db)² ≤ 1.4 | Right-hand limit in LSM is 1.0 (not 1.4), and V_db = min(V_dsb, V_dpb).
explain:
- IS 800:2007 (LSM, Cl. 10.3.6): (V_sb / V_db)² + (T_b / T_db)² ≤ 1.0.
- IS 800:1984 (WSM) used the linear check (τ_vf/τ_vf,p) + (σ_tf/σ_tf,p) ≤ 1.4.
```

```quiz
q: Q11 — HSFG bolts are better than ordinary black bolts because:
*a | HSFG bolts have high fatigue strength | Correct! Friction clamps outside the hole, eliminating stress reversal & loosening under cyclic loads.
b | HSFG bolts are easy to use for fabrication | HSFG needs calibrated wrenches/washers and strict surface prep — harder than black bolts.
c | HSFG bolts are cheaper than ordinary black bolts | HSFG bolts cost significantly MORE per bolt.
d | All of the above | (b) and (c) are false.
explain:
- High clamping tension eliminates slip, keeps stress amplitude low at the net section, prevents loosening under vibration, and delivers far superior fatigue resistance.
```

```quiz
q: Q12 — HSFG bolts can be used for:
a | slip resistant connection | True, AND they can also be designed as bearing-type connections!
b | bearing type connection | True, AND slip-resistant too!
c | shear connection | Incomplete compared to (d).
*d | both (a) and (b) | Correct! IS 800 allows HSFG bolts to be designed either as slip-critical or bearing-type connections.
explain:
- HSFG bolts are high-strength fasteners tightened to proof load — they excel as slip-resistant joints and can also be designed to carry bearing at ultimate limit state.
```

```quiz
q: Q13 — In which connection is lesser load transmitted through the net section at the bolt hole?
*a | HSFG bolt | Correct! Friction acts across the clamped contact ring OUTSIDE the hole, relieving the net section!
b | Ordinary bolt | Entire force passes into the hole edge via bolt bearing.
c | Pin | Full force passes directly through the pin-hole bearing zone.
d | All of the above | Only HSFG transfers load via outer friction before the hole edge.
explain:
- Because clamping pressure transfers a large share of force through friction ahead of the bolt hole, the net section of an HSFG-bolted plate sees lower stress and less concentration!
```

```quiz
q: Q14 — If slip resistance is designed at ULTIMATE load using six HSFG M20 Gr 8.8 bolts (clearance holes, μ_f = 0.3) in a double-cover butt joint, total shear capacity (kN) is:
a | 197.60 kN | Used n_e = 1 (single shear) instead of n_e = 2 (double-cover butt).
b | 263.47 kN | Missed a factor of 1.5 or wrong safety factor.
*c | 395.21 kN | Correct! F₀ = 137.23 kN, n_e = 2, K_h = 1.0, γ_mf = 1.25 ⇒ 6 × 65.87 = 395.21 kN.
d | 449.10 kN | Used γ_mf = 1.1 (service load) instead of 1.25 (ultimate load)!
explain:
- Proof load F₀ = 0.7 × f_ub × A_nb = 0.7 × 800 × (0.78 × π/4 × 20²) = 137,225 N.
- Double-cover butt joint ⇒ n_e = 2 friction interfaces; clearance hole ⇒ K_h = 1.0.
- Nominal slip capacity V_nsf = μ_f · n_e · K_h · F₀ = 0.3 × 2 × 1.0 × 137,225 = 82,335 N.
- At ultimate load, γ_mf = 1.25 ⇒ V_dsf = 82,335 / 1.25 = 65,868 N per bolt.
- For 6 bolts: 6 × 65.868 = 395.208 kN (accepted range 390–400 kN).
trap: Service load uses γ_mf = 1.1; ULTIMATE load uses γ_mf = 1.25!
```

```quiz
q: Q15 — A bolt is subjected to shear 30 kN and tension 25 kN. Its design shear strength is 45 kN. What should be its minimum design tensile strength (T_db)?
a | 15 kN | Fails interaction: (30/45)² + (25/15)² = 3.22 > 1.
b | 23 kN | Fails interaction: (30/45)² + (25/23)² = 1.63 > 1.
*c | 34 kN | Correct! T_db ≥ 25 / √(1 − (30/45)²) = 33.54 kN ≈ 34 kN.
d | 42 kN | Safe, but significantly above the required minimum.
explain:
- Interaction check: (V_sb / V_db)² + (T_b / T_db)² ≤ 1.
- (30/45)² + (25/T_db)² ≤ 1 ⇒ (2/3)² + (25/T_db)² ≤ 1 ⇒ (25/T_db)² ≤ 5/9.
- T_db ≥ 25 × 3 / √5 = 33.54 kN → round up to 34 kN!
```

```quiz
q: Q16 — A bolt of property class 6.8 has ultimate tensile strength (f_ub) and yield strength (f_yb) respectively as:
a | 680 MPa and 600 MPa | Misread class digits (6 means 600, not 680).
*b | 600 MPa and 480 MPa | Correct! f_ub = 6 × 100 = 600 MPa; f_yb = 0.8 × 600 = 480 MPa.
c | 800 MPa and 480 MPa | That mixes Grade 8.8's f_ub with Grade 6.8's f_yb.
d | 680 MPa and 480 MPa | f_ub is 600 MPa, not 680 MPa.
explain:
- Property class x.y rule: f_ub = 100x MPa and f_yb = (0.1y) × f_ub.
- For 6.8: x = 6 ⇒ f_ub = 600 MPa; y = 8 ⇒ f_yb = 0.8 × 600 = 480 MPa.
```

```quiz
q: Q17 — Consider three statements: (1) Ratio of net tensile thread area to shank area of a black bolt is 0.78. (2) Under IS 800:2007, proof stress = 0.7 × ultimate tensile stress. (3) Black bolts are classified as G-grade bolts. Which are CORRECT?
a | 1 only | Statement 2 (f_0 = 0.7 f_ub) is also true!
b | 2 only | Statement 1 (A_nb ≈ 0.78 A_sb) is also true!
*c | 1 and 2 | Correct! Both 0.78 and 0.7 are exact IS codes; black bolts are NOT G-grade.
d | 1, 2 and 3 | Statement 3 is false (black bolts are ordinary/unfinished class 4.6/4.8 bolts).
explain:
- A_nb / A_sb ≈ 0.78 (IS 1367 Part 1).
- Proof stress f_0 = 0.7 f_ub (IS 800:2007 Cl. 10.4.3).
- Black bolts are low-carbon unfinished/ordinary bolts, not "G-grade".
```

## 3. Bearing, Shear, Efficiency & Bolt Counts (Q18–Q26)

```quiz
q: Q18 — When computing the bearing strength of a bolt (IS 800:2007), factor k_b is the minimum of p/(3d₀)−0.25, f_ub/f_u, 1.0, and:
a | 3d₀ / e | Inverted! Smaller end distance e must REDUCE k_b, not raise it.
b | d₀ / (3e) | Inverted!
*c | e / (3d₀) | Correct! k_b = min(e/(3d₀), p/(3d₀)−0.25, f_ub/f_u, 1.0).
d | 3e / d₀ | Way too large — e enters as e / (3d₀).
explain:
- Increasing end distance e raises tear-out resistance, so k_b increases linearly with e/(3d₀) up to the cap of 1.0.
```

```quiz
q: Q19 — A lap joint connects 12 mm and 20 mm Fe410 plates carrying 70 kN factored load using M16 Gr 4.6 bolts (A_nb = 157 mm², e = 30 mm, p = 40 mm). Number of bolts required?
a | 1 | 1 × 29.01 = 29 kN ≪ 70 kN.
b | 2 | 2 × 29.01 = 58.02 kN < 70 kN — unsafe!
*c | 3 | Correct! V_dsb = 29.01 kN < V_dpb = 77.26 kN (k_b = 0.491). n = 70/29.01 = 2.41 → 3 bolts.
d | 4 | Safe, but 3 bolts already satisfy strength.
explain:
- d = 16 mm, d₀ = 18 mm, t = min(12, 20) = 12 mm.
- Single shear: V_dsb = 400 × 157 / (√3 × 1.25) = 29.01 kN.
- k_b = min(30/54 = 0.556, 40/54 − 0.25 = 0.491, 400/410 = 0.976, 1.0) = 0.491.
- Bearing: V_dpb = 2.5 × 0.491 × 16 × 12 × (410/1.25) = 77.26 kN.
- Bolt value = min(29.01, 77.26) = 29.01 kN ⇒ n = 70 / 29.01 = 2.41 ⇒ provide 3 bolts.
```

```quiz
q: Q20 — IS 800:2007 requires reduction factors for bolt shear capacity in which situations? (1) Joint is too long (2) Grip length is large (3) Packing plates thicker than 6 mm.
a | 1 and 2 | Packing > 6 mm also requires β_pkg!
b | 1 and 3 | Grip length > 5d also requires β_lg!
c | 2 and 3 | Long joint l_j > 15d also requires β_lj!
*d | 1, 2 and 3 | Correct! All three apply: β_lj (l_j > 15d), β_lg (l_g > 5d), and β_pkg (t_pkg > 6 mm).
explain:
- Long joint: β_lj = 1.075 − 0.005(l_j/d) ∈ [0.75, 1.0].
- Large grip: β_lg = 8d / (3d + l_g), with β_lg ≤ β_lj and l_g ≤ 8d.
- Packing plate: β_pkg = 1 − 0.0125 t_pkg (for t_pkg > 6 mm).
```

```quiz
q: Q21 — A 16 mm plate is sandwiched between two 10 mm cover plates using 20 mm bolts (both shear planes pass through plain shank, f_u = 400 MPa, k_b = 1). Bolt value (kN)?
a | 58.04 kN | Single shear — missed the second shear plane!
*b | 116.08 kN | Correct! Double shank shear = 2 × (π/4 × 20²) × 400 / (√3 × 1.25) = 116.08 kN < bearing 256 kN.
c | 128.00 kN | Incorrect computation.
d | 256.00 kN | Bearing capacity — shear governs (minimum)!
explain:
- Shank area A_sb = (π/4) × 20² = 314.16 mm².
- Double shear (n_s = 2): V_dsb = 2 × 314.16 × 400 / (√3 × 1.25) = 116.08 kN.
- Bearing (t = min(16, 10+10) = 16 mm): V_dpb = 2.5 × 1 × 20 × 16 × 400 / 1.25 = 256 kN.
- Bolt value = min(116.08, 256) = 116.08 kN.
```

```quiz
q: Q22 — In a connection, plate yield strength is 250 kN and rupture strength is 260 kN. Four bolts carry 60 kN each. Efficiency of the connection is:
a | 90% | 240/260 ≈ 92.3%, not 90%.
*b | 96% | Correct! Solid plate strength = min(250, 260) = 250 kN; joint = 4 × 60 = 240 kN ⇒ η = 240/250 = 96%.
c | 10% | Incorrect.
d | 104% | Efficiency cannot exceed 100% — you inverted 250/240!
explain:
- Solid plate strength = min(250, 260) = 250 kN.
- Total bolt strength = 4 × 60 = 240 kN.
- η = (240 / 250) × 100% = 96%.
```

```quiz
q: Q23 — A 6 mm thick angle joins a 10 mm gusset plate carrying 60 kN factored load using 16 mm bolts (shank area, f_u = 400 MPa, k_b = 1). Bolts required?
a | 1 | 1 × 37.15 = 37.15 kN < 60 kN.
*b | 2 | Correct! V_dsb = 37.15 kN < V_dpb = 76.8 kN ⇒ n = 60/37.15 = 1.62 → 2 bolts.
c | 3 | Conservative, 2 already suffices.
d | 4 | Too many.
explain:
- Single shank shear: V_dsb = (400 / (√3 × 1.25)) × (π/4 × 16²) = 37.15 kN.
- Bearing (t = min(6, 10) = 6 mm): V_dpb = 2.5 × 1 × (400/1.25) × 16 × 6 = 76.8 kN.
- Bolts = 60 / 37.15 = 1.62 → provide 2 bolts.
```

```quiz
q: Q24 — A mild steel flat carries 760 kN tension. Per-bolt/pitch capacities are: (i) shear = 55 kN, (ii) crushing = 68 kN, (iii) tearing = 75 kN. Number of bolts required?
a | 11 | 760/75 = 10.1 → ignored governing bolt value (55 kN)!
b | 12 | 760/68 = 11.2 → used crushing instead of shear!
*c | 14 | Correct! Bolt value = min(55, 68) = 55 kN ⇒ n = 760/55 = 13.82 → 14 bolts.
d | 15 | More than needed.
explain:
- Bolt value = min(shear, bearing) = min(55, 68) = 55 kN.
- Number of bolts = 760 / 55 = 13.82 → round UP to 14 bolts.
```

```quiz
q: Q25 — Bearing failure IN bolts themselves is practically possible only if: (1) very low-grade bolts (2) very low-grade plates (3) very high-grade bolts (4) very high-grade plates.
a | 1 and 2 | Both yield together; plate bearing usually governs first.
b | 2 and 3 | Soft plate crushes instantly — bolt stays intact.
*c | 1 and 4 | Correct! Only when bolt strength is far below plate strength can the bolt crush first (very rare!).
d | 3 and 4 | Both resist bearing well; shear or tearing governs.
explain:
- Normally plates are lower/comparable strength to bolts, so plate bearing/elongation happens first. Bolt crushing needs very low-grade bolts paired with very high-grade plates.
```

```quiz
q: Q26 — What is the maximum number of 16 mm bolts that can fit in a single row across a 200 mm wide flat strip (d₀ = 18 mm, p_min = 40 mm, e_min = 27 mm)?
a | 2 | Way under-packed.
b | 3 | Check 4 bolts: 2(27) + 3(40) = 174 mm ≤ 200 mm!
*c | 4 | Correct! 2(27) + (n−1)(40) = 200 ⇒ n = 4.65 → floor to 4 bolts!
d | 5 | 5 bolts need 2(27) + 4(40) = 214 mm > 200 mm (exceeds plate width!).
explain:
- Width formula: B ≥ 2 e_min + (n − 1) p_min.
- 200 ≥ 2(27) + (n − 1)(40) ⇒ 146 ≥ 40(n − 1) ⇒ n − 1 ≤ 3.65 ⇒ n ≤ 4.65.
- Always floor (round DOWN) maximum fit counts ⇒ n = 4 bolts.
```

## 4. Rivets, Specifications & Tacking Bolts (Q27–Q35)

```quiz
q: Q27 — A single rivet passes through 4 alternating overlapping plates (3 visual shear planes). In legacy rivet design formulas, the shear strength is taken as ___ × (π d'² / 4) × τ_s:
a | 1 | Misses double shear capacity.
*b | 2 | Correct! Standard Indian exam trap caps rivet shear strength at double shear (2×) due to bending in extra-long grips.
c | 3 | Visual plane count — exam keys intentionally cap at 2!
d | 4 | Only 3 interfaces exist, and design caps at 2.
explain:
- Even though 4 alternating plates visually create 3 shear planes, legacy IS 800 rivet convention limits rivet shear strength to at most double shear (2×) because longer grips introduce heavy bending stress.
```

```quiz
q: Q28 — Splitting failure of a plate behind a bolt hole can be economically avoided by:
a | increasing thickness of plate | Thickening the entire plate wastes steel.
b | increasing diameter of bolt | Larger bolts can actually worsen edge clearance!
*c | increasing end distance | Correct! Adding a few mm of end distance directly boosts shear tear-out / splitting resistance at minimal cost.
d | increasing pitch distance | Pitch controls bolt-to-bolt spacing, not end splitting.
explain:
- Splitting/tear-out occurs between the end bolt and the free edge parallel to the load — increasing end distance (e ≥ 1.7d₀ / 1.5d₀) is the cheapest direct fix.
```

```quiz
q: Q29 — The overlap in a lap joint should NOT be less than ___ times the thickness of the thinner plate (or 40 mm, whichever is more):
a | 2 | Too short — risks severe bending/tear-out.
b | 3 | Too short.
*c | 4 | Correct! IS 800:2007 Cl. 10.5.1.2: minimum lap length = max(4t_thinner, 40 mm).
d | 6 | Conservative, not the code minimum.
explain:
- Always check max(4t, 40 mm) where t is the thickness of the THINNER joined plate!
```

```quiz
q: Q30 — A double-cover riveted butt joint joins two 250 × 16 mm plates with 16 power-driven 20 mm rivets (d' = 21.5 mm) per side, 10 mm cover plates. Permissible shear = 100 MPa, bearing = 300 MPa. Capacity in shear & bearing (kN)?
a | 978.26 kN | Incorrect computation.
b | 1012.23 kN | Incorrect computation.
*c | 1161.76 kN | Correct! Double shear/rivet = 72.61 kN < bearing 103.2 kN ⇒ 16 × 72.61 = 1161.76 kN.
d | 1373.49 kN | Incorrect computation.
explain:
- Gross rivet dia d' = 20 + 1.5 = 21.5 mm.
- Double shear/rivet = 2 × (π/4 × 21.5²) × 100 / 1000 = 72.61 kN.
- Bearing/rivet (t = min(16, 10+10) = 16 mm) = 21.5 × 16 × 300 / 1000 = 103.2 kN.
- Shear governs ⇒ Joint capacity = 16 × 72.61 = 1161.76 kN.
trap: In riveted design (WSM), add +1.5 mm for d ≤ 25 mm (+2 mm for d > 25 mm) to get gross hole diameter d'!
```

```quiz
q: Q31 — Under WSM, the number of rivets carrying calculated shear through a packing thicker than 6 mm shall be increased by ___ % for each 2.0 mm of packing thickness:
a | 1.5% | Too low.
*b | 2.5% | Correct! +2.5% per 2 mm of packing thickness beyond 6 mm (no increase for ≤ 6 mm).
c | 5.0% | Double the code value! (5% would be per 4 mm.)
d | 1.25% | That is 1.25% per 1 mm (= 2.5% per 2 mm).
explain:
- Compare WSM vs LSM packing rule: WSM adds +2.5% more rivets per 2 mm packing (> 6 mm); LSM multiplies shear capacity by β_pkg = 1 − 0.0125 t_pkg (= −1.25% per mm = −2.5% per 2 mm!). They match identically!
```

```quiz
q: Q32 — If plate thickness is 25 mm, the suitable nominal rivet diameter by Unwin's formula is:
a | 25 mm | Too small (6√25 = 30 mm).
b | 24 mm | Too small.
*c | 30 mm | Correct! φ = 6.01√25 = 30.05 mm (≈ 30 mm).
d | 28 mm | Slightly below 30 mm.
explain:
- Unwin's formula: d = 6.04√t (some editions write 6.01√t) for t in mm.
- For t = 25 mm: √25 = 5 ⇒ d ≈ 30.05–30.2 mm → adopt 30 mm.
```

```quiz
q: Q33 — 20 mm rivets (d' = 21.5 mm) connect 10 mm thick plates with permissible shear = 80 MPa and bearing = 250 MPa. Difference between rivet value in double shear and single shear?
a | 34.23 kN | Ignored bearing cap (53.75 kN < 58.08 kN)!
b | 32.51 kN | Incorrect computation.
c | 27.60 kN | Incorrect computation.
*d | 24.71 kN | Correct! Double = min(58.08, 53.75) = 53.75 kN; Single = min(29.04, 53.75) = 29.04 kN; diff = 24.71 kN.
explain:
- Gross dia d' = 21.5 mm.
- Bearing strength = 21.5 × 10 × 250 / 1000 = 53.75 kN.
- Single shear = (π/4 × 21.5²) × 80 / 1000 = 29.04 kN ⇒ R_single = min(29.04, 53.75) = 29.04 kN.
- Double shear = 2 × 29.04 = 58.08 kN ⇒ R_double = min(58.08, 53.75) = 53.75 kN (bearing caps it!).
- Difference = 53.75 − 29.04 = 24.71 kN.
trap: Classic trap! Double shear doesn't double rivet value when bearing cuts it short!
```

```quiz
q: Q34 — Which statements about tacking bolts are CORRECT? (1) In-line pitch ≤ min(32t, 300 mm). (2) Exposed to weather ≤ max(24t, 200 mm). (3) Compression members ≤ 600 mm. (4) Tension members ≤ 1000 mm.
a | 1, 2, 3 and 4 | Statement 2 is FALSE — weather-exposed plates tighten to min(16t, 200 mm)!
b | 1, 2 and 3 | Statement 2 is wrong and 4 IS true.
*c | 1, 3 and 4 | Correct! Weather exposure uses min(16t, 200 mm), NOT max(24t, 200 mm).
d | 1 and 3 | Statement 4 (1000 mm for tension members) is also true.
explain:
- Normal plates: ≤ min(32t, 300 mm).
- Weather-exposed plates: ≤ min(16t, 200 mm).
- Back-to-back sections (T/angle/channel): ≤ 600 mm (comp), ≤ 1000 mm (tension).
```

```quiz
q: Q35 — Maximum edge-line pitch ("gauge length" in Cl. 10.2.3.3, both compression and tension) shall NOT exceed:
a | 4t or 200 mm | Missing the +100 mm term!
*b | 100 + 4t or 200 mm (whichever is less) | Correct! IS 800:2007 Cl. 10.2.3.3 edge-line pitch cap.
c | 12t or 200 mm | That is max interior pitch in compression, not edge-line pitch.
d | 100 + 12t or 200 mm | Coefficient is 4t, not 12t.
explain:
- Adjacent and parallel to the edge of an outside plate: max c/c spacing = min(100 mm + 4t, 200 mm).
```

## 5. Assertion–Reason, Load Sharing & Patterns (Q36–Q43)

```quiz
q: Q36 — Assertion (A): Size of a rivet is defined by its shank diameter. Reason (R): Diameter of a HEATED rivet before driving is called nominal diameter.
a | Both true, R explains A | R is FALSE — nominal diameter is measured COLD!
b | Both true, R does NOT explain A | R is FALSE.
*c | A true, R false | Correct! Nominal diameter is measured on the COLD, unheated rivet shank.
d | A false, R true | A is true and R is false.
explain:
- Nominal diameter = cold shank diameter before heating.
- Gross diameter = rivet hole diameter (filled after hot driving).
```

```quiz
q: Q37 — Assertion (A): Drilled holes during riveting are always preferred. Reason (R): Rivet holes are made in plates by drilling or punching.
a | Both true, R explains A | Saying holes are made by drilling or punching does NOT explain WHY drilling is preferred!
*b | Both true, R does NOT explain A | Correct! Both facts are true, while R misses the ductility/toughness damage caused by punching.
c | A true, R false | Both statements are true.
d | A false, R true | Both statements are true.
explain:
- Drilling is preferred because punching induces cold-worked cracks and reduces ductility — not merely because both manufacturing methods exist.
```

```quiz
q: Q38 — Assertion (A): In a double-cover butt joint, no bending stress is developed. Reason (R): In a single-cover butt joint, bending stress may develop leading to distortion.
a | Both true, R explains A | R describes a single-cover joint; it does not explain why a symmetric double-cover joint has zero bending.
*b | Both true, R does NOT explain A | Correct! Both statements are individually true, yet R describes the opposite joint type.
c | A true, R false | R is true (single-cover butt joints do bend!).
d | A false, R true | A is true (symmetric double-cover eliminates eccentricity!).
explain:
- Symmetry about the main-plate axis eliminates eccentricity in double-cover butt joints.
```

```quiz
q: Q39 — Assertion (A): A joint causing smaller reduction of strength is said to be more efficient. Reason (R): Due to bolt holes, the original strength of the full section is reduced.
a | Both true, R explains A | Standard keys mark (b): R explains why strength drops, not the definition of joint efficiency ratio.
*b | Both true, R does NOT explain A | Correct per standard key — both are true facts, with A defining efficiency and R stating hole loss.
c | A true, R false | Both are true.
d | A false, R true | Both are true.
explain:
- Efficiency η = (Joint strength / Solid plate strength) × 100%; minimizing net-section loss (e.g., diamond pattern) raises η.
```

```quiz
q: Q40 — If the ratio of rivet-hole diameter to pitch (d_h / p) is 0.25, the tearing efficiency of the joint is:
a | 25% | 25% is the fraction of strength LOST, not remaining efficiency!
b | 50% | Incorrect.
*c | 75% | Correct! η = (p − d_h) / p = 1 − 0.25 = 75%.
d | 85% | Incorrect.
explain:
- Tearing efficiency per pitch = [(p − d_h)·t·σ_at] / [p·t·σ_at] = 1 − d_h/p = 1 − 0.25 = 0.75 = 75%.
```

```quiz
q: Q41 — A rivet manufacturer claims failure load in shear is 500 ± 25 N. This specification implies:
a | No rivet is weaker than 475 N or stronger than 525 N | False — normal distributions extend beyond ±1σ.
*b | The standard deviation of strength of a random sample is 25 N | Correct! Engineering ± tolerance notation denotes mean ± 1 standard deviation (μ ± σ).
c | Equal probability of failure strength being 475 N or 525 N | Incorrect interpretation.
d | ~2:1 chance strength lies in [475, 525] N | Under normality 68.3% (~2:1) is a CONSEQUENCE of σ = 25 N (b is the primary definition!).
explain:
- Under standard statistical quality notation, X = μ ± σ = 500 ± 25 N states the mean is 500 N and standard deviation is 25 N.
```

```quiz
q: Q42 — Comparing 6 identical bolts (same pitch & gauge) in a double-cover butt joint for a tension plate: (a) staggered 1–2–2–1, (b) chain 2×3, (c) wider outer-row stagger, (d) 1–2–3 diamond with 1 bolt at the outermost critical section. Which is MOST efficient?
a | Pattern (a) | Loses slightly more width or cover symmetry vs (d).
b | Pattern (b) — Chain 2×3 | Chain loses 2 holes at the outer section — lowest efficiency!
c | Pattern (c) | Outer section has 2 holes — weaker than 1 hole!
*d | Pattern (d) — Diamond (1 bolt outer) | Correct! Only 1 bolt hole deducted at the outermost critical main-plate section maximizes A_n and efficiency η!
explain:
- Compare the outermost critical section of the main plate (where the FULL load P acts): a 1-bolt leading row deducts only 1 hole, maximizing (B − 1·d₀)/B!
```

```quiz
q: Q43 — In a multi-fastener double-cover butt joint (4 rivets in a line) loaded axially, which statement is CORRECT?
a | In elastic theory all rivets carry equal forces | False — elastic shear distribution heavily overloads outer rivets (1 & 4)!
*b | In plastic theory all rivets carry equal forces | Correct! Ductile yielding redistributes force until every rivet reaches capacity equally at collapse.
c | Both elastic and plastic theories share load equally | Only plastic theory gives equal load sharing.
d | In plastic theory outer rivets 1 and 4 carry more | Backwards — that describes elastic theory before yielding!
explain:
- Elastic analysis gives a parabolic/bathtub load distribution (rivets 1 & 4 take the most load, causing "unbuttoning" in long joints).
- Plastic analysis assumes ductile yielding flattens the distribution so all rivets share P/n equally!
```

## 6. Worked Conventional Design Problems (WSM)

Two complete end-to-end design walkthroughs for exam synthesis (using `IS 800:1984` Working Stress Method):

### Problem 1 — Diamond-Pattern Double-Cover Butt Joint (`500 kN`)
- **Given:** Bridge truss diagonal flat tie bar, width `250 mm`, axial pull **`500 kN`**, gusset `22 mm`, **`22 mm` power-driven rivets** ($d' = 23.5\text{ mm}$).
- **Double shear:** $P_s = 2 \times \frac{\pi}{4}(23.5)^2 \times 100 = \mathbf{86.75\text{ kN}}$ *(governs over bearing $P_b = 155.1\text{ kN}$ on $22\text{ mm}$ gusset, or $112.8\text{ kN}$ on $16\text{ mm}$ flat!)*.
- **Rivets required:** $n = 500 / 86.75 = 5.76 \to \mathbf{6\text{ rivets}}$ arranged in **`1–2–3` diamond pattern**.
- **Flat thickness (at 1-hole outer section):** $500 \times 10^3 = 150 \times (250 - 23.5) \times t \Rightarrow t = 14.72\text{ mm} \to$ adopt **`16 mm`**.
- **Efficiency:** $\eta = \frac{250 - 23.5}{250} \times 100\% = \mathbf{90.6\%}$.

### Problem 2 — Staggered Riveted Angle Tension Member
- **Given:** `ISA 150 × 75 × 12` connected via its `150 mm` leg with 2 rows of `18 mm` rivets ($d' = 19.5\text{ mm}$), stagger pitch $p = 40\text{ mm}$, gauge $g = 60\text{ mm}$, allowable tensile stress $\sigma_{at} = 150\text{ MPa}$.
- **Critical zigzag deduction (`ABDE`):** $2(19.5) - \frac{40^2}{4 \times 60} = 39 - 6.67 = \mathbf{32.33\text{ mm}}$ *(> straight `ABC` deduction of `19.5 mm`)*.
- **Areas (WSM lug/angle formula):**
  - Connected leg $A_1 = (150 - 32.33 - 12/2) \times 12 = \mathbf{1340\text{ mm}^2}$.
  - Outstanding leg $A_2 = (75 - 12/2) \times 12 = \mathbf{828\text{ mm}^2}$.
  - Shear-lag factor $k = \frac{3A_1}{3A_1 + A_2} = \frac{4020}{4848} = \mathbf{0.829}$.
  - Effective net area $A_{\text{net}} = A_1 + k A_2 = 1340 + 0.829(828) = \mathbf{2026.5\text{ mm}^2}$.
- **Allowable tensile load:** $T = 150 \times 2026.5 \times 10^{-3} = \mathbf{304\text{ kN}}$.

```summary
Completed ALL 43 unique objective questions + both full WSM conventional design problems for Chapter 2! Tap Short Note → for the 1-page formula cheat sheet.
```
