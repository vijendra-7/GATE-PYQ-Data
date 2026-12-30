### Q1 · Pay(Employee, Grade, Salary) Minimal Cover Check
```quiz
q: In Pay(Employee, Grade, Salary), given F = { E → G, E → S, G → S } (obtained from E → GS and G → S), is F a minimal cover of itself?
a | Yes, because every RHS has a single attribute | Single-attribute RHS is only condition 1; redundancy must also be checked.
*b | No, because E → S is redundant and can be removed to yield { E → G, G → S } | Correct! E → G and G → S already imply E → S by transitivity.
c | No, because G → S is redundant and can be removed | Without G → S, G⁺ = { G }, which misses S.
d | No, because E → G is redundant and can be removed | Without E → G, E⁺ = { E, S }, which misses G.
explain: A minimal cover must have no redundant FDs and no extraneous attributes.
- Test E → S: remove it and compute E⁺ in { E → G, G → S }. E → G gives { E, G }, and G → S gives { E, G, S }. Since S ∈ E⁺, E → S is redundant.
- Test E → G in { E → G, G → S }: without it, E⁺ = { E } ∌ G (essential).
- Test G → S in { E → G, G → S }: without it, G⁺ = { G } ∌ S (essential).
- Final minimal cover: { E → G, G → S }.
trap: Having a single attribute on every RHS does NOT guarantee minimality — you still must check for extraneous LHS attributes and redundant FDs.
```

### Q2 · Testing B in AB → C
```quiz
q: Given F = { AB → C, A → B }, is attribute B extraneous on the LHS of AB → C?
*a | Yes, because A⁺ = { A, B, C } in F contains C | Correct! Replacing AB → C with A → C preserves the exact closure of F.
b | No, because A⁺ = { A, B } without AB → C does not contain C | You must NOT drop AB → C when testing LHS extraneity.
c | No, because B⁺ = { B } does not contain C | B⁺ tests whether A is extraneous, not B.
d | Yes, because every multi-attribute LHS has at least one extraneous attribute | Multi-attribute LHS attributes are only extraneous if the remaining LHS determines the RHS in F.
explain: To check whether B is extraneous in AB → C, compute ({ AB } - { B })⁺ = A⁺ inside the FULL set F.
- Start with { A }.
- Using A → B: add B → { A, B }.
- Using AB → C: add C → { A, B, C }.
- Since C ∈ A⁺, B IS extraneous.
- Equivalence check: F = { AB → C, A → B } ≡ F' = { A → C, A → B }, since (AB)⁺ = ABC in F' and A⁺ = ABC in F.
trap: Removing AB → C before computing A⁺ yields { A, B } and misses C — a classic false negative.
```

### Q3 · Testing A in AB → C
```quiz
q: Given F = { AB → C, A → B }, is attribute A extraneous on the LHS of AB → C?
a | Yes, because A → B implies A can be dropped | A → B lets you drop B (not A) from AB → C.
b | Yes, because AB⁺ = { A, B, C } contains C | You must compute the closure of { AB } - { A } = { B }, not { AB }.
*c | No, because B⁺ = { B } in F does not contain C | Correct! B alone cannot determine C, so A is essential on the LHS.
d | Cannot be determined without splitting AB into two FDs | AB is on the LHS, not the RHS; LHS attributes are never split.
explain: To test whether A is extraneous in AB → C, drop A from the LHS and compute B⁺ in the full set F.
- Neither A → B nor AB → C has LHS ⊆ { B }.
- Therefore B⁺ = { B }, which does NOT contain C.
- Hence A is NOT extraneous.
trap: Do not confuse which attribute is dropped: A → B means B follows from A, so B is redundant in AB — not A.
```

