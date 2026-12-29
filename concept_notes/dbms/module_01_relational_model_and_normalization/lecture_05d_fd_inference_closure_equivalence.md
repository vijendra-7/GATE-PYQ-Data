## 1. Testing Inferred FDs (Logical Implication)

**[[Logical Implication]]** (`F ⊨ f` or `F ⊢ f`) means every [[Relation]] instance that satisfies `F` must also satisfy `f`.

```figure
id: dbms_5d_infer_test
caption: Membership test pipeline — compute X_F⁺ and check whether every attribute of Y is contained in it.
```

```formula
F \models (X \to Y) \iff Y \subseteq X_F^+
```

| Given `F` & Query | Closure Check | Result |
| :--- | :--- | :---: |
| `{A→B, B→C}`: `A → C`? | `A⁺ = {A,B,C}` | **✓ Implied** |
| `{A→B, B→C}`: `C → A`? | `C⁺ = {C}` | **✗ Not implied** |
| `R(A..F), {AB→C, BC→AD, D→E, CF→B}`: `AB → D`? | `(AB)⁺ = {A,B,C,D,E}` | **✓ Implied** |
| Same `F`: `D → A`? | `D⁺ = {D,E}` | **✗ Not implied** |
| `R(A..G), {AG→B, B→CD, BD→E, CE→F}`: `AG → BDF`? | `(AG)⁺ = R`, `B⁺ = {B,C,D,E,F}` | **✓ CK = `AG`** |

```quiz
q: R(A..E), S₁ = {AB → C, AE → D, D → B}. Which FD set S₂ does NOT follow from S₁?
a | S₂ = {AD → C} | (AD)⁺ = {A,D,B,C} ⇒ AD → C follows from S₁.
b | S₂ = {AD → C, AE → B} | (AD)⁺ = {A,B,C,D} and (AE)⁺ = {A,B,C,D,E} ⇒ both follow.
*c | S₂ = {ABC → D, D → B} | Correct! (ABC)⁺ = {A,B,C} misses D, so ABC → D does NOT follow from S₁.
d | S₂ = {ADE → BC} | (ADE)⁺ = {A,B,C,D,E} ⇒ ADE → BC follows from S₁.
```

```summary
GATE synonyms: inferred ≡ implied ≡ derived ≡ logically implied ≡ follows from (all denoted F ⊨ f).
```

## 2. Attribute Closure Drills & GATE IT 2005

Always compute **[[Attribute Closure]]** explicitly for every option — never eyeball FD chains.

### Worksheet · `R(A, B, C, D, E, F, G, H)`

FDs: `A → B`, `CH → A`, `B → E`, `BD → C`, `EG → H`, `DE → F`.

| LHS | Verified Closure | Option Check |
| :--- | :--- | :---: |
| `{C, D, E}` | `{C, D, E, F}` | A: `CDE → AF` ✗ |
| `{A, C, G}` | `{A, B, C, E, G, H}` | B: `ACG → DH` ✗ |
| `{A, D, E}` | `{A, B, C, D, E, F}` | C: `ADE → CH` ✗ |
| **`{B, E, D}`** | **`{B, C, D, E, F}`** | **D: `BED → CF` ✓** |

```quiz
q: GATE IT 2005 Q70 — R(A..E): A→B, A→C, CD→E, B→D, E→A. Which FD is NOT implied?
a | CD → AC | (CD)⁺ = {A,B,C,D,E} ⇒ implied.
*b | BD → CD | Correct! (BD)⁺ = {B,D} misses C, so BD → CD is NOT implied.
c | BC → CD | (BC)⁺ = {A,B,C,D,E} ⇒ implied.
d | AC → BC | (AC)⁺ = {A,B,C,D,E} ⇒ implied.
```

```summary
Even for overlapping options like BD → CD, strip the shared attribute (D) and test BD → C directly.
```

## 3. Closure of an FD Set (`F⁺`)

The **[[FD Set Closure]]** `F⁺` is the set of **all FDs** derivable from `F` — *not* a set of attributes!

```formula
F^+ = \{\, f \mid F \models f \,\}
```

| Notation | Input | Output Type |
| :--- | :--- | :--- |
| **`X⁺` (`X_F⁺`)** | Attribute set `X` | Set of **attributes** |
| **`F⁺`** | FD set `F` | Set of **functional dependencies** |

```aside
label: Non-empty convention (Ramakrishnan §15.2).
In standard FD definitions X → Y, both X and Y are nonempty sets of attributes.
```

```quiz
q: Are A → B and A → AB the exact same functional dependency?
a | Yes — identical FD objects | Their RHS sets differ ({B} vs {A, B}), so they are distinct FD expressions.
*b | No — different FDs, though they mutually infer each other | Correct! {A→B} ⊨ {A→AB} (augmentation) and {A→AB} ⊨ {A→B} (RHS split).
c | No — A → AB is strictly stronger | False — both hold on the exact same instances.
d | No — A → B is strictly stronger | False — each derives the other identically.
```

```summary
Different FDs can be logically equivalent — never compare raw syntax; compare closures.
```

## 4. Counting `|F⁺|` Systematically

Group every valid `X → Y` *(non-empty `X`, non-empty `Y ⊆ X⁺`)* by `|LHS|`.

