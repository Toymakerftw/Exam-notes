# CST301 Formal Languages and Automata Theory — 80/20 Exam Prep

**Target:** Pass `40/100` (Safe Zone: `55–65/100`) · **Scheme:** KTU 2019 (5 Modules, 3 Hours, 100 Marks)

**Source Material & PYQs Analyzed (6 Distinct PDFs):**
- Syllabus & Model QP: [FORMAL LANGUAGES-Ktunotes.in (1).pdf](FORMAL%20LANGUAGES-Ktunotes.in%20%281%29.pdf)
- PYQ 1 (Dec 2021, `1100CST301122101`): [CST301 FORMAL LANGUAGES AND AUTOMATA THEORY, DECEMBER 2021.pdf](PYQ/CST301%20FORMAL%20LANGUAGES%20AND%20AUTOMATA%20THEORY,%20DECEMBER%202021.pdf)
- PYQ 2 (Dec 2022, `1100CST301122202`): [CST301 FORMAL LANGUAGES AND AUTOMATA THEORY, DECEMBER 2022.pdf](PYQ/CST301%20FORMAL%20LANGUAGES%20AND%20AUTOMATA%20THEORY,%20DECEMBER%202022.pdf)
- PYQ 3 (Dec 2023, `1100CST301122204`): [CST301 FORMAL LANGUAGES AND AUTOMATA THEORY, DECEMBER 2023.pdf](PYQ/CST301%20FORMAL%20LANGUAGES%20AND%20AUTOMATA%20THEORY,%20DECEMBER%202023.pdf)
- PYQ 4 (Nov 2024, `1100CST301122203`): [CST301 FORMAL LANGUAGES AND AUTOMATA THEORY, NOVEMBER 2024 (1).pdf](PYQ/CST301%20FORMAL%20LANGUAGES%20AND%20AUTOMATA%20THEORY,%20NOVEMBER%202024%20%281%29.pdf)
- PYQ 5 (Nov 2025, `1100CST301112502`): [CST301 FORMAL LANGUAGES AND AUTOMATA THEORY, NOVEMBER 2025.pdf](PYQ/CST301%20FORMAL%20LANGUAGES%20AND%20AUTOMATA%20THEORY,%20NOVEMBER%202025.pdf)

---

## Step 1: Pass-Mark Strategy & Frequency Analysis

### Exam Blueprint (100 Marks Total)
| Section | Structure | Marks/Q | Total | Strategy |
| :--- | :--- | :---: | :---: | :--- |
| **Part A** | 10 compulsory Qs (2 per module: Q1–Q10) | 3 | **30** | Never leave blank; definitions, 4-line DFAs, MNT statement, Chomsky table = easy 20+ marks |
| **Part B** | 5 modules, 1 OR-choice per module (2 sub-parts each: 7+7 or 6+8) | 14 | **70** | Pick the algorithmic/template choice in Mod 1–3 + Halting/Chomsky in Mod 5 |