### Q4 · Spot the Common Mistake in Extraneous LHS Testing
```quiz
q: A student tests whether attribute A is extraneous in XA → Y within FD set F. Which of the following procedures is mathematically CORRECT (avoiding both false negatives and false positives)?
a | First remove XA → Y from F, then compute X⁺ in F - { XA → Y } and check if Y ⊆ X⁺ | Fails on { AB → C, A → B } (false negative: misses that B is extraneous).
b | First replace XA → Y with X → Y in F, then compute X⁺ in the modified set and check if Y ⊆ X⁺ | Circularly guarantees Y ⊆ X⁺ for EVERY attribute (false positive: works even on { AB → C } alone!).
*c | Keep F unmodified, compute X⁺ in F, and check if Y ⊆ X⁺ | Correct! Neither false negatives nor circular false positives can occur.
d | Compute (XA)⁺ in F and check if Y ⊆ (XA)⁺ | Always true for every FD in F — tests nothing.
explain: Compare the three procedures on concrete counterexamples:
- Option a (drop FD first): On F = { AB → C, A → B }, testing B gives A⁺ = { A, B } ∌ C, falsely declaring B non-extraneous.
- Option b (replace FD first): On R(A, B, C, D) with F = { AB → C }, true A⁺ = { A } ∌ C so B is essential. Replacing AB → C with A → C first trivially produces A⁺ = { A, C }, falsely deleting B.
- Option c (keep full F): On F = { AB → C, A → B }, A⁺ = { A, B, C } ⊇ C (correctly flags B). On { AB → C }, A⁺ = { A } ∌ C (correctly keeps B).
- Option d: (XA)⁺ always includes Y whenever XA → Y ∈ F.
trap: Never confuse the LHS extraneity rule (keep FD in F) with the redundant-FD rule (drop FD from F).
```

### Q5 · Extraneous LHS Attributes in R(P, Q, R, S)
```quiz
q: Suppose a relational schema R(P, Q, R, S) has F = { P → QR, Q → R, P → Q, PQ → R }. Which statement about extraneous attributes on the LHS of FDs in F is TRUE?
a | Only P is extraneous in PQ → R | Q⁺ = { Q, R } shows P is extraneous, but check Q too: P⁺ = { P, Q, R } also contains R!
b | Only Q is extraneous in PQ → R | P⁺ = { P, Q, R } shows Q is extraneous, but check P too: Q⁺ = { Q, R } also contains R!
*c | Individually, both P and Q test as extraneous in PQ → R (though only ONE may be deleted at a time) | Correct! Q⁺ = { Q, R } ⊇ R and P⁺ = { P, Q, R } ⊇ R; removing P leaves duplicate Q → R, while removing Q leaves P → R.
d | Neither P nor Q is extraneous in PQ → R | Both single-attribute closures already contain R.
explain: Check every FD with more than one attribute on the LHS:
- P → QR, Q → R, P → Q each have a single attribute on the LHS, so nothing to check there.
- In PQ → R, test P: compute Q⁺ in F. Using Q → R, Q⁺ = { Q, R } ⊇ R → P is extraneous (dropping P yields Q → R, already in F).
- Revisiting original F, test Q in PQ → R: compute P⁺ in F. Using P → QR, P⁺ = { P, Q, R } ⊇ R → Q is also extraneous (dropping Q yields P → R, which follows from P → QR).
trap: Never delete both P and Q simultaneously — pick one, update F, and re-test.
```

### Q6 · Deleting Both Extraneous Attributes Simultaneously
```quiz
q: When testing α → β under F, if two attributes A₁ and A₂ in α both pass the individual extraneity test under F, what must the canonical cover algorithm do?
a | Delete both A₁ and A₂ together in one step to save time | Deleting both can produce an inequivalent FD set (e.g., ∅ → R or C → B).
*b | Pick only one of A₁ or A₂, delete it to form F', and then re-test remaining attributes under F' | Correct! Extraneity of the second attribute can disappear once the first is removed.
c | Keep both attributes because ties mean neither is extraneous | Keeping both leaves a redundant attribute and fails irreducibility.
d | Delete the entire FD α → β immediately | Only delete the entire FD if it actually fails the redundancy test in F - { α → β }.
explain: Individual extraneity holds one removal at a time against the current F.
- In F = { P → QR, Q → R, P → Q, PQ → R }, both P and Q test extraneous in PQ → R, yet deleting both yields the invalid ∅ → R.
- In Korth's example F = { A → BC, B → AC, C → AB }, both B and C test extraneous on the RHS of A → BC, yet deleting both drops all rules out of A — picking one yields distinct canonical covers.
trap: Always update F after each single attribute deletion before checking another attribute.
```