```figure
id: dbms_5d_fplus_tree
caption: Systematic counting schematic for F⁺ cardinality across LHS sizes 1 through n.
```

### Worked Example · `R(A, B, C, D)`, `F = {A → B, B → C}`

| `|LHS|` | `LHS : X⁺ (2^|X⁺| − 1)` | Subtotal |
| :---: | :--- | :---: |
| **1** | `A:ABC(7), B:BC(3), C:C(1), D:D(1)` | `12` |
| **2** | `AB:ABC(7), AC:ABC(7), AD:ABCD(15), BC:BC(3), BD:BCD(7), CD:CD(3)` | `42` |
| **3** | `ABC:ABC(7), ABD:ABCD(15), ACD:ABCD(15), BCD:BCD(7)` | `44` |
| **4** | `ABCD:ABCD(15)` | `15` |
| **Total** | **`12 + 42 + 44 + 15`** *(non-empty LHS & RHS)* | **`113`** |

```aside
label: Printed slide typo catches!
tone: warn
P65 erroneously prints AD⁺ = {A, D} and ACD⁺ = {A, C, D} — both equal {A, B, C, D} (since A → B → C), and P65 duplicates BC⁺. Also, P55 lists only 38 single-RHS FDs, omitting ACD → A, B, C, D (correct single-RHS total = 42; full multi-RHS total = 113).
```

```summary
Read the prompt carefully: single-attribute RHS counts Σ |X⁺| (= 42), while general non-empty RHS counts Σ (2^|X⁺| − 1) (= 113).
```

## 5. FD Covering (`F ⇒ G`)

FD set `F` is an **[[FD Cover]]** of `G` *(written `F ⇒ G`)* iff **every** FD in `G` is logically implied by `F` (`G ⊆ F⁺`).

```figure
id: dbms_5d_cover_equiv
caption: Strict one-way covering (F⁺ ⊃ G⁺, asymmetric) compared with mutual equivalence (F⁺ = G⁺).
```

```formula
F \text{ covers } G \iff \forall\,(X \to Y) \in G:\; Y \subseteq X_F^+
```

### Asymmetric Example · `F = {A → B, B → C}`, `G = {A → C, B → BC}`

| Direction | Closure Verification | Holds? |
| :--- | :--- | :---: |
| **`F` covers `G`?** | In `F`: `A⁺ = {A,B,C}` (`A→C` ✓), `B⁺ = {B,C}` (`B→BC` ✓) | **YES ✓** |
| **`G` covers `F`?** | In `G`: `A⁺ = {A,C}` *(misses `B`! `A ↛ B`)* | **NO ✗** |

```aside
label: D-Mart analogy.
D-Mart covers a local grocery store (stocks everything it has, plus more), but the grocery store does NOT cover D-Mart — covering is strictly one-way!
```

```summary
To prove F does NOT cover G, a single failing FD in G whose RHS escapes X_F⁺ suffices.
```

## 6. Equivalence of FD Sets (`F ≡ G`)

**[[FD Set Equivalence]]** (`F ≡ G`) means both FD sets generate the exact same closure `F⁺ = G⁺`.

```formula
F \equiv G \iff F^+ = G^+ \iff (F \text{ covers } G) \;\land\; (G \text{ covers } F)
```

| FD Sets | Verification | Verdict |
| :--- | :--- | :--- |
| `F = {A→C, AC→D, E→AD, E→H}`<br>`G = {A→CD, E→AH}` | `F ⇒ G` ✓ (`A⁺={ACD}, E⁺={EAHCD}`)<br>`G ⇒ F` ✓ | **`F ≡ G`** |
| `F₁ = {A→B, B→C}`<br>`F₂ = {A→B, A→C}`<br>`F₃ = {A→B, AB→C}` | `F₁ ⇒ F₂, F₃` ✓; `F₂, F₃ ⊭ B→C`<br>`F₂ ⇒ F₃` ∧ `F₃ ⇒ F₂` ✓ | **`F₂ ≡ F₃`**<br>*(F₁ strictly stronger)* |
| `FD₁ = {A→B, D→A, AB→C, D→BE}`<br>`FD₂ = {D→C, A→BC, D→AE}` | Both yield `A⁺ = {ABC}`, `D⁺ = {ABCDE}` | **`FD₁ ≡ FD₂`** |

```quiz
q: R(A,B,C,D), F = {A→B, B→ACD, CD→B}. Which choice accurately identifies the set(s) equivalent to F?
a | Only A: {A → B, B → CD, CD → A} | A is equivalent to F — AND so are B, C, and D!
b | Only B: {A → CD, B → A, CD → B} | B is equivalent to F — AND so are A, C, and D!
c | Only C: {A → BCD, B → A, CD → A} | C is equivalent to F — AND so are A, B, and D!
*d | All four sets (A, B, C, and D: {A→CD, B→CD, CD→AB}) | Correct! MSQ: in F and all four options A–D, A⁺ = B⁺ = (CD)⁺ = {A,B,C,D}.
```

```aside
label: Precision note on P95.
tone: warn
P95's printed explanation says "find the closure of each attribute" — slightly imprecise when composite LHS sets exist. Always check closures of EVERY LHS appearing in either set (including composite CD⁺)!
```

```summary
End of 5D. Never judge equivalence by counting arrows — verify mutual covering in both directions. Open the Short Note for the 1-page revision sheet.
```
