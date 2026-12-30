## 1. Properties, Buckling & Section Classification (Q1–Q4)

Complete **100% Chapter 1 Practice Deck** — every objective question plus an extra classification check, with step-by-step derivations and exam traps.

```quiz
q: Q1 — When rolled steel sections are used in designing steel structures, the check to ensure local buckling in webs does not take place is usually not very critical because:
a | Web stiffeners are in-built in rolled sections. | Standard hot-rolled sections (ISMB, ISLB, ISHB) do NOT have built-in web stiffeners — stiffeners are welded on for plate girders.
*b | Depth-to-thickness ratio (d/t_w) of the web is appropriately adjusted. | Correct! BIS proportions rolled-section webs so d/t_w already stays safely below the local buckling limit.
c | Web depths available are small. | Deep rolled sections like ISMB 600 exist — small depth is not the reason.
d | Quality control at the time of manufacture of rolled sections is very good. | Manufacturing QC improves uniformity, not geometric buckling stability (which depends on d/t_w).
explain:
- Local web buckling stress is τ_cr = Kπ²E / [12(1−μ²)(d/t_w)²], governed strictly by the slenderness ratio d/t_w.
- In standard hot-rolled Indian sections, the web thickness t_w is already proportioned relative to clear web depth d to prevent local web buckling under normal loads.
trap: Don't confuse rolled I-beams with built-up plate girders — only plate girders routinely need transverse web stiffeners!
```

```quiz
q: Q2 — A beam is classified as plastic or non-plastic according to sectional properties. Which of these govern the classification? (1) Yield strength (2) Web depth / Web thickness (3) Flange width / Flange thickness
a | 2 and 3 | Missing yield strength f_y — IS 800 limits scale with ε = √(250/f_y)!
b | 1 and 2 | Missing flange outstand ratio b/t_f, which often governs (e.g., ISHB 400).
c | 1 and 3 | Missing web ratio d/t_w.
*d | All of the above (1, 2 and 3) | Correct! Higher f_y shrinks ε (making limits stricter), and both flange & web ratios must pass.
explain:
- Check the IS 800:2007 Table 2 limits: rolled flange b/t_f ≤ 9.4ε and web d/t_w ≤ 84ε (for mid-depth NA) to be Plastic (Class 1).
- Since ε = √(250/f_y), increasing yield strength f_y lowers ε and tightens the allowable geometric ratio — so all 3 properties (1, 2, and 3) govern!
trap: Students often forget yield strength f_y because ε = 1.0 for Fe410 — for Fe540/E350, ε < 1!
```

```quiz
q: Q3 — As per IS 800:2007, a cross-section that can develop plastic moment of resistance (M_p), but has inadequate plastic hinge rotation capacity for forming a plastic mechanism due to local buckling, is classified as:
a | Plastic section | Class 1 (Plastic) develops M_p AND has adequate rotation capacity to form a plastic collapse mechanism.
*b | Compact section | Correct! Class 2 (Compact) develops full M_p (Z_p f_y) but buckles locally before rotating enough for moment redistribution.
c | Semi-compact section | Class 3 (Semi-compact) only reaches yield stress f_y at the extreme fiber (M_d = Z_e f_y) — never develops M_p.
d | Slender section | Class 4 (Slender) buckles locally even BEFORE reaching yield stress f_y (M_d = Z_ee f_y).
explain:
- Class 1 (Plastic): M_d = Z_p f_y + full rotation capacity → plastic mechanisms OK.
- Class 2 (Compact): M_d = Z_p f_y + limited rotation → NOT for plastic mechanisms.
- Class 3 (Semi-compact): M_d = Z_e f_y (triangular stress block).
- Class 4 (Slender): M_d = Z_ee f_y (local buckling below yield).
trap: Both Plastic & Compact achieve Z_p f_y — rotation capacity (ductility) is the sole distinction!
```

```quiz
q: Q4 — Classify ISHB 400 @ 806 N/m made of Fe410 steel (f_y = 250 MPa) with b_f = 250 mm, t_f = 12.7 mm, clear web h_1 = 340.1 mm, t_w = 10.6 mm:
a | Plastic (Class 1) | Check the outstand flange: (b_f/2)/t_f = 125/12.7 = 9.84 > 9.4ε!
*b | Compact (Class 2) | Correct! Flange = 9.84 ∈ (9.4, 10.5] (Compact); web = 32.09 < 84 (Plastic). Critical element governs ⇒ Compact!
c | Semi-Compact (Class 3) | 9.84 is ≤ 10.5ε (Class 2 limit), so it is NOT forced down to Semi-Compact.
d | Slender (Class 4) | Both flange and web are far below Class 3 limits (15.7ε and 126ε).
explain:
- For Fe410, ε = √(250/250) = 1.0.
- Rolled outstand width = b_f/2 = 250/2 = 125 mm ⇒ b/t_f = 125/12.7 = 9.84. Since 9.4 < 9.84 ≤ 10.5 ⇒ Compact (Class 2).
- Web ratio = h_1/t_w = 340.1/10.6 = 32.09 < 84 ⇒ Plastic (Class 1).
- The overall section class equals the WORST (highest) class among its elements ⇒ Compact (Class 2).
trap: Always use HALF the flange width (b_f/2) for a rolled I-section outstand — never full b_f!
```