### Q7 · Flawed Textbook Slide Rule: "Contains A" vs. "Contains β"
```quiz
q: Consider a textbook rule stating: "To test if A ∈ α is extraneous in α → β under F, (1) compute (α - { A })⁺ using F, and (2) check that (α - { A })⁺ contains A." Which statement accurately evaluates Step 2?
a | Step 2 is both necessary and sufficient for A to be extraneous | It fails on F = { A → C, AB → C }.
*b | Step 2 is sufficient but NOT necessary; it should check that (α - { A })⁺ contains β | Correct! If A ∈ (α - { A })⁺ then β necessarily follows too, yet B can be extraneous in AB → C even when B ∉ A⁺.
c | Step 2 is necessary but NOT sufficient | If A ∈ (α - { A })⁺, then α ⊆ (α - { A })⁺, so α → β always forces β ⊆ (α - { A })⁺.
d | Step 2 is neither necessary nor sufficient | Whenever A ∈ (α - { A })⁺, A truly IS extraneous.
explain: Let γ = α - { A }.
- Sufficiency: if A ∈ γ⁺, then γ ∪ { A } = α ⊆ γ⁺; since α → β ∈ F, β ⊆ γ⁺, so A is indeed extraneous.
- Failure of necessity (counterexample): in F = { A → C, AB → C }, test if B is extraneous in AB → C. Here γ⁺ = A⁺ = { A, C }. It does NOT contain B, yet it DOES contain β = C, so B IS extraneous!
- Correct Step 2: check that (α - { A })⁺ contains ALL attributes of β.
trap: Memorizing "contains A" misses cases where the remaining LHS reaches the RHS directly without first determining A.
```

### Q8 · Extraneous LHS Attributes in the 9-FD Set
```quiz
q: Given F = { AC → G, ACD → B, BC → D, CG → B, CG → D, CE → A, CE → G, D → E, D → G }, which attributes are individually extraneous on the LHS of their respective FDs?
a | A in AC → G and C in ACD → B | C⁺ = { C } ∌ G and (AD)⁺ = { A, D, E, G } ∌ B.
b | Only D in ACD → B | Check A in ACD → B too: (CD)⁺ = { C, D, E, G, A, B } contains B!
*c | Both A and D individually in ACD → B (and none in any other FD) | Correct! (CD)⁺ and (AC)⁺ both contain B, while C⁺ = { C }, (AD)⁺ = { A, D, E, G }, and all other single-attribute closures fail to hit the RHS.
d | D in ACD → B and E in CE → G | C⁺ = { C } does not contain G, so E is essential in CE → G.
explain: Test every multi-attribute LHS under the full set F:
- Single-attribute closures: A⁺ = A, B⁺ = B, C⁺ = C, E⁺ = E, G⁺ = G, D⁺ = { D, E, G }.
- Because A⁺, B⁺, C⁺, E⁺, G⁺ are all trivial singletons, NO attribute is extraneous in AC → G, BC → D, CG → B, CG → D, CE → A, or CE → G.
- ACD → B:
  - Test A: (CD)⁺ = { C, D } → { C, D, E, G } (via D→E, D→G) → { A, C, D, E, G } (via CE→A) → { A, B, C, D, E, G } (via CG→B). Contains B → A IS extraneous (replaces ACD → B with CD → B).
  - Test C: (AD)⁺ = { A, D } → { A, D, E, G }. Does NOT contain B → C is NOT extraneous.
  - Test D: (AC)⁺ = { A, C } → { A, C, G } (via AC→G) → { A, B, C, G } (via CG→B) → { A, B, C, D, E, G }. Contains B → D IS extraneous (replaces ACD → B with AC → B).
trap: Do NOT delete both A and D together from ACD → B — C⁺ = { C } ∌ B. Note that deleting D gives AC → B while deleting A gives CD → B; both resulting FDs turn out redundant in the next step.
```

