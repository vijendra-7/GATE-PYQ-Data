# C2 · Riveted, Bolted & Pinned Connections (Short Note)

Every IS 800:2007 bolt, HSFG, prying & pin formula plus key limits on one page.

- **Rivets & grades:** `IS 1929 / 2155` (MS), `IS 1149` (HT); max grip `≤ 4d`; nominal dia measured **cold**. Grade `x.y`: `f_ub = 100x`, `f_yb = 0.1y·f_ub`.
- **Partial safety factors:** `γ_mb = 1.25` · `γ_m0 = 1.1` · `γ_m1 = 1.25` · `γ_mf = 1.1` (service) / `1.25` (ultimate).
- **Hole dia `d₀`:** `12–14: +1` · `16–24: +2` · `>24: +3 mm` · `A_nb ≈ 0.78 A_sb`.
- **Pitch:** `p_min = 2.5d` · Tension `min(16t, 200)` · Comp `min(12t, 200)` · Any 2 `min(32t, 300)` · Edge line `min(100+4t, 200)`.
- **Edge/end:** `min 1.7d₀` (sheared) / `1.5d₀` (rolled/sawn) · `max 12tε`.
- **Tacking bolts:** Plates `32t/300` (weather `16t/200`) · T/Angle/Ch: `600` (C) / `1000 mm` (T).
- **Bearing shear `V_dsb`:** `[f_ub/(√3·γ_mb)](n_n A_nb + n_s A_sb) · β_lj · β_lg · β_pkg`.
- **Reductions:** `β_lj` (`l_j > 15d`): `1.075 − 0.005 l_j/d ∈ [0.75, 1]` · `β_lg` (`l_g > 5d`): `8d/(3d+l_g)` · `β_pkg` (`t > 6 mm`): `1 − 0.0125 t_pkg`.
- **Bearing `V_dpb`:** `2.5 k_b d t (f_u/γ_mb)`, `k_b = min(e/3d₀, p/3d₀ − 0.25, f_ub/f_u, 1)`.
- **Interaction:** `(V_sb/V_db)² + (T_b/T_db)² ≤ 1.0`.
- **HSFG `V_dsf`:** `μ_f n_e K_h F₀ / γ_mf` (`F₀ = 0.7 f_ub A_nb`; `K_h = 1.0 / 0.85 / 0.7`; tighten by turn-of-nut, torque control, or `0.4 mm` feeler washer).
- **Prying force:** `T = T_e + Q`, `Q = (l_v/2l_e)[T_e − βηf₀b_et⁴/(27l_el_v²)]`.
- **Pin (fixed / rotating):** Shear `0.6 / 0.5 f_yp A` · Bearing `1.5 / 0.8 f_yp d t` · Flexure `1.5 / 1.0 f_yp Z`.
- **Quick rules:** Lap `≥ max(4t, 40 mm)` · Unwin `φ = 6.04√t` · Efficiency `η = 1 − d₀/p` · Plastic theory shares load equally.