### 80/20 Topic Frequency Table (Top ~20% Topics = ~65% of Exam Marks)
| Rank | Topic | Module | Frequency | Typical Marks | Why High-ROI |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | **Halting Problem Undecidability Proof** | Mod 5 | **5/5** | 7 | Memorize 1 diagonalization proof = guaranteed 7 marks |
| 2 | **DFA State Minimization (Table-Filling)** | Mod 2 | **5/5** | 7–8 | Mechanical 3-step algorithm; zero creativity needed |
| 3 | **GNF & CNF Conversion** | Mod 3 | **5/5** | 7–9 | Exact grammar `S->XA\|BB, B->b\|SB, X->b, A->a` repeated **3/5** times! |
| 4 | **NFA -> DFA (Subset Construction)** | Mod 1 | **5/5** | 7–8 | `bab` substring appeared in **4/5** papers |
| 5 | **RE <-> ε-NFA / DFA (Thompson & Arden's)** | Mod 2 | **5/5** | 7–10 | Fixed template rules for union, concat, Kleene star |
| 6 | **Pumping Lemma for Regular Languages** | Mod 2 | **5/5** | 7 | `{0^n \| n is perfect square}` appeared in **3/5** papers |
| 7 | **Chomsky Hierarchy & CSG (`a^n b^n c^n`)** | Mod 5 | **5/5** | 3–7 | Single 4-row table + 6-rule CSG covers Part A & B |
| 8 | **Myhill-Nerode Theorem & Equivalence Classes** | Mod 3 | **5/5** | 3–7 | Statement in **4/5** papers; 4-class template |
| 9 | **PDA for Palindromes (`ww^R`) & `#a=#b`** | Mod 4 | **5/5** | 7–8 | `ww^R` appeared in **4/5** papers |
| 10 | **DFA Design (First≠Last, Mod-k, Mult of 5)** | Mod 1 | **5/5** | 3–7 | First≠Last in **3/5**; Mod/Divisible-by-5 in **4/5** |

### Module Priority Ranking (Easiest/Highest-ROI -> Hardest/Skip-First)
| Priority | Module | Difficulty | Guaranteed Yield | Core Attack Plan |
| :---: | :--- | :---: | :---: | :--- |
| **#1** | **Module 2** (More on Regular Languages) | Easy | **16–20 / 20** | Table-filling minimization + RE↔FA + Pumping Lemma (`0^(p^2)`) + 3 Closure Properties |
| **#2** | **Module 1** (Intro & Regular Languages) | Easy | **16–20 / 20** | `bab` NFA->DFA + First≠Last DFA + Divisible-by-5 / Mod-counting DFA + ε-NFA->NFA |
| **#3** | **Module 3** (Myhill-Nerode & CFGs) | Medium-Easy | **14–18 / 20** | MNT statement & classes + GNF/CNF recipes + LMD/RMD/Parse Tree & Ambiguity |
| **#4** | **Module 5** (CSL, TM & Decidability) | Medium (Theory=Free) | **11–16 / 20** | **Must-do:** Halting Proof (7m) + Chomsky Hierarchy (3–7m) + Recursive vs RE (3–6m) + CSG (3m) |
| **#5** | **Module 4** (PDA, CFL & Pumping Lemma) | Hardest | **6–12 / 20** | **Safe subset only:** `ww^R` PDA + 3 CFL Closures (Union/Concat/Star) + DPDA vs NPDA (Part A) |

### Minimum Mastery Plan (Guaranteed 55–65+ Marks)
1. **Day 1 (Mod 2 — 18 marks):** Master Table-Filling Minimization, Thompson's ε-NFA, Arden's Theorem, and the `p^2` Pumping Lemma proof.
2. **Day 2 (Mod 1 — 17 marks):** Master Subset Construction (`bab`), First≠Last DFA, Remainder/Mod DFAs, ε-closure, and RG↔DFA.
3. **Day 3 (Mod 3 — 15 marks):** Master MNT statement + 4-class `1...0` partition, CNF 4-step recipe, GNF `S->XA|BB...` recipe, and LMD/RMD/Parse tree.
4. **Day 4 (Mod 5 Theory + Mod 4 High-ROI — 15+ marks):** Memorize Halting Problem proof (7m), Chomsky table (7m), Recursive vs RE (3–6m), `ww^R` PDA (7m), and 3 CFL Closures (6–7m). Skip complex multi-case CFL Pumping Lemma & LBA tape tracing unless time permits.

---

## Step 2: Module 2 — High-Frequency PYQ Answer Bank (Priority #1)

### Q2.1: DFA State Minimization (Table-Filling / Myhill-Nerode Method)
**Frequency:** **5/5 papers** (Dec 2021 Q14b, Dec 2022 Q16a, Dec 2023 Q13b, Nov 2024 Q14b, Nov 2025 Q14b)

**Exam-Ready Answer (Algorithm + Worked Trace of Nov 2025 Q14b, 7 Marks):**
1. **Remove unreachable states** from the start state (here all `q0..q4` are reachable).
2. **Base Step:** Mark every pair `(p, q)` where one is Final (`F`) and one is Non-Final (`Q - F`).
3. **Inductive Step:** Repeat until no new pairs are marked: mark `(p, q)` if for any input `a ∈ Σ`, the pair `(δ(p, a), δ(q, a))` is already marked.
4. **Merge:** Any unmarked pairs `(p, q)` are **equivalent** (`p ~ q`); merge each equivalence class into a single state.

**Worked Example (Nov 2025 Q14b):** Input DFA: `F = {q4}`.
`q0: (0->q1, 1->q3)`, `q1: (0->q2, 1->q4)`, `q2: (0->q1, 1->q4)`, `q3: (0->q2, 1->q4)`, `*q4: (0->q4, 1->q4)`.

- **Base marks (0-distinguishable):** `(q0,q4), (q1,q4), (q2,q4), (q3,q4)`.
- **Pass 1 (1-distinguishable):**
  - `(q0, q1)`: on `1 -> (q3, q4)` [MARKED] ⇒ mark `(q0, q1)`
  - `(q0, q2)`: on `1 -> (q3, q4)` [MARKED] ⇒ mark `(q0, q2)`
  - `(q0, q3)`: on `1 -> (q3, q4)` [MARKED] ⇒ mark `(q0, q3)`
  - `(q1, q2)`: on `0 -> (q2, q1)`, `1 -> (q4, q4)` ⇒ unmarked
  - `(q1, q3)`: on `0 -> (q2, q2)`, `1 -> (q4, q4)` ⇒ unmarked
  - `(q2, q3)`: on `0 -> (q1, q2)`, `1 -> (q4, q4)` ⇒ unmarked
- **Pass 2:** No new pairs marked ⇒ STOP.

```
Triangular Table (X = distinguishable, O = equivalent):
q1 | X
q2 | X   O
q3 | X   O   O
q4 | X   X   X   X
   +---------------
     q0  q1  q2  q3
```
**Equivalence Classes:** `{q0}`, `{q1, q2, q3}`, `{q4}`.
**Minimized DFA (3 states):**
```
        0,1             0 (self-loop)
->[q0] ------> [q1,q2,q3] --------+
                |  ^              |
                |  +--------------+
                | 1
                v
             *[q4] (loops on 0,1)
```
- **Grader Keywords:** **Distinguishable pairs**, **Basis step (`F × (Q-F)`)**, **Inductive step (`δ(p,a), δ(q,a)`)**, **Equivalence classes**, **Quotient DFA**.
- **Memory Hook:** *Final vs Non-Final fights first; everyone else fights only if their next states already fought.*

---

### Q2.2: Regular Expression ↔ Finite Automata (Thompson's ε-NFA & Arden's Theorem)
**Frequency:** **5/5 papers** (RE->ε-NFA: Dec 2021 Q3, Dec 2022 Q13b/14a, Dec 2023 Q14a, Nov 2024 Q14a, Nov 2025 Q3/13a; DFA->RE: Dec 2021 Q13b, Dec 2022 Q14b, Dec 2023 Q13a, Nov 2025 Q13b)

**Exam-Ready Answer:**
1. **Thompson's Construction (RE → ε-NFA):**
```
Union (R1 + R2):           Concatenation (R1.R2):      Kleene Star (R*):
     ε -> [R1] -> ε                                          +--- ε ---+
->(s)             (f)      ->[R1]--ε-->[R2]->          ->(s)-+->[R1]-> +->(f)
     ε -> [R2] -> ε                                       |     <-ε-   |
                                                          +----- ε ----+
```
   - **Example (Nov 2025 Q13a): `(ab + b)* a* + ab`** — Build `[ab]` and `[b]` in parallel with `ε` splits/joins, wrap in Kleene star loop, `ε`-concatenate with `[a*]` loop, then parallel `ε`-branch with `[ab]`.

2. **DFA → RE via Arden's Theorem (Nov 2025 Q13b, 7 Marks):**
   - **Arden's Lemma:** If `P` does not contain `ε`, then `R = Q + RP` has the unique solution **`R = QP*`**.
   - **Example (Nov 2025 Q13b):** DFA has `->q0 --a--> q1 --b--> *q2`, `*q2 --b--> *q2`, `*q2 --a--> q0`:
     - Equations (incoming edges to each state; add `ε` to start state `q0`):
       - `q0 = ε + q2 a`
       - `q1 = q0 a`
       - `q2 = q1 b + q2 b = (q0 a) b + q2 b`
     - Apply Arden's to `q2` (`Q = q0 ab`, `P = b`): `q2 = q0 a b b*`.
     - Substitute into `q0`: `q0 = ε + q0 (a b b* a)`. Apply Arden's: `q0 = (a b b* a)*`.
     - Final RE (equation of final state `q2`): **`(a b b* a)* a b b*`**.
   - **Quick Check (Dec 2022 Q14b):** `->q0` (loop `b`, `a -> *q1`), `*q1` (loop `a,b`) ⇒ `q0 = b*`, `q1 = b* a (a+b)*`.

- **Grader Keywords:** **Thompson's construction**, **Arden's Theorem (`R = Q + RP ⇒ R = QP*`)**, **ε does not belong to P**, **State elimination**.
- **Memory Hook:** *Arden's Rule: `Q` starts, `P` loops ⇒ `Q P*`.*

---

### Q2.3: Pumping Lemma for Regular Languages & Non-Regularity Proofs
**Frequency:** **5/5 papers** (Dec 2021 Q4/14a, Dec 2022 Q13a, Dec 2023 Q14b, Nov 2024 Q4, Nov 2025 Q14a)

**Exam-Ready Answer:**
- **Statement (3 Marks — Nov 2024 Q4):** If `L` is regular, there exists a **pumping length `p ≥ 1`** such that every string `w ∈ L` with `|w| ≥ p` can be split as `w = xyz` satisfying:
  1. `|xy| ≤ p`
  2. `|y| ≥ 1` (i.e., `y ≠ ε`)
  3. `xy^i z ∈ L` for all `i ≥ 0`.

- **Template Proof 1: `L = {0^n | n is a perfect square}` (Dec 2021 Q14a, Dec 2023 Q14b, Nov 2025 Q14a — 7 Marks):**
  1. Assume `L` is regular with pumping length `p ≥ 1`.
  2. Pick `w = 0^(p^2)`. Clearly `w ∈ L` (`p^2` is a perfect square) and `|w| = p^2 ≥ p`.
  3. By Pumping Lemma, `w = xyz` with `|xy| ≤ p` and `|y| ≥ 1`. Let `|y| = k`, so `1 ≤ k ≤ p`.
  4. Pump with `i = 2`: `|xy^2 z| = |w| + |y| = p^2 + k`.
  5. Bound check: since `1 ≤ k ≤ p < 2p + 1`, we have:
     **`p^2 < p^2 + k < p^2 + 2p + 1 = (p + 1)^2`**.
  6. Since `p^2 + k` lies strictly between two consecutive perfect squares, `xy^2 z ∉ L`. Contradiction! Hence `L` is **not regular**.

- **Template Proof 2: `L = {a^n b^n | n > 0}` (Dec 2022 Q13a — 7 Marks):**
  - Pick `w = a^p b^p ∈ L`. Since `|xy| ≤ p`, `y` contains **only `a`'s** (`y = a^k`, `k ≥ 1`).
  - Pump `i = 2`: `xy^2 z = a^(p+k) b^p ∉ L` (`#a ≠ #b`). Contradiction!

- **Homomorphism Proof (Dec 2021 Q4 — 3 Marks):** Given `{a^n b^n}` is not regular, prove `L = {a^n b^n c^(2n) | n ≥ 0}` is not regular:
  - Define homomorphism `h(a)=a, h(b)=b, h(c)=ε`. Then `h(L) = {a^n b^n | n ≥ 0}`. Since regular languages are closed under homomorphism, if `L` were regular, `h(L)` would be regular (contradiction!).

- **Grader Keywords:** **Proof by contradiction**, **Pumping length `p`**, **`|xy| ≤ p`**, **`|y| ≥ 1`**, **`xy^i z ∈ L`**, **Consecutive squares `p^2 < p^2 + k < (p+1)^2`**.
- **Memory Hook:** *Pick `p^2`, pump once (`i=2`), trap it between `p^2` and `(p+1)^2`.*

---

### Q2.4: Closure Properties of Regular Languages
**Frequency:** **4/5 papers** (Dec 2021 Q13a, Dec 2022 Q4, Dec 2023 Q4, Nov 2024 Q13a)

**Exam-Ready Answer (3–6 Marks):**
Regular languages are closed under **all** standard operations:
1. **Union (`L1 ∪ L2`), Concatenation (`L1 · L2`), Kleene Star (`L1*`):** Proven directly via Regular Expressions (`R1 + R2`, `R1 R2`, `R1*`).
2. **Complementation (`L̄ = Σ* - L`):** Given DFA `M = (Q, Σ, δ, q0, F)`, swap accepting and non-accepting states: `M̄ = (Q, Σ, δ, q0, Q - F)`.
3. **Intersection (`L1 ∩ L2`):** By De Morgan's Law, `L1 ∩ L2 = (L1̄ ∪ L2̄)̄` (or via **Product DFA** `Q1 × Q2` with final states `F1 × F2`).
4. **Reversal (`L^R`) & Homomorphism (`h(L)`):** Reverse all DFA edges (swap start/final) for `L^R`; replace edge labels `a` with `h(a)` for `h(L)`.

- **Grader Keywords:** **De Morgan's Law**, **Product Automaton (`Q1 × Q2`)**, **Complement (`Q - F`)**, **Homomorphism**.
- **Memory Hook:** *Regulars are invincible — closed under Union, Concat, Star, Complement, Intersection, Reversal, Homomorphism.*

---

### Step 3: Rapid-Fire Check (Module 2)
1. Write a Regular Expression for all strings over `{0, 1}` not containing `101` as a substring. **(3 Marks)** *(Dec 2023 Q3)*
2. Using the Pumping Lemma, prove that `L = {0^n | n is a perfect square}` is not regular. **(7 Marks)** *(Dec 2021, Dec 2023, Nov 2025)*
3. State and explain any three closure properties of Regular Languages. **(6 Marks)** *(Dec 2021, Nov 2024)*

---

## Step 2: Module 1 — High-Frequency PYQ Answer Bank (Priority #2)

### Q1.1: NFA → DFA Conversion via Subset Construction
**Frequency:** **5/5 papers** (Dec 2021 Q11b, Dec 2022 Q11b/12b, Dec 2023 Q12a, Nov 2024 Q11b, Nov 2025 Q11b)

**Exam-Ready Answer (`L = {x ∈ {a,b}* | x contains 'bab' as a substring}` — 4/5 Papers, 7–8 Marks):**
1. **NFA `N`:**
```
   a,b                          a,b
   +--+                         +--+
   v  |    b        a        b  |  v
->(q0) -----> (q1) ---> (q2) ---> *((q3))
```
2. **Subset Construction (`δ'(S, x) = ⋃_{q ∈ S} δ(q, x)`):**

| DFA State (Subset) | Input `a` | Input `b` | Final? |
| :--- | :--- | :--- | :---: |
| `-> A = {q0}` | `{q0}` (`A`) | `{q0, q1}` (`B`) | No |
| `B = {q0, q1}` | `{q0, q2}` (`C`) | `{q0, q1}` (`B`) | No |
| `C = {q0, q2}` | `{q0}` (`A`) | `{q0, q1, q3}` (`D`) | No |
| `* D = {q0, q1, q3}` | `{q0, q2, q3}` (`E`) | `{q0, q1, q3}` (`D`) | **Yes** |
| `* E = {q0, q2, q3}` | `{q0, q3}` (`F`) | `{q0, q1, q3}` (`D`) | **Yes** |
| `* F = {q0, q3}` | `{q0, q3}` (`F`) | `{q0, q1, q3}` (`D`) | **Yes** |

*(Note: Once `q3` enters a subset, it stays forever, so `{D, E, F}` are all accepting!)*

- **Grader Keywords:** **Powerset / Subset construction (`2^Q`)**, **Transition table**, **Reachable subsets**, **Accepting subset (`S ∩ F ≠ ∅`)**.
- **Memory Hook:** *Start at `{q0}`, union the next states on `a` and `b`, keep adding new subsets until the table closes.*

---

### Q1.2: High-Frequency DFA Designs (First≠Last, Mod-Counting, Binary Divisible by 5)
**Frequency:** **5/5 papers** (First≠Last: **3/5**; Mod-Counting / Mult of 5: **4/5**)

**Exam-Ready Answer:**
1. **First and last letters do not match (`Σ = {a, b}`, 3 Marks — Dec 2022, Dec 2023, Nov 2024):**
   - Rejects `ε`, `a`, `b` (since first = last). Tracks `(first_char, last_char)`:
```
       a               b
   +-----> (q_aa) ---------> *((q_ab))
   |        |  ^               |  ^
->(q0)      +a-+               +b-+   (q_ab --a--> q_aa)
   |        b               a
   +-----> (q_bb) ---------> *((q_ba))
            |  ^               |  ^
            +b-+               +a-+   (q_ba --b--> q_bb)
```

2. **Binary representation divisible by 5 (6–7 Marks — Nov 2024 Q12b, Nov 2025 Q12a):**
   - States represent remainder `r ∈ {0, 1, 2, 3, 4}` mod 5.
   - Transition rule: reading bit `d ∈ {0, 1}` shifts binary number left: **`δ(r, d) = (2r + d) mod 5`**.

| State (rem) | `0` (`2r mod 5`) | `1` (`(2r+1) mod 5`) |
| :---: | :---: | :---: |
| `-> *q0` | `q0` | `q1` |
| `q1` | `q2` | `q3` |
| `q2` | `q4` | `q0` |
| `q3` | `q1` | `q2` |
| `q4` | `q3` | `q4` |

   *(Variant — Nov 2025 Q12a "starting with 1 and divisible by 5": add start state `qs` where `qs --1--> q1`, `qs --0--> q_dead`, and make `q0` final only.)*

3. **`#a` is multiple of 3 AND `#b` is multiple of 2 (6–7 Marks — Dec 2023 Q11b, Nov 2024 Q11a):**
   - **6 states** `(i, j)` where `i = #a mod 3 ∈ {0,1,2}` and `j = #b mod 2 ∈ {0,1}`.
   - Start & only Final state: **`(0, 0)`**.
   - Transitions: `δ((i, j), a) = ((i+1) mod 3, j)`, `δ((i, j), b) = (i, (j+1) mod 2)`.

- **Grader Keywords:** **5-tuple `M = (Q, Σ, δ, q0, F)`**, **Remainder states (`2r + d mod 5`)**, **Product state `(i mod 3, j mod 2)`**, **Dead/Trap state**.
- **Memory Hook:** *Binary mod `k`: new remainder = `(2 × old + bit) mod k`.*

---

### Q1.3: ε-Closure & ε-NFA → NFA Without ε-Transitions
**Frequency:** **4/5 papers** (Dec 2022 Q1/12a, Dec 2023 Q11a, Nov 2024 Q13b, Nov 2025 Q12b)

**Exam-Ready Answer (Algorithm + Worked Trace of Nov 2025 Q12b, 8 Marks):**
- **Definition (`ε-closure(q)`):** Set of all states reachable from `q` using **zero or more ε-transitions** (always includes `q` itself).
- **Conversion Formula:**
  - `δ'(q, a) = ε-closure( δ( ε-closure(q), a ) )`
  - New Final States `F' = { q ∈ Q | ε-closure(q) ∩ F ≠ ∅ }`.

**Worked Example (Nov 2025 Q12b):** `->q0, q1, *q2, q3` with `q0-ε->q2`, `q1-ε->q2`, `q2-ε->q0`:
- `ε-closure(q0) = {q0, q2}`, `ε-closure(q1) = {q0, q1, q2}`, `ε-closure(q2) = {q0, q2}`, `ε-closure(q3) = {q3}`.
- Compute `δ'`:
  - `q0`: on `a -> ε-cl(δ({q0,q2}, a)) = ε-cl({q1}) = {q0, q1, q2}`; on `b -> ε-cl(δ({q0,q2}, b)) = ε-cl({q0}) = {q0, q2}`.
  - `q1`: on `a -> ε-cl({q1, q2}) = {q0, q1, q2}`; on `b -> ε-cl({q0, q3}) = {q0, q2, q3}`.
  - `q2`: on `a -> ε-cl({q1}) = {q0, q1, q2}`; on `b -> ε-cl({q0}) = {q0, q2}`.
  - `q3`: on `a -> ∅`; on `b -> ε-cl({q2}) = {q0, q2}`.
- **Final states `F'`:** `{q0, q1, q2}` (all contain `*q2` in their `ε-closure`).

- **Grader Keywords:** **`ε-closure(q)`**, **`δ'(q, a) = ε-closure(δ(ε-closure(q), a))`**, **Final state update**.
- **Memory Hook:** *Three steps per transition: **ε-slide → read symbol → ε-slide**.*

---

### Q1.4: Regular Grammar (RG) ↔ DFA Conversion
**Frequency:** **3/5 papers** (Dec 2021 Q2/12a/12b, Dec 2023 Q12b, Nov 2025 Q2/11a)

**Exam-Ready Answer:**
- **Formal Definition of Right-Linear RG:** `G = (V, T, P, S)` where every production is of the form `A -> aB`, `A -> a`, or `S -> ε` (`a ∈ T`, `A, B ∈ V`).
- **RG → DFA (Dec 2021 Q12b):** Create state `q_A` for each variable `A` + one new final state `q_f`.
  - `A -> aB` becomes `δ(q_A, a) ∋ q_B`; `A -> a` becomes `δ(q_A, a) ∋ q_f`. (If nondeterministic, run subset construction!).
  - *Dec 2021 Q12b (`S -> aA|bS`, `A -> aB|bS|a`, `B -> aB|bS|a`):* NFA has `S-a->A`, `S-b->S`, `A-a->{B,qf}`, `A-b->S`, `B-a->{B,qf}`, `B-b->S`. Subset construction gives DFA states `{S}`, `{A}`, `{B, qf}` (final!).
- **DFA → RG (Nov 2025 Q11a):** For each state `qi` make non-terminal `Qi` (`Q0 = S`):
  - `δ(qi, a) = qj` ⇒ add `Qi -> a Qj`; if `qj ∈ F`, also add `Qi -> a`. (If `q0 ∈ F`, add `S -> ε`.)

- **Grader Keywords:** **Right-linear / Left-linear grammar**, **`A -> aB | a`**, **Accepting sink `q_f`**.
- **Memory Hook:** *Terminal + Variable (`aB`) = transition arrow; terminal alone (`a`) = arrow to Final!*

---

### Step 3: Rapid-Fire Check (Module 1)
1. Design a DFA for strings over `{a, b}` in which first and last letters do not match. **(3 Marks)** *(Dec 2022, Dec 2023, Nov 2024)*
2. Draw an NFA for `L = {x ∈ {a, b}* | x contains 'bab' as a substring}` and convert it to an equivalent DFA using subset construction. **(7 Marks)** *(Dec 2021, Dec 2022, Dec 2023, Nov 2024)*
3. Construct a Regular Grammar for `L = {0^n 1 | n ≥ 1}`. **(3 Marks)** *(Nov 2025 Q2)*

---

## Step 2: Module 3 — High-Frequency PYQ Answer Bank (Priority #3)

### Q3.1: Myhill-Nerode Theorem (MNT) & Canonical Equivalence Classes
**Frequency:** **5/5 papers** (Statement: **4/5**; Equivalence Classes/Proof: **4/5**)

**Exam-Ready Answer:**
- **Myhill-Nerode Relation (`≡_L`):** Two strings `x, y ∈ Σ*` are **indistinguishable** (`x ≡_L y`) iff for every suffix `z ∈ Σ*`:
  **`xz ∈ L ⟺ yz ∈ L`**.
- **Myhill-Nerode Theorem (3 Marks — Dec 2021, Dec 2022, Dec 2023, Nov 2024):**
  A language `L` is **regular if and only if** the equivalence relation `≡_L` has **finite index** (i.e., finitely many equivalence classes). Moreover, the number of equivalence classes equals the **minimum number of states** in any DFA recognizing `L`.
- **Canonical Equivalence Classes for "binary strings starting with 1 and ending with 0" (Dec 2021 Q15a, Nov 2024 Q16a — 7 Marks):**
  1. `C1 = [ε] = {ε}` (Initial class; hasn't read first bit yet)
  2. `C2 = [0] = {0(0+1)*}` (Dead class; starts with `0`, no suffix `z` can put it in `L`)
  3. `C3 = [1] = {1} ∪ {1(0+1)*1}` (Starts with `1`, ends with `1`; needs trailing `0` to enter `L`)
  4. `C4 = [10] = {1(0+1)*0}` (Starts with `1`, ends with `0`; currently in `L`)
  Index = `4` (finite) ⇒ `L` is regular and its minimal DFA has **4 states**.
- **Proving Non-Regularity via MNT (`L = {a^n b^n | n ≥ 1}`, Dec 2023 Q15a — 7 Marks):**
  - Consider the infinite set `S = {a^1, a^2, a^3, ...}`. For any `i ≠ j`, take suffix `z = b^i`: `a^i b^i ∈ L` but `a^j b^i ∉ L`, so `a^i ≢_L a^j`. Thus `≡_L` has **infinite index** ⇒ `L` is **not regular**.

- **Grader Keywords:** **Indistinguishability (`xz ∈ L ⇔ yz ∈ L`)**, **Finite index**, **Equivalence classes**, **Minimum-state DFA**.
- **Memory Hook:** *Same future suffixes = same equivalence class = same minimal DFA state.*

---

### Q3.2: Chomsky Normal Form (CNF) Conversion
**Frequency:** **5/5 papers** (Dec 2021 Q16a, Dec 2022 Q8/16b, Dec 2023 Q15b/16b, Nov 2024 Q6/16b, Nov 2025 Q16a)

**Exam-Ready Answer (4-Step Recipe + Worked Trace of `S -> aSa | bSb | SS | ε`, 7 Marks — Dec 2022 Q16b, Dec 2023 Q16b):**
- **CNF Form:** Every production is **`A -> BC`** or **`A -> a`** (plus `S0 -> ε` only if `ε ∈ L`).
- **4 Steps:**
  1. **Add new start symbol** `S0 -> S` (if `S` appears on any RHS).
  2. **Eliminate ε-productions** (`Nullable = {S, S0}`): remove nullable vars in all combinations:
     `S0 -> S | ε`, `S -> aSa | aa | bSb | bb | SS` *(drop `S -> S`, `S -> ε`)*.
  3. **Eliminate unit productions** (`A -> B`): replace `S0 -> S` with `S`'s RHS:
     `S0 -> aSa | aa | bSb | bb | SS | ε`, `S -> aSa | aa | bSb | bb | SS`.
  4. **Introduce terminal wrappers & binarize length > 2:** Let `A -> a`, `B -> b`:
     `aSa = ASA -> A C1` (`C1 -> SA`); `bSb = BSB -> B C2` (`C2 -> SB`).
- **Final CNF:**
  - `S0 -> A C1 | AA | B C2 | BB | SS | ε`
  - `S  -> A C1 | AA | B C2 | BB | SS`
  - `C1 -> SA`, `C2 -> SB`, `A -> a`, `B -> b`.

- **Grader Keywords:** **START (new `S0`)**, **NULL (ε-elimination)**, **UNIT (`A -> B` removal)**, **TERM & BIN (`A -> BC`, `A -> a`)**.
- **Memory Hook:** *Remember **SNUTB**: Start → Null → Unit → Terminals → Binarize.*

---

### Q3.3: Greibach Normal Form (GNF) Conversion
**Frequency:** **5/5 papers** (Dec 2021 Q16b, Dec 2022 Q15a, Dec 2023 Q16a, Nov 2024 Q15a, Nov 2025 Q15b)

**Exam-Ready Answer (`S -> XA | BB, B -> b | SB, X -> b, A -> a` — Exact question in 3/5 papers!, 7–9 Marks):**
- **GNF Form:** Every production has the form **`A -> a α`** (one single terminal followed by zero or more non-terminals).
- **Ordered-Substitution Trick** (Order variables as `A1=X, A2=A, A3=S, A4=B` so `X, A` are already GNF):
  1. `X -> b` *(GNF)*, `A -> a` *(GNF)*.
  2. Substitute `X -> b` into `S`: `S -> bA | BB`.
  3. Substitute `S -> bA | BB` into `B -> b | SB` (to force `Ai -> Aj α` with `j > i` and expose left recursion):
     `B -> b | bAB | BBB`.
  4. **Eliminate direct left recursion** on `B -> α | B β` (`α = b | bAB`, `β = BB`) using `B -> α | α Z`, `Z -> β | β Z`:
     - `B -> b | bAB | bZ | bABZ`
     - `Z -> BB | BBZ`
  5. **Back-substitute `B`** into the leading `B` of `S -> BB` and `Z -> BB | BBZ`:
     - **`S -> bA | bB | bABB | bZB | bABZB`**
     - **`B -> b | bAB | bZ | bABZ`**
     - **`Z -> bB | bABB | bZB | bABZB | bBZ | bABBZ | bZBZ | bABZBZ`**
     - **`A -> a`**, **`X -> b`**

- **Grader Keywords:** **Terminal-first (`A -> aα`)**, **Ordered substitution (`i < j`)**, **Left-recursion elimination (`Z` variable)**, **Back-substitution**.
- **Memory Hook:** *Put leaf-terminal rules (`X->b, A->a`) first, push everything up to eliminate left recursion with `Z`, then back-substitute.*

---

### Q3.4: Derivations (LMD, RMD, Parse Tree) & Ambiguity
**Frequency:** **5/5 papers** (LMD/RMD/Tree: Dec 2021 Q15b, Nov 2025 Q16b; Ambiguity: Dec 2022 Q5, Dec 2023 Q5, Nov 2024 Q15b, Nov 2025 Q6)

**Exam-Ready Answer:**
- **Ambiguous Grammar:** A CFG `G` is ambiguous if **some string `w ∈ L(G)` has two or more distinct Parse Trees** (equivalently, two distinct **Leftmost Derivations (LMD)** or two distinct **Rightmost Derivations (RMD)**).
- **Worked Proof (Nov 2025 Q6 — 3 Marks): `E -> E - E | a | b` for `w = a - a - a`:**
  - **LMD 1 (Left-grouped):** `E => E - E => E - E - E => a - E - E => a - a - E => a - a - a`
  - **LMD 2 (Right-grouped):** `E => E - E => a - E => a - E - E => a - a - E => a - a - a`
```
    Tree 1:      E                Tree 2:      E
               / | \                         / | \
              E  -  E                       E  -  E
            / | \   |                       |   / | \
           E  -  E  a                       a  E  -  E
           |     |                             |     |
           a     a                             a     a
```
  Two distinct parse trees ⇒ grammar is **ambiguous**.
- **LMD vs RMD Rule:** Always expand the **leftmost** non-terminal at every step for LMD, and the **rightmost** non-terminal at every step for RMD.

- **Grader Keywords:** **Leftmost Derivation (LMD)**, **Rightmost Derivation (RMD)**, **Parse / Derivation tree**, **Two distinct parse trees**.
- **Memory Hook:** *Ambiguity = 1 string, 2 trees (left-leaning vs right-leaning).*

---

### Step 3: Rapid-Fire Check (Module 3)
1. State the Myhill-Nerode Theorem. **(3 Marks)** *(Dec 2021, Dec 2022, Nov 2024)*
2. Convert `S -> 0S0 | 1S1 | ε` to Chomsky Normal Form (CNF). **(3 Marks)** *(Nov 2024 Q6)*
3. Show that `E -> E - E | a | b` is ambiguous. **(3 Marks)** *(Nov 2025 Q6)*

---

## Step 2: Module 5 — CSL, Turing Machines & Decidability (Priority #4)

### Q5.1: Halting Problem of Turing Machine is Undecidable
**Frequency:** **5/5 papers** (Dec 2021 Q20b, Dec 2022 Q20b, Dec 2023 Q20b, Nov 2024 Q20a, Nov 2025 Q20a) — **100% Guaranteed 7-Mark Question!**

**Exam-Ready Answer (7 Marks):**
- **Problem:** `HALT_TM = { <M, w> | M is a TM that halts on input w }`.
- **Proof by Contradiction (Diagonalization):**
  1. **Assume** `HALT_TM` is decidable. Then there exists a decider TM **`H`** such that for any `<M, w>`:
     - `H(<M, w>) = ACCEPT` if `M` halts on `w`
     - `H(<M, w>) = REJECT` if `M` loops forever on `w`.
  2. **Construct** a new TM **`D`** (Diagonalizer) taking `<M>` as input, which simulates `H` on `<M, <M>>` and does the **opposite**:
     - If `H(<M, <M>>)` outputs `ACCEPT`, **`D` enters an infinite loop**.
     - If `H(<M, <M>>)` outputs `REJECT`, **`D` halts and ACCEPTS**.
  3. **Self-Application:** Feed `D`'s own encoding `<D>` as input to `D` (`D(<D>)`):
     - **Case 1:** `D` halts on `<D>` ⇒ `H(<D, <D>>)` outputs `ACCEPT` ⇒ by definition, `D` **loops forever** on `<D>`. *(Contradiction!)*
     - **Case 2:** `D` loops on `<D>` ⇒ `H(<D, <D>>)` outputs `REJECT` ⇒ by definition, `D` **halts** on `<D>`. *(Contradiction!)*
  4. **Conclusion:** Both cases lead to a contradiction, so decider `H` cannot exist. Therefore **`HALT_TM` is undecidable**.

```
<M> ---> [ D ] ---> runs H(<M, <M>>) ---> ACCEPT? ---> LOOP FOREVER
                                     ---> REJECT? ---> HALT & ACCEPT
Feed <D> into D => Paradox!
```

- **Grader Keywords:** **Decider `H(<M, w>)`**, **Diagonalization TM `D(<M>)`**, **Self-application `D(<D>)`**, **Contradiction**, **Undecidable**.
- **Memory Hook:** *`D` asks `H` what `M` does on itself, then does the exact opposite; ask `D` about `D` → paradox!*

---

### Q5.2: Chomsky Hierarchy & Context-Sensitive Grammar (`a^n b^n c^n`)
**Frequency:** **5/5 papers** (Chomsky Hierarchy: **5/5**; CSG for `a^n b^n c^n`: **4/5**)

**Exam-Ready Answer (3–7 Marks):**

| Type | Grammar | Production Rule (`α -> β`) | Language Class | Automaton | Example |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **Type 0** | Unrestricted | `α -> β`, `α ∈ (V∪T)^+` (no length limit) | Recursively Enumerable (RE) | **Turing Machine (TM)** | `HALT_TM` |
| **Type 1** | Context-Sensitive (CSG) | `α -> β`, **`\|α\| ≤ \|β\|`** (`S->ε` only if `S` not on RHS) | Context-Sensitive (CSL) | **Linear Bounded Automaton (LBA)** | `{a^n b^n c^n}` |
| **Type 2** | Context-Free (CFG) | **`A -> β`**, `A ∈ V`, `β ∈ (V∪T)*` | Context-Free (CFL) | **Pushdown Automaton (PDA)** | `{a^n b^n}`, `{ww^R}` |
| **Type 3** | Regular (RG) | **`A -> aB \| a`** (right-linear) or `A -> Ba \| a` | Regular (RL) | **Finite Automaton (DFA/NFA)** | `(a+b)*ab` |

- **Inclusion Hierarchy:** `Type 3 ⊂ Type 2 ⊂ Type 1 ⊂ Type 0`.
- **CSG for `L = {a^n b^n c^n | n ≥ 1}` (Dec 2021 Q9, Nov 2025 Q10 — 3 Marks):**
  - `S -> aSBC | aBC`
  - `CB -> BC` *(non-contracting: `|CB|=2 ≤ |BC|=2`)*
  - `aB -> ab`, `bB -> bb`, `bC -> bc`, `cC -> cc`
  *(For `n ≥ 0` in Nov 2025 Q10: add `S0 -> S | ε`.)*
  - **Derivation of `a^2 b^2 c^2`:** `S => aSBC => aaBCBC => aaBBCC => aabBCC => aabbCC => aabbcC => aabbcc`.

- **Grader Keywords:** **Non-contracting (`|α| ≤ |β|`)**, **Linear Bounded Automaton (LBA)**, **Strict hierarchy `Type 3 ⊂ Type 2 ⊂ Type 1 ⊂ Type 0`**.
- **Memory Hook:** *`0-TM-RE`, `1-LBA-CSL` (`|α| ≤ |β|`), `2-PDA-CFL`, `3-FA-RL` — numbers shrink as rules get stricter!*

---

### Q5.3: Recursive vs Recursively Enumerable (RE) Languages & Universal TM
**Frequency:** **3/5 papers** (Dec 2022 Q10, Dec 2023 Q9, Nov 2025 Q19a; UTM: Nov 2024 Q19a)

**Exam-Ready Answer:**

| Feature | Recursive Language (Decidable) | Recursively Enumerable (RE / Turing-Recognizable) |
| :--- | :--- | :--- |
| **TM Behavior** | **Halts on ALL inputs** (Accepts if `w ∈ L`, Rejects if `w ∉ L`) | Halts & Accepts if `w ∈ L`; **may Reject OR loop forever** if `w ∉ L` |
| **TM Type** | **Decider** (Total TM) | **Recognizer** (Standard TM) |
| **Closure** | Closed under **Complement**, Union, Intersection | Closed under Union, Intersection, Concat, Star — **NOT Complement** |
| **Theorem** | `L` is Recursive ⟺ **both `L` and `L̄` are RE** | Every Recursive language is RE, but not vice versa (e.g., `HALT_TM` is RE, not Recursive) |

- **Universal Turing Machine (UTM — Nov 2024 Q19a, 7 Marks):** A single TM `U` taking `<M, w>` on its tape (using 3 conceptual tracks/tapes: Tape 1 = `M`'s transition table, Tape 2 = `M`'s simulated tape, Tape 3 = `M`'s current state) that simulates `M` step-by-step on `w`. Foundation of stored-program computers.

- **Grader Keywords:** **Halts on all inputs (Decider)**, **May loop forever**, **`L` and `L̄` both RE ⇔ Recursive**, **Universal TM `<M, w>`**.
- **Memory Hook:** *Recursive = always picks up the phone (Accept/Reject); RE = picks up only if you're on the VIP list, otherwise rings forever.*

---

### Q5.4: Standard Turing Machine Designs (Acceptors & Transducers)
**Frequency:** **5/5 papers** (Acceptor `a^n b^2n`: Dec 2021 Q19b, Nov 2024 Q19b; Transducers: Dec 2021 Q20a, Dec 2022 Q20a, Dec 2023 Q10/19b, Nov 2024 Q20b, Nov 2025 Q9/19b)

**Exam-Ready Answer:**
1. **TM Formal Definition (Dec 2022 Q9 — 3 Marks):** `M = (Q, Σ, Γ, δ, q0, B, F)` where `Γ` is tape alphabet (`Σ ⊂ Γ`), `B ∈ Γ - Σ` is blank, and `δ: Q × Γ → Q × Γ × {L, R}`.
2. **Acceptor for `L = {a^n b^(2n) | n ≥ 1}` (Dec 2021 Q19b, Nov 2024 Q19b — 7 Marks):**
   - **Idea:** Mark one `a` as `X`, scan right and mark **two** `b`'s as `Y`, return left to `X`, repeat. When all `a`'s are `X`, verify no unmarked `b`'s remain.
   - **Transitions:**
     - `δ(q0, a) = (q1, X, R)` ; `δ(q0, Y) = (q4, Y, R)` *(all `a`'s matched)*
     - `δ(q1, a) = (q1, a, R)` ; `δ(q1, Y) = (q1, Y, R)` ; `δ(q1, b) = (q2, Y, R)` *(1st `b`)*
     - `δ(q2, b) = (q3, Y, L)` *(2nd `b`)*
     - `δ(q3, Y) = (q3, Y, L)` ; `δ(q3, b) = (q3, b, L)` ; `δ(q3, a) = (q3, a, L)` ; `δ(q3, X) = (q0, X, R)`
     - `δ(q4, Y) = (q4, Y, R)` ; `δ(q4, B) = (q_acc, B, R)` *(Accept!)*
   - **Trace (`aaabbbbbb`):** `q0 aaabbbbbb ⊢ X q1 aabbbbbb ⊢ ... ⊢ Xaa q2 b bbbbb ⊢ XaaY q3 Ybbbbb ⊢ ... ⊢ XXXYYYYYY q4 B ⊢ q_acc`.
3. **Quick Transducer Recipes (3–7 Marks):**
   - **1's Complement (Dec 2023 Q10):** Single loop state `q0`: `(0->1, R)`, `(1->0, R)`, `(B->B, R, q_halt)`.
   - **2's Complement (Nov 2024 Q20b):** `q0`: scan right to `B`, step `L` to `q1`; `q1`: copy `0->0 (L)` until first `1`, keep `1->1 (L)` and move to `q2`; `q2`: flip `0<->1 (L)` until `B`, halt!
   - **Unary Sum `0^m # 0^n -> 0^(m+n)` (Dec 2023 Q19b):** Scan right, replace `#` with `0`, go to rightmost `0` before `B`, erase it (`0 -> B`), halt!

- **Grader Keywords:** **7-tuple `(Q, Σ, Γ, δ, q0, B, F)`**, **Instantaneous Description (ID)**, **Tape marker (`X, Y`)**, **Blank symbol `B`**.
- **Memory Hook:** *Mark `a` as `X`, hunt two `b`'s as `Y`, bounce back to `X`!*

---

### Step 3: Rapid-Fire Check (Module 5)
1. Prove that the Turing Machine Halting Problem is undecidable. **(7 Marks)** *(5/5 papers)*
2. Differentiate between Recursive and Recursively Enumerable languages. **(3 Marks)** *(Dec 2022, Dec 2023)*
3. Write the Context-Sensitive Grammar for `L = {a^n b^n c^n | n ≥ 1}` and derive `aabbcc`. **(3 Marks)** *(Dec 2021, Nov 2025)*

---

## Step 2: Module 4 — PDA, CFLs & Pumping Lemma (Priority #5 — Target High-ROI Subset)

### Q4.1: PDA for Palindromes (`ww^R`) & Equal Counts (`#a = #b`)
**Frequency:** **5/5 papers** (`ww^R` / palindromes: **4/5**; `#a = #b` / `a^n b^n`: **3/5**)

**Exam-Ready Answer (`L = {ww^R | w ∈ {a,b}*}` — Dec 2021 Q17a, Dec 2023 Q17a, Nov 2024 Q17a, 7 Marks):**
- **7-Tuple:** `M = ({q0, q1, qf}, {a, b}, {a, b, Z0}, δ, q0, Z0, {qf})`.
- **Idea:** Push symbols of `w` in `q0`, non-deterministically `ε`-jump to `q1` at the midpoint, then pop and match `w^R` in `q1`.
- **Transitions (`X ∈ {a, b, Z0}`):**
  1. **Push (`q0`):** `δ(q0, a, X) = {(q0, aX)}`, `δ(q0, b, X) = {(q0, bX)}`
  2. **Guess Midpoint:** `δ(q0, ε, X) = {(q1, X)}`
  3. **Pop & Match (`q1`):** `δ(q1, a, a) = {(q1, ε)}`, `δ(q1, b, b) = {(q1, ε)}`
  4. **Accept:** `δ(q1, ε, Z0) = {(qf, Z0)}`
- **Trace on `aabbaa`:**
  `(q0, aabbaa, Z0) ⊢ (q0, abbaa, aZ0) ⊢ (q0, bbaa, aaZ0) ⊢ (q0, baa, baaZ0)`
  `⊢ (q1, baa, baaZ0) ⊢ (q1, aa, aaZ0) ⊢ (q1, a, aZ0) ⊢ (q1, ε, Z0) ⊢ (qf, ε, Z0)` → **ACCEPT**.

*(Note for **odd-length palindromes `wcw^R`**: replace `ε`-jump with `δ(q0, c, X) = {(q1, X)}` — making it deterministic!)*

- **Grader Keywords:** **7-tuple `(Q, Σ, Γ, δ, q0, Z0, F)`**, **Stack bottom `Z0`**, **Nondeterministic midpoint `ε`-move**, **Instantaneous Description `(q, w, γ)`**.
- **Memory Hook:** *Push first half, `ε`-guess the mirror, pop second half!*

---

### Q4.2: Closure Properties of CFLs & DPDA vs NPDA
**Frequency:** **3/5 papers** (3 Closures: Dec 2021 Q18b, Nov 2024 Q17b, Nov 2025 Q17b; DPDA vs NPDA: Dec 2022 Q7, Dec 2023 Q7/8, Nov 2024 Q7)

**Exam-Ready Answer:**
1. **Closure Proof for Union, Concatenation, Kleene Closure (6–7 Marks):**
   Let `L1 = L(G1)` with start `S1` and `L2 = L(G2)` with start `S2` (renaming variables so `V1 ∩ V2 = ∅`):
   - **Union (`L1 ∪ L2`):** Add new start symbol `S` with **`S -> S1 | S2`**.
   - **Concatenation (`L1 · L2`):** Add new start symbol `S` with **`S -> S1 S2`**.
   - **Kleene Closure (`L1*`):** Add new start symbol `S` with **`S -> S1 S | ε`**.
   Since each produces a valid CFG, CFLs are closed under Union, Concatenation, and Kleene Closure. *(Warning: CFLs are **NOT** closed under Intersection or Complementation!)*

2. **DPDA vs NPDA (3 Marks — Dec 2022 Q7, Dec 2023 Q7/8, Nov 2024 Q7):**
   - **Conditions for DPDA:** (1) `|δ(q, a, X)| ≤ 1` for all `a ∈ Σ ∪ {ε}`, and (2) if `δ(q, ε, X) ≠ ∅`, then `δ(q, a, X) = ∅` for all `a ∈ Σ`.
   - **Are DPDA and NPDA equivalent?** **NO!** `DCFL ⊂ CFL` strictly. Example: `L = {ww^R | w ∈ {a,b}*}` can be accepted by an NPDA (must guess midpoint) but **cannot** be accepted by any DPDA (Dec 2023 Q8).

3. **CFG → Empty-Stack PDA (1-Minute Recipe — Nov 2025 Q18b, 6 Marks):**
   Single-state PDA `M = ({q}, Σ, V∪Σ, δ, q, S)`:
   - For each production `A -> α`, add `δ(q, ε, A) ∋ (q, α)`.
   - For each terminal `a ∈ Σ`, add `δ(q, a, a) = {(q, ε)}`.

- **Grader Keywords:** **Disjoint non-terminals**, **`S -> S1 | S2`**, **`S -> S1 S2`**, **`S -> S1 S | ε`**, **`DCFL ⊂ CFL`**.
- **Memory Hook:** *CFLs close on UCS (Union, Concat, Star), fail on IC (Intersection, Complement); NPDA > DPDA because `ww^R` needs guessing.*

---

### Q4.3: Pumping Lemma for CFLs (Reference Template)
**Frequency:** **4/5 papers** (Dec 2021 Q8/18a, Dec 2022 Q18b, Dec 2023 Q18b, Nov 2025 Q7)

**Exam-Ready Answer:**
- **Statement (3 Marks — Dec 2021 Q8):** If `L` is a CFL, there exists `p ≥ 1` such that any `z ∈ L` with `|z| ≥ p` can be written as `z = uvwxy` with:
  1. `|vwx| ≤ p`
  2. `|vx| ≥ 1` (`vx ≠ ε`)
  3. `u v^i w x^i y ∈ L` for all `i ≥ 0`.
- **Proof Skeleton for `L = {a^n b^n c^n | n ≥ 1}` (Dec 2021 Q18a):**
  Pick `z = a^p b^p c^p ∈ L`. Because `|vwx| ≤ p`, `vwx` can span **at most 2** adjacent symbol types (cannot contain both `a` and `c`). Pumping `i = 2` (`u v^2 w x^2 y`) increases at most two of `{#a, #b, #c}` while leaving the third at `p` ⇒ unequal counts ⇒ `∉ L`. Contradiction!

- **Grader Keywords:** **`z = uvwxy`**, **`|vwx| ≤ p`**, **`|vx| ≥ 1`**, **`u v^i w x^i y ∈ L`**.
- **Memory Hook:** *Window `vwx` has width `≤ p`, so it can't touch both `a` and `c` in `a^p b^p c^p`!*

---

### Step 3: Rapid-Fire Check (Module 4)
1. Whether DPDA and NPDA are equivalent? Justify with an example. **(3 Marks)** *(Dec 2022 Q7, Dec 2023 Q8)*
2. Prove that CFLs are closed under Union, Concatenation, and Kleene Closure. **(6 Marks)** *(Nov 2024 Q17b, Nov 2025 Q17b)*
3. Write the PDA transitions for `L = {ww^R | w ∈ {a, b}*}` and trace `aabbaa`. **(7 Marks)** *(Dec 2021, Dec 2023)*