### Q9 · Removing Redundant FDs from F1
```quiz
q: Starting with F1 = { AC → G, CD → B, BC → D, CG → B, CG → D, CE → A, CE → G, D → E, D → G }, which FDs are removed when scanning top-to-bottom for redundancy?
a | Only CD → B | Continue scanning past CG → B: CG → D and CE → G are also redundant!
b | CD → B and CG → B | Without CG → B, (CG)⁺ = { C, G, D, E, A } misses B, so CG → B is essential.
*c | CD → B, CG → D, and CE → G | Correct! Leaving { AC → G, BC → D, CG → B, CE → A, D → E, D → G }.
d | AC → G, CD → B, and CE → G | Without AC → G, (AC)⁺ = { A, C } misses G, so AC → G is essential.
explain: Scan F1 in order, deleting each FD found redundant before testing the next:
1. AC → G: (AC)⁺ = { A, C } ∌ G → Keep.
2. CD → B: (CD)⁺ = { C, D, E, G, A, B } (via D→E, D→G, CE→A, CG→B) ∋ B → Remove.
3. BC → D: (BC)⁺ = { B, C } ∌ D → Keep.
4. CG → B: (CG)⁺ = { C, G, D, E, A } (via CG→D, D→E, CE→A) ∌ B → Keep.
5. CG → D: (CG)⁺ = { C, G, B, D } (via CG→B, BC→D; extends to E, A) ∋ D → Remove.
6. CE → A: (CE)⁺ = { C, E, G, B, D } (via CE→G, CG→B, BC→D) ∌ A → Keep.
7. CE → G: (CE)⁺ = { C, E, A, G, B, D } (via CE→A, AC→G, CG→B, BC→D) ∋ G → Remove.
8. D → E: D⁺ = { D, G } ∌ E → Keep.
9. D → G: D⁺ = { D, E } ∌ G → Keep.
- Final minimal cover: { AC → G, BC → D, CG → B, CE → A, D → E, D → G }.
trap: Always test the remaining FDs after removing each redundant FD — stopping halfway leaves redundant rules like CG → D and CE → G behind.
```

### Q10 · Canonical Cover of R(w, x, y, z)
```quiz
q: Suppose a relational schema R(w, x, y, z) has F = { x → w, wz → xy, y → wxz }. Find the canonical cover Fc (minimal set of functional dependencies).
a | { x → w, wz → x, y → x, y → z } | (wz)⁺ = { w, z, x } misses y; wz → y cannot be derived!
b | { x → w, wz → y, y → w, y → x, y → z } | y → w is redundant because y → x and x → w imply y → w.
*c | { x → w, wz → y, y → x, y → z } | Correct! Both wz → x and y → w are eliminated, and no remaining FD or LHS attribute is redundant.
d | { x → w, wz → y, y → w, y → z } | Without y → x, y⁺ = { y, w, z } misses x.
explain: Follow the two-step walkthrough on F = { x → w, wz → xy, y → wxz }:
- Step 1 (LHS extraneity in F): x → w and y → wxz have single-attribute LHS. In wz → xy, w⁺ = { w } and z⁺ = { z }, so neither w nor z is extraneous.
- Step 2 (Split RHS): { x → w, wz → x, wz → y, y → w, y → x, y → z }.
  - x → w: x⁺ = { x } ∌ w → Keep.
  - wz → x: (wz)⁺ = { w, z, y, x } (via wz → y, y → x) ∋ x → Remove.
  - wz → y: (wz)⁺ = { w, z } ∌ y → Keep.
  - y → w: y⁺ = { y, x, z, w } (via y → x, x → w) ∋ w → Remove.
  - y → x: y⁺ = { y, z } ∌ x → Keep.
  - y → z: y⁺ = { y, x, w } ∌ z → Keep.
- Result: Fc = { x → w, wz → y, y → x, y → z } (Korth combined form: { x → w, wz → y, y → xz }).
trap: Do not delete wz → y thinking wz → x covers it — x only determines w, never y or z.
```

