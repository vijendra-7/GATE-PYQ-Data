# Lecture 12 · Tuple Relational Calculus (Short Note)

Declarative, first-order logic query language over sets — core RA translations, quantifier rules, safety, and Codd's equivalence.

- **Syntax & semantics**: `{ t | P(t) }`, `t[A]`/`t.A` reads [[Attribute]] `A`, `t ∈ r` checks membership. Strictly **set-based** (like [[Relational Model]] & RA — zero duplicates); SQL uses **bags (multisets)**.
- **RA → TRC map**: `σ`: `{ t | t ∈ r ∧ t[B]=17 }` · `Π`: `{ t | ∃p ∈ r (t[A]=p[A]) }` · `∪`/`∩`/`−`: `∨` / `∧` / `∧ t ∉ s` · `×` & `⋈`: `∃p ∈ r ∃q ∈ s (...)` (equate all common columns once for `⋈`) · `÷`: `{ t | t ∈ Π_(R−S)(r) ∧ ∀u ∈ s (tu ∈ r) }` · `ρ`: handled by variable names & assignments.
- **Quantifier rules**: `∀x ∈ P (f(x)) ≡ ∀x (x ∈ P ⇒ f(x))` (**`∀` pairs with `⇒`**) · `∃x ∈ P (f(x)) ≡ ∃x ((x ∈ P) ∧ f(x))` (**`∃` pairs with `∧`**). Never mix `∀p ∈ S ⇒ ...`.
- **Free vs bound**: Output variable(s) left of `|` stay **FREE**; all other variables **must be BOUND** (`∃`/`∀`). **TRC-1** (`Relation → Result`) projects left of `|`; **TRC-2** (`Result → Logic`) uses one free `t` with `t = x` or `t.col = x.col`.
- **Max/min trap**: Always bind `t ∈ S`! Without it, `{ t | ∀p ∈ salary (p.a ≤ t.a) }` leaks values above max and `{ t | ∀x ∈ S (t.a ≤ x.a) }` leaks values like `30` below min (unsafe).
- **Minimal tables & self-joins**: `sid` for boat 103 uses `Reserves` only; `sid` for red boat uses `Reserves + Boats`; `sname` adds `Sailors`. **"At least two boats"** requires `R1.bid ≠ R2.bid` (never just `R1 ≠ R2` or `day ≠ day`).
- **"All" & "all red" traps**: All red boats uses `∀B ∈ Boats (B.color = 'red' ⇒ ∃R ...)` ≡ `∀B ∈ Boats (B.color ≠ 'red' ∨ ∃R ...)` (never `∧`). Keep `P.sname = S.sname` **outside** `∀B ∈ Boats` to stay safe if `Boats = ∅`.
- **Safety & expressive power**: **Safe** = finite + draws only from active DB domain & query literals. `{ t | t ∉ S }` is classic **unsafe** (`Infinite ⇒ Unsafe`, but `Unsafe ⇏ Infinite` under finite [[Domain Constraint|domains]]). By Codd's theorem: **`Safe DRC ≡ Safe TRC ≡ RA < All TRC`** (DRC not required for GATE).
