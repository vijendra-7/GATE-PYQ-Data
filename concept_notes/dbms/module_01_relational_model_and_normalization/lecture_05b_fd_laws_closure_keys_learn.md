## 1. Legal Instances & Composite Violations (Plain-English First)

Remember two simple facts from 5A:
1. FDs are **sets of attributes**, so order never matters: **`AB → C`** is identical to **`BA → C`**.
2. A **legal instance** obeys every rule on the schema, and a **valid FD** holds in *every* legal instance.

**Watch out for composite RHS violations:**
Suppose `AB → CD` holds, and you see two rows:
- `t₁ = (1, 2, 5, 9)`
- `t₂ = (1, 2, 5, 8)`

Both rows share `(A, B) = (1, 2)` and even share `C = 5`, yet **`D` differs (`9 ≠ 8`)**! That single difference in **`C` OR `D`** (not necessarily both!) is enough to **violate** `AB → CD`.

```aside
label: Schema vs Instance reminder (GATE 1994 Q3.7).
Seeing unique values in column A of ONE snapshot table does NOT make A a [[Candidate Key]] — tomorrow's row could duplicate A!
```

```summary
From one table instance alone, you can only DISPROVE FDs — never prove a schema FD holds forever.
```

## 2. Armstrong's 3 Axioms (Deriving Hidden FDs)