### Q11 · Multiple Minimal Covers of F = { A → BC, B → AC, C → AB }
```quiz
q: Consider F = { A → BC, B → AC, C → AB }. Which of the following sets is NOT a valid minimal cover (in Navathe or Korth form) of F?
a | { A → C, B → C, C → A, C → B } | Valid! This is Fm1 (4 FDs, irreducible).
b | { A → B, B → C, C → A } | Valid! This is Fm2 (3 FDs, irreducible 3-cycle).
c | { A → B, B → A, B → C, C → B } | Valid! This is Fm3 (4 FDs, irreducible).
*d | { A → B, B → A, C → A } | Invalid! C⁺ = { C, A, B } covers C, but A⁺ = { A, B } and B⁺ = { A, B } never reach C!
explain: First split F into { A → B, A → C, B → A, B → C, C → A, C → B }. Every minimal cover must keep A⁺ = B⁺ = C⁺ = { A, B, C }.
- Option a (Fm1): drop A → B and B → A. All closures equal ABC; irreducible (4 single-RHS FDs; Korth: { A → C, B → C, C → AB }).
- Option b (Fm2): drop A → C, B → A, and C → B. All closures equal ABC; irreducible (3 FDs).
- Option c (Fm3): drop A → C and C → A. All closures equal ABC; irreducible (4 single-RHS FDs; Korth: { A → B, B → AC, C → B }).
- Option d: { A → B, B → A, C → A } has NO FD with C on the RHS, so A⁺ = { A, B } ∌ C — NOT equivalent to F!
trap: Korth's canonical-cover listing from the same set shows 4 covers ({ A→B, B→C, C→A }, { A→B, B→AC, C→B }, { A→C, C→B, B→A }, { A→C, B→C, C→AB }); by symmetry, { A → BC, B → A, C → A } is a 5th valid cover.
```

### Q12 · StackExchange Question: Number of FDs in Minimal Cover of F
```quiz
q: Let F = { PQ → R, PR → Q, Q → S, QR → P, PQ → T } where F is a set of FDs of a relation R(PQRST). Why did the instructor flag "The number of functional dependencies in a minimal cover of F is ____" as flawed, AND what are the exact irreducible counts for this specific F?
a | 3 in Navathe form and 2 in Korth form; minimal covers are always unique | None of PQ → R, PR → Q, Q → S, QR → P can be dropped.
*b | Asking "the number of FDs" without extra criteria is ill-posed in general (minimal covers need not share one count); for this specific F, Navathe single-RHS gives 5 and Korth combined-RHS gives 4 | Correct! All 5 single-RHS FDs are essential, and combining same-LHS FDs merges PQ → R and PQ → T into PQ → RT (4 FDs).
c | 4 in Navathe form because PQ → T is redundant | Without PQ → T, (PQ)⁺ = { P, Q, R, S } misses T.
d | 6 in Navathe form because Q → S splits into two FDs | Q → S already has a single attribute on both sides.
explain: Test every FD in F = { PQ → R, PR → Q, Q → S, QR → P, PQ → T }:
- Single-attribute closures: P⁺ = { P }, Q⁺ = { Q, S }, R⁺ = { R } → NO LHS attribute is extraneous in any FD.
- Redundancy tests:
  - PQ → R: without it, (PQ)⁺ = { P, Q, S, T } ∌ R (essential).
  - PR → Q: without it, (PR)⁺ = { P, R } ∌ Q (essential).
  - Q → S: without it, Q⁺ = { Q } ∌ S (essential).
  - QR → P: without it, (QR)⁺ = { Q, R, S } ∌ P (essential).
  - PQ → T: without it, (PQ)⁺ = { P, Q, R, S } ∌ T (essential).
- Thus Navathe single-RHS form gives 5 FDs (note: PQ → T could instead be replaced by PR → T or QR → T, still 5 FDs).
- Korth combined-RHS form merges the one shared-LHS pair (e.g., PQ → RT), yielding 4 FDs.
trap: In general, minimal-cover FD count isn't even constant for a single convention (see Q11), AND Navathe vs. Korth disagree on combining same-LHS FDs — always demand explicit criteria before treating FD count as unique.
```

### Q13 · Minimal vs. Minimum & Additional Criteria
```quiz
q: Which statement accurately describes the relationship between "minimal cover" and "minimum cover" (plus Navathe's additional criteria)?
a | "Minimal cover" strictly means the equivalent FD set with the globally smallest number of FDs | That defines "minimum", not "minimal" (irreducible).
b | Every FD set has a unique minimal cover, so tie-breaking criteria are unnecessary | F = { A → BC, B → AC, C → AB } has 5 distinct minimal covers.
*c | "Minimal cover" means irreducible (no FD or attribute can be removed); when multiple minimal covers exist, extra criteria like smallest FD count or smallest total length must be specified | Correct! Different minimal covers can have different FD counts.
d | Adding an extra criterion like smallest total length always preserves F⁺ while guaranteeing uniqueness | Even two covers with the smallest length can tie (e.g., { A → B, B → C, C → A } and { A → C, C → B, B → A } both have length 6!).
explain: Minimal cover ≡ irreducible set of FDs (locally minimal under deletion).
- Because multiple minimal covers can exist with different cardinalities (e.g., 3 vs. 4 in Q11), Navathe states it is customary to impose additional criteria: (1) smallest number of dependencies, or (2) smallest total length (concatenated character string length).
- Notice that even under those extra criteria, ties can still happen (two symmetric 3-cycles both have 3 FDs and total length 6).
trap: Never equate "minimal" with "minimum" — minimal means nothing left can be deleted without changing F⁺.
```