## 2. Loads, Safety Factors & Assertions (Q5–Q9)

```quiz
q: Q5 — For calculating design wind speed under IS 875 Part 3, the k₁ factor is called:
*a | Risk factor | Correct! k₁ = Risk/probability factor, k₂ = Terrain/height/structure size factor, k₃ = Topography factor.
b | Terrain, height factor | That is k₂ (terrain, height, and structure size factor).
c | Topography factor | That is k₃ (accounts for hills, ridges, and escarpments).
d | Importance factor | Importance factor is used in seismic design (IS 1893), not wind k₁.
explain:
- Design wind speed: V_z = V_b · k₁ · k₂ · k₃ (IS 875 Part 3).
- k₁ = probability (risk) coefficient · k₂ = terrain roughness, height & size factor · k₃ = topography factor.
```

```quiz
q: Q6 — The partial factor of safety for loads (γ_f) in the limit state of serviceability for steel design is taken as:
*a | 1 | Correct! Deflection, vibration, and cracking are checked under unfactored working loads (γ_f = 1.0).
b | 1.15 | 1.15 is the material safety factor γ_m for steel yielding in RCC (IS 456), not serviceability load factor γ_f.
c | 1.5 | 1.5 is γ_f for strength limit state (DL + LL collapse combinations).
d | None of these | Option (a) = 1.0 is exact.
explain:
- Limit State of Serviceability (deflection, ponding, vibration) evaluates everyday working performance, so characteristic loads are NOT amplified: γ_f = 1.0.
- Note: rare wind/DL combinations can use 0.8 or 1.2 in specific clauses, while standard serviceability takes γ_f = 1.0.
```

```quiz
q: Q7 — Fire resistance of a steel member is a function of its: (1) Mass (2) Geometry (3) Structural support condition (4) Actions to which it is subjected. Which statements are CORRECT?
a | 1 and 2 | Incomplete — end restraints and load level strongly affect critical temperature.
b | 1, 2 and 3 | Applied actions (stress utilization ratio) also directly govern failure time in fire.
c | 1, 2 and 4 | End support restraint governs thermal expansion forces and buckling resistance.
*d | 1, 2, 3 and 4 | Correct! All four factors govern how long a steel member survives under fire loading.
explain:
- Mass (heat capacity) and geometry (heated perimeter-to-area ratio, section factor) control how fast steel heats up.
- Support conditions (thermal restraint, continuity) and applied actions (load utilization ratio) control the critical temperature at which the member fails.
```

```quiz
q: Q8 — Statement (I): A through-type truss bridge is supported at the level of the upper chord. Statement (II): Wind has a tendency to overturn the bridge about the lower chord of the leeward truss.
a | Both true, Statement II explains Statement I | Standard exam keys often mark (a), but pause — check Statement I carefully!
b | Both true, Statement II does NOT explain Statement I | Statement I itself is structurally inverted for a through-type bridge.
c | Statement I true, Statement II false | Actually Statement I is false and Statement II is true!
*d | Statement I false, Statement II true | Structurally exact! A THROUGH-type bridge carries its deck at the LOWER chord (DECK-type is at the upper chord).
explain:
- Deck-type truss bridge: deck/roadway sits on the UPPER chord (trains/cars pass above the truss).
- Through-type truss bridge: deck/roadway sits at the LOWER chord (traffic passes THROUGH the truss between the chords).
- Wind lateral load pushes horizontally across the bridge elevation, tending to overturn it about the lower chord of the leeward (downwind) truss — Statement II is true.
trap: Some printed textbooks accidentally key this question as (a) — remember the real structural definition: THROUGH = lower chord, DECK = upper chord!
```

```quiz
q: Q9 — Assertion (A): Both transverse and longitudinal frames of a steel building are subjected to equal earthquake forces. Reason (R): Earthquake force is proportional to the mass of each floor.
a | Both true, R explains A | R states mass proportionality only — it does not explain equality across orthogonal frame directions.
*b | Both true, R does NOT explain A | Correct! Under uniform lateral seismic coefficient assumption both directions see equal base shear from floor mass, while R alone only explains proportionality to mass.
c | A true, R false | Lateral seismic force V_B = A_h · W IS directly proportional to floor seismic weight/mass (R is true).
d | A false, R true | Under standard equal-coefficient frame checks, A is treated as true alongside R.
explain:
- Reason (R) is true because seismic inertial force F = m · a is directly proportional to floor mass.
- However, R explains why heavier floors get larger lateral forces — NOT why the transverse and longitudinal directions carry equal force (that depends on equal seismic coefficients/symmetry). Hence (b).
```

```summary
Completed all 9 Chapter 1 practice questions! Tap Short Note → to lock in every IS 800:2007 constant, plate limit, and class formula on one page.
```