If someone tells you *"RollNo determines Student"* and *"Student determines Hostel"*, you immediately know *"RollNo determines Hostel"* — even without checking the table! **[[Armstrong's Axioms]]** formalize that exact deduction into **3 building blocks** that generate *every* valid FD rule:

| Axiom | Rule | Everyday Example |
| :--- | :--- | :--- |
| **1. Reflexivity** | `Y ⊆ X ⇒ X → Y` | Knowing `(Name, Age)` lets you know `Name` (`AB → A`) |
| **2. Augmentation** | `X → Y ⇒ XZ → YZ` | If `RollNo → Dept`, then `(RollNo, Year) → (Dept, Year)` |
| **3. Transitivity** | `X → Y, Y → Z ⇒ X → Z` | `(Title, Year) → StudioName → StudioAddr` ⇒ `(Title, Year) → StudioAddr` |

**Why Augmentation can never fail (3-line proof by contradiction):**
Suppose `X → Y` holds, yet `XZ → YZ` failed. Then two rows would share the same `(X, Z)` while differing on `(Y, Z)`. Since their `Z` values match, their **`Y` values must differ** — directly violating `X → Y`!

```summary
These 3 axioms are complete: every other valid FD law (Decomposition, Union, Pseudotransitivity, Composition) is derived from them!
```

## 3. Split & Combine Rules (Don't Split the LHS!)

Think of `X → Y` as ***"`X` together is powerful enough to lock down `Y`."***
- If you know `X` locks down `Y` **and** `Z`, then `X` alone obviously locks down `Y` alone, and `Z` alone (**RHS Split ✓**).
- **Can you split the LHS?** **NO!** Think of your home address: **`Pincode + HouseNo → Location`** holds, yet `Pincode` alone cannot find your house, and `HouseNo` alone could be in any city!

```figure
id: fd_split_combine_matrix
caption: RHS allows BOTH Combine & Split; LHS allows Combine ONLY (splitting LHS is strictly INVALID!).
```

**Counterexample table proving `XY → Z ⇏ X → Z` and `Y → Z`:**

| `X` | `Y` | `Z` |
| :---: | :---: | :---: |
| `1` | `2` | `3` |
| `1` | `3` | `4` |
| `2` | `3` | `5` |

- `XY → Z` holds (all pairs `(1,2), (1,3), (2,3)` are distinct).
- `X → Z` **fails** (`X = 1` gives `Z = 3` and `4`); `Y → Z` **fails** (`Y = 3` gives `Z = 4` and `5`)!

**Two more handy derived rules:**
- **[[Pseudotransitivity]]:** `X → Y` and `WY → Z` ⇒ **`WX → Z`** *(augment `X → Y` with `W`, then apply transitivity)*.
- **Composition:** `X → Y` and `Z → W` ⇒ **`XZ → YW`**.
- **Converse fallacy:** `X → Y ⇏ Y → X` (`IFSC → Bank` never implies `Bank → IFSC`).

```summary
Easy memory hook: Combine on BOTH sides (✓), split ONLY the right side (RHS ✓, LHS ✗)!
```

## 4. Attribute Closure (`X⁺`) — Step-by-Step "Push Out"

Suppose you know column `A`, and you ask: *"Which **other** columns can I deduce from `A` using our rulebook `F`?"* The complete list of columns you can unlock is called the **[[Attribute Closure]] `X⁺`**.

```figure
id: fd_closure_pushout
caption: Ullman Fig. 3.4 — Push outward from X using FDs in F until no new attribute can be added.
```

**Watch Algorithm 3.7 trace `A⁺` for `F = {A → B, B → C, BC → D}`:**
1. **Start** with what you're given: `res = {A}`.
2. **Pass 1:** Does any rule's LHS sit inside `{A}`? Yes, `A → B`! Add `B` → `res = {A, B}`.
3. **Pass 2:** `B → C` fires! Add `C` → `res = {A, B, C}`.
4. **Pass 3:** Both `B` and `C` are now inside `res`, so `BC → D` fires! Add `D` → `res = {A, B, C, D}`.
5. **Stop** — nothing else fires ⇒ **`A⁺ = {A, B, C, D}`**!

```aside
label: Common closure trap!
tone: warn
Just because AB → ABC is valid does NOT mean (AB)⁺ = {A, B, C}! You must keep firing rules until NO new attribute can be added.
```

```quiz
q: GATE CSE 2006 Q70 — Given AB→CD, AF→D, DE→F, C→G, F→E, G→A. Which closure is FALSE?
a | {CF}⁺ = {ACDEFG} | TRUE: C→G, F→E, G→A, AF→D yield {A,C,D,E,F,G}.
b | {BG}⁺ = {ABCDG} | TRUE: G→A and AB→CD yield {A,B,C,D,G}.
*c | {AF}⁺ = {ACDEFG} | Correct (FALSE)! {AF} → {A,D,F} (AF→D) → {A,D,E,F} (F→E). B, C, and G are unreachable!
d | {AB}⁺ = {ABCDG} | TRUE: AB→CD and C→G yield {A,B,C,D,G}.
explain:
- Notice attribute B never appears on any RHS — so only sets containing B can reach B (rules out B being in {AF}⁺ immediately!).
- Trace {AF}⁺: {A, F} → {A, D, F} (AF → D) → {A, D, E, F} (F → E). Now stop — no remaining FD has its full LHS inside {A, D, E, F}.
- True closure is {A, D, E, F}, NOT {A, C, D, E, F, G}!
```

```summary
Think of closure as unlocking doors: start with your keys X, collect every new key whose lock opens, and stop when stuck!
```

## 5. Defining Superkeys & Candidate Keys with Closure

Earlier we defined keys by talking about *"unique rows"*. Closure gives us a **mechanical test** that works in seconds:
- **[[Superkey]] (`X`):** `X` unlocks the **entire table** (`X⁺ = R`).
- **[[Candidate Key]] (`X`):** `X` is a **minimal** superkey — `X⁺ = R`, AND dropping *any* single attribute breaks full closure (`Y⁺ ≠ R` for every proper subset `Y ⊂neq X`).
- **[[Essential Attribute]] shortcut:** If an attribute `E` **never appears on any RHS**, nothing else can unlock `E` — so **`E` MUST sit inside every Candidate Key!** Always start your CK search from the essential attributes.

**Worked walkthrough — Exam Sheet P152:**
`R(A, B, C, G, H, I)` with `A → BCG`, `BC → GH`, `B → G`, `G → A`, `C → I`:
1. `A⁺`: `A → BCG`, `C → I`, `BC → GH` ⇒ **`{A, B, C, G, H, I} = R`** → CK **`{A}`**!
2. `B⁺`: `B → G → A` ⇒ **`R`** → CK **`{B}`**!
3. `G⁺`: `G → A` ⇒ **`R`** → CK **`{G}`**!
4. Check remaining `{C, H, I}`: `(CHI)⁺ = {C, H, I} ≠ R`.
5. **Superkeys:** any subset containing `A`, `B`, or `G` = `2⁶ − 2³ = 64 − 8 = 56`!

```summary
In Ullman & most GATE questions, bare "Key" means Candidate Key. Primary Key is chosen by the designer — never deduced from FDs alone!
```

## 6. Solving GATE Candidate Key Questions (Step-by-Step)

**Fast 3-step recipe for every GATE CK question:**
1. List all attributes appearing on **any RHS**. Whatever is **missing** = Essential Attributes (eliminate any option lacking them!).
2. Compute closure of the Essential set. If it equals `R`, you're done!
3. Otherwise, add 1 attribute at a time and test closure + minimality.

```quiz
q: GATE CSE 2005 Q78 — R(A,B,C,D,E,H) with A→B, BC→D, E→C, D→A. Candidate keys?
a | AE, BE | Both lack essential attribute H (never on RHS).
b | AE, BE, DE | All lack essential attribute H (never on RHS).
c | AEH, BEH, BCH | BCH lacks essential attribute E — (BCH)⁺ = {A,B,C,D,H} ≠ R.
*d | AEH, BEH, DEH | Correct! Essential = {E, H}; (EH)⁺ = {C,E,H}. Adding A, B, or D gives all 3 CKs.
explain:
- Step 1: RHS attributes are {A, B, C, D}. Missing from every RHS: E and H ⇒ every CK MUST contain {E, H}. (Instantly eliminates A, B, C!)
- Step 2: Test (EH)⁺ = {C, E, H} (via E → C) ≠ R.
- Step 3: Add each remaining attribute from {A, B, D}:
- (AEH)⁺: E→C, A→B, BC→D ⇒ {A,B,C,D,E,H} = R ✓
- (BEH)⁺: E→C, BC→D, D→A ⇒ {A,B,C,D,E,H} = R ✓
- (DEH)⁺: E→C, D→A, A→B ⇒ {A,B,C,D,E,H} = R ✓
- All three are minimal (size 3, and (EH)⁺ ≠ R).
```

```summary
Finished Learn mode for DBMS 5B! Tap Practice → for ALL 14 drills & GATE PYQs with full step-by-step solutions!
```