### Q14 · Canonical Cover vs. Minimal Cover (Korth vs. Navathe)
```quiz
q: A student asks: "Is canonical cover different from minimal cover?" Which statement matches standard DBMS textbooks (Korth and Navathe)?
a | Yes — canonical cover allows redundant FDs, while minimal cover does not | Both strictly forbid redundant FDs and extraneous attributes.
b | Yes — Navathe forbids combining same-LHS FDs even in a nonstandard minimal cover | Navathe footnote 5 explicitly states that combining same-LHS FDs still yields a minimal cover (just in nonstandard form).
*c | No — canonical cover, minimal cover, and irreducible set of FDs refer to the same concept; Korth combines same-LHS FDs after minimizing, whereas Navathe keeps single-attribute RHS in standard canonical form | Correct! On Fm = { A → B, A → C }, both { A → B, A → C } and { A → BC } are valid minimal covers.
d | Yes — minimal cover uses single-attribute LHS only, while canonical cover allows composite LHS | Both allow composite LHS whenever no attribute on the LHS is extraneous.
explain: Both Korth and Navathe require full equivalence to F and complete irreducibility.
- Starting from { A → B, A → C }:
  - Navathe keeps { A → B, A → C } (one attribute per RHS, standard canonical form — footnote 4).
  - Korth applies the union rule to write { A → BC } (same LHS combined).
  - Navathe footnote 5 explicitly notes that combining FDs with the same LHS still produces a valid minimal cover.
- Core rule: Canonical Cover = Minimal Cover = Irreducible set of FDs.
trap: Do not waste time memorizing artificial differences — only remember to split RHS during checking, and recognize both combined and split forms as equivalent outputs.
```

### Q15 · Full Canonical Cover of R = { A, B, C, D, E, F, G, H }
```quiz
q: For R = { A, B, C, D, E, F, G, H } with F = { AC → G, D → EG, BC → D, CG → BD, ACD → B, CE → AG }, which of the following is NOT a valid canonical cover of F (combining D → E and D → G into D → EG)?
a | { AC → B, D → EG, BC → D, CG → B, CE → A } | Valid! Matches the first printed answer on the final slide (5 combined / 6 single-RHS FDs).
b | { AC → B, D → EG, BC → D, CG → D, CE → A } | Valid! Matches the second printed answer on the final slide (5 combined / 6 single-RHS FDs).
c | { AC → G, D → EG, BC → D, CD → B, CG → D, CE → A } | Valid! All 7 single-RHS FDs are essential and cover F (6 combined / 7 single-RHS FDs!).
*d | { AC → B, D → EG, BC → D, CE → A } | Invalid! Without CG → B or CG → D, (CG)⁺ = { C, G }, missing both B and D!
explain: First split F into 9 FDs: { AC → G, D → E, D → G, BC → D, CG → B, CG → D, ACD → B, CE → A, CE → G }. Notice F and H do not appear in any FD.
- Option a: (AC)⁺ = ACBGDE ⊇ G; (CE)⁺ = CEABDG ⊇ G; (CG)⁺ = CGBDEA ⊇ D. All 6 single-RHS FDs essential. Valid!
- Option b: (AC)⁺ = ACBGDE ⊇ G; (CE)⁺ = CEABDG ⊇ G; (CG)⁺ = CGDEAB ⊇ B. All 6 single-RHS FDs essential. Valid!
- Option c: (CG)⁺ = CGDEAB ⊇ B (via CG→D, CD→B); (CE)⁺ = CEAG ⊇ G; (ACD)⁺ ⊇ B (via CD→B). Test every FD for redundancy: removing CD → B leaves (CD)⁺ = { C, D, E, G, A } ∌ B; removing CG → D leaves (CG)⁺ = { C, G } ∌ D. Valid 7-FD (6 combined) minimal cover!
- Option d: (CG)⁺ = { C, G } cannot derive B or D, violating CG → BD. Invalid!
trap: Notice Option c proves even this textbook problem has minimal covers of DIFFERENT sizes (6 vs. 7 single-RHS FDs) — and notice the final slide also shows Option a and Option b differing by redundant-FD deletion order (CG → D vs. CG → B).
```

### Q16 · Example 2: Canonical Cover of R(A, B, C)
```quiz
q: Given R = (A, B, C) and F = { A → BC, B → C, A → B, AB → C }, what is the canonical cover of F?
a | { A → C, B → C } | A⁺ = { A, C } misses B, violating A → B.
*b | { A → B, B → C } | Correct! AB → C simplifies to a duplicate, and A → C follows transitively from A → B and B → C.
c | { A → B, A → C } | Without B → C, B⁺ = { B } misses C.
d | { A → B, A → C, B → C } | A → C is redundant because A → B and B → C imply A → C.
explain: Apply the 3-step minimal cover procedure:
1. Split RHS & deduplicate: { A → B, A → C, B → C, AB → C }.
2. Extraneous LHS in AB → C: test B using A⁺ = { A, B, C } ⊇ C → drop B to get A → C (already present, remove duplicate). (Or test A using B⁺ = { B, C } ⊇ C → drop A to get B → C, also already present!) Either way: { A → B, A → C, B → C }.
3. Redundant FDs:
   - A → B: A⁺ = { A, C } ∌ B → Keep.
   - A → C: A⁺ = { A, B, C } (via A → B, B → C) ∋ C → Remove.
   - B → C: B⁺ = { B } ∌ C → Keep.
- Unique canonical cover: { A → B, B → C }.
trap: Always remove duplicate FDs created after splitting RHS (A → BC produces A → B, duplicating the given A → B).
```

### Q17 · Example 3 (Part 1): Extraneous LHS in { A → C, AB → C }
```quiz
q: Given F = { A → C, AB → C }, which simplification correctly produces an equivalent FD set?
a | Drop A from AB → C because B is essential | B⁺ = { B } does NOT contain C, so A is NOT extraneous.
*b | Drop B from AB → C because { A → C, AB → C } ≡ { A → C, A → C } = { A → C } | Correct! A⁺ = { A, C } in F contains C, so B is extraneous.
c | Drop A → C because AB → C already determines C | Without A → C, A⁺ = { A } misses C.
d | Neither FD can be simplified | AB → C is strictly weaker than A → C and redundant.
explain: Compute A⁺ in F = { A → C, AB → C }: A → C gives { A, C }, which contains C.
- Therefore B is extraneous in AB → C.
- Replacing AB → C with A → C gives { A → C, A → C } = { A → C }.
- Check reverse: A → C implies AB → C by augmentation.
trap: This is the exact counterexample that disproves the flawed "check A ∈ (α - A)⁺" rule — here B ∉ A⁺, yet B is still extraneous!
```

### Q18 · Example 3 (Part 2): Extraneous RHS in { A → C, AB → CD }
```quiz
q: Given F = { A → C, AB → CD }, which simplification removes an extraneous attribute on the RHS?
a | Drop D from AB → CD to get { A → C, AB → C } | (AB)⁺ = { A, B, C } misses D, so D is essential.
*b | Drop C from AB → CD to get { A → C, AB → D } | Correct! Under { A → C, AB → D }, (AB)⁺ = { A, B, C, D } still contains C.
c | Drop A → C to get { AB → CD } | Without A → C, A⁺ = { A } misses C.
d | Drop B from AB → CD to get { A → C, A → CD } | A⁺ = { A, C } misses D, so B is NOT extraneous in AB → CD.
explain: To check if C is extraneous on the RHS of AB → CD, compute (AB)⁺ in F' = { A → C, AB → D }:
- Start with { A, B }.
- Apply A → C → { A, B, C }.
- Apply AB → D → { A, B, C, D }.
- Since C ∈ (AB)⁺ in F', C is extraneous on the RHS, leaving { A → C, AB → D }.
- Alternative via Step 1 decomposition: split to { A → C, AB → C, AB → D }, then drop redundant AB → C since A → C implies it.
trap: Splitting RHS into single attributes first turns RHS extraneity tests into simple redundant-FD tests, preventing mistakes.
```
