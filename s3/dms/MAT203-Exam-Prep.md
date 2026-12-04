# MAT203: Discrete Mathematical Structures — KTU 80/20 Exam Prep Guide

> **Target:** **40/100** (ESE Pass Mark) + **15–25 Safety Buffer → 55–65/100**  
> **Scheme:** KTU 2019 Scheme (S3 CSE) | **Duration:** 3 Hours | **Max Marks:** 100  

## Source PDFs Analyzed
- **Syllabus & Model QP:** [MAT203 - KQB KtuQbank.pdf](./MAT203%20-%20KQB%20KtuQbank.pdf) *(Contains the official KTU 2019 Scheme Syllabus, Course Outcomes CO1–CO6, Course-Level Assessment Questions, **Model Question Paper**, and Teaching Plan — not a standalone question bank.)*
- **PYQ Papers (4 Distinct University Exams — Zero Duplicates):**
  - [DMS Dec 2020.pdf](./PYQ/DMS%20Dec%202020.pdf) *(QP Code `0800MAT203122001`, Dec 2020)*
  - [DMS Dec 2021.pdf](./PYQ/DMS%20Dec%202021.pdf) *(QP Code `0800MAT203122005`, Dec 2021)*
  - [DMS Dec 2022.pdf](./PYQ/DMS%20Dec%202022.pdf) *(QP Code `0800MAT203122101`, Dec 2022)*
  - [DMS Dec 2023.pdf](./PYQ/DMS%20Dec%202023.pdf) *(QP Code `0800MAT203122102`, Dec 2023)*
- **Compiled Reference Sheet:** [Important Qs.pdf](./PYQ/Important%20Qs.pdf) *(A **Ktunotes.in PYQ + Model QP compilation** mostly extracted from Model QP, Dec 2020, and Dec 2021, with a few classic bonus questions — not an independent university paper. All frequency counts below use the **5 distinct official papers**: Model QP + Dec 2020 + Dec 2021 + Dec 2022 + Dec 2023.)*

---

## Step 1: Pass-Mark Strategy & Frequency Analysis

### Exam Blueprint (100 Marks Total)
| Part | Structure | Marks/Question | Total | Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **Part A** | 10 compulsory questions (2 per module) | 3 Marks | **30** | Lock in 21–24/30 via definitions, truth tables, PHP, Hasse/poset basics, GF coefficients, and group basics. |
| **Part B** | 5 modules × (Choose 1 of 2 full questions, max 2 sub-parts each) | 14 Marks | **70** | Pick the **mechanical/computational OR branch** in Modules 4, 3, 1, and 2; avoid heavy abstract proofs in Module 5 unless needed. |

### 80/20 High-ROI Topic Matrix (~20% Effort → ~65–70% Marks)
| Rank | Module | High-Frequency Topic Cluster | Paper Frequency | Typical Marks/Paper |
| :---: | :---: | :--- | :---: | :---: |
| **1** | **Mod 4** | Linear Recurrence Relations (Homogeneous & Non-Homogeneous, 1st/2nd Order) | **5/5** | 14–17 |
| **2** | **Mod 4** | Ordinary & Exponential Generating Functions + Coefficient Extraction $\binom{n+r-1}{r}$ | **5/5** | 3–14 |
| **3** | **Mod 3** | Hasse Diagrams ($D_{42}$, $P(A)$, Divisibility Posets) & Lattice Complements | **5/5** | 6–14 |
| **4** | **Mod 3** | Relation Properties (Reflexive/Symmetric/Antisymmetric/Transitive) & Equivalence Classes ($\bmod k$) | **5/5** | 3–14 |
| **5** | **Mod 1** | Argument Validity (Rules of Inference & Proof by Contradiction) | **5/5** | 7–14 |
| **6** | **Mod 1** | Truth Tables, Logical Equivalences (Laws of Logic), Duality & Converse/Inverse/Contrapositive | **5/5** | 6–13 |
| **7** | **Mod 2** | Pigeonhole Principle (PHP) & Principle of Inclusion–Exclusion (PIE) | **5/5** | 9–14 |
| **8** | **Mod 2** | Word/Digit Permutations, Combinations, Binomial/Multinomial & Stars-and-Bars | **5/5** | 6–14 |
| **9** | **Mod 5** | Abelian Criterion $(ab)^2=a^2b^2$, Idempotent Submonoid, Group Definitions, Cyclic Generators ($Z_n, \{1,-1,i,-i\}$) | **5/5** | 6–14 |

### Module Ranking (Easiest / Highest-ROI #1 → Hardest / Skip Heavy Proofs #5)
| Priority | Module | Verdict | Why This Rank? |
| :---: | :--- | :--- | :--- |
| **#1** | **Module 4: Generating Functions & Recurrence Relations** | **MUST MASTER (17–20/20)** | Purely algebraic templates (characteristic equation + undetermined coefficients + $\binom{n+r-1}{r}$). Zero abstract proofs. |
| **#2** | **Module 3: Relations and Functions** | **HIGH ROI (14–17/20)** | Visual & concrete: Hasse diagrams, $D_{42}$ complements ($42/x$), modular equivalence classes, and function compositions. |
| **#3** | **Module 1: Fundamentals of Logic** | **MECHANICAL SCORER (14–17/20)** | Truth tables = free 3m; Modus Tollens/Contradiction solves every 7–8m validity question. Skip tricky nested-quantifier traps via OR choice. |
| **#4** | **Module 2: Fundamentals of Counting Theory** | **SELECTIVE LOCK (11–14/20)** | PHP + PIE (`not div by 2,3,5`) + Binomial/Multinomial are guaranteed points. Watch out for overcounting in complex word/digit constraints. |
| **#5** | **Module 5: Algebraic Structures** | **TARGET SHORT PROOFS ONLY (9–14/20)** | Heavy theorems (Lagrange, Subgroup of Cyclic Group, Homomorphism proofs) are proof-dense. Nail the 4 short 4-line proofs + group examples instead. |

### Minimum Mastery Plan (Guaranteed 60+/100 Safety Margin)
1. **Lock Module 4 completely** (Recurrence solver + GF/EGF coefficients) → **16–17 marks**.
2. **Lock Module 3 completely** (Hasse diagrams, $D_{42}$ complements, Equivalence classes, Functions) → **14–16 marks**.
3. **Lock Module 1 core** (Truth tables, Laws of Logic, Inference/Contradiction, Contrapositive/Negation) → **14–16 marks**.
4. **Lock Module 2 high-yield formulas** (PHP, PIE, Binomial/Multinomial, Stars & Bars) → **10–12 marks**.
5. **Cherry-pick Module 5 Part A + short Part B proofs** (`(ab)^2 = a^2b^2`, Idempotent submonoid, Group definitions, $Z_n$ generators) → **6–9 marks**.  
**Projected Total:** **60–70 / 100** (clears 40/100 with a 20+ mark cushion).

---

## Step 2: Module 4 — High-Frequency PYQ Answer Bank (Priority #1)

### Q4.1: Solving 1st & 2nd Order Linear Recurrence Relations (Homogeneous & Non-Homogeneous)
**Frequency:** **5/5 papers** *(Model QP Q8, Q17a, Q17b, Q18a, Q18b; Dec 2020 Q7, Q17a, Q17b, Q18a, Q18b; Dec 2021 Q17a, Q18a, Q18b; Dec 2022 Q17a, Q17b, Q18b; Dec 2023 Q8, Q17a, Q18a)*

**Exam-Ready Answer (Universal 4-Step Template):**
Given $c_2 a_{n+2} + c_1 a_{n+1} + c_0 a_n = f(n)$:
1. **Characteristic Equation:** Solve $c_2 r^2 + c_1 r + c_0 = 0$ for roots $r_1, r_2$ to get **homogeneous solution $a_n^{(h)}$**:
   - **Distinct real roots ($r_1 \neq r_2$):** $a_n^{(h)} = A r_1^n + B r_2^n$
   - **Repeated real root ($r_1 = r_2 = r$):** $a_n^{(h)} = (A + B n) r^n$
   - **Complex roots ($r = \rho e^{\pm i\theta} = \rho(\cos\theta \pm i\sin\theta)$):** $a_n^{(h)} = \rho^n (A\cos n\theta + B\sin n\theta)$
2. **Particular Solution $a_n^{(p)}$ (if $f(n) \neq 0$):** Try $a_n^{(p)}$ matching $f(n)$. **Resonance Rule:** If the base $b$ in $k\cdot b^n$ is already a root of multiplicity $s$ ($s=0,1,2$), multiply the trial by $n^s$:
   - $f(n) = C$ (constant $= C\cdot 1^n$) $\to d$ (or $dn$ if $r=1$ is a single root; $dn^2$ if double root).
   - $f(n) = k\cdot b^n \to d\cdot b^n$ (or $dn\cdot b^n$ if $r=b$ is a single root; $dn^2 b^n$ if double root).
   - $f(n) = \text{linear } (cn+d) \to d_1 n + d_0$ (multiply by $n^s$ if $r=1$ has multiplicity $s$).
3. **Total Solution:** $a_n = a_n^{(h)} + a_n^{(p)}$.
4. **Apply Initial Conditions** ($a_0, a_1$) **LAST** (on $a_n$, never on $a_n^{(h)}$ alone!) to find $A, B$.

**Worked PYQ Examples:**
- **Example A — Repeated Root + Non-Homogeneous (Dec 2023 Q18a, 7m):** Solve $a_{n+2} + 4a_{n+1} + 4a_n = 3^n$, $a_0 = 1, a_1 = 2$.
  1. Char. eq.: $r^2 + 4r + 4 = (r+2)^2 = 0 \implies r = -2$ (repeated). Thus $a_n^{(h)} = (A + Bn)(-2)^n$.
  2. RHS $3^n$ ($3 \neq -2$, no resonance): Try $a_n^{(p)} = d\cdot 3^n$. Substitute: $d(3^{n+2} + 4\cdot 3^{n+1} + 4\cdot 3^n) = 3^n \implies d(9 + 12 + 4) = 1 \implies 25d = 1 \implies d = \frac{1}{25}$.
  3. $a_n = (A + Bn)(-2)^n + \frac{1}{25}3^n$.
  4. $n=0$: $A + \frac{1}{25} = 1 \implies A = \frac{24}{25}$. $n=1$: $(A+B)(-2) + \frac{3}{25} = 2 \implies -2(\frac{24}{25}+B) = \frac{47}{25} \implies B = -\frac{19}{10}$.  
     **Answer:** $a_n = \left(\frac{24}{25} - \frac{19}{10}n\right)(-2)^n + \frac{1}{25}3^n$.
- **Example B — Resonant Root (Dec 2022 Q17b, 8m):** Solve $a_{n+2} - 3a_{n+1} + 2a_n = 2^n$, $a_0 = 3, a_1 = 6$.
  1. Char. eq.: $r^2 - 3r + 2 = 0 \implies r = 1, 2 \implies a_n^{(h)} = A(1)^n + B(2)^n = A + B\cdot 2^n$.
  2. RHS $2^n$ **matches root $r=2$ (multiplicity 1)** $\implies$ try $a_n^{(p)} = d\cdot n\cdot 2^n$.
     Substitute: $d[(n+2)2^{n+2} - 3(n+1)2^{n+1} + 2n\cdot 2^n] = 2^n \implies d[4n+8 - 6n-6 + 2n] = 1 \implies 2d = 1 \implies d = \frac{1}{2}$.
  3. $a_n = A + B\cdot 2^n + \frac{1}{2}n\cdot 2^n$.
  4. $a_0 = A+B = 3$; $a_1 = A+2B+1 = 6 \implies B=2, A=1$.  
     **Answer:** $a_n = 1 + 2\cdot 2^n + \frac{n}{2}2^n = 1 + (2 + \frac{n}{2})2^n$.
- **Example C — Complex Roots (Dec 2020 Q18b, 8m):** Solve $a_n = 2a_{n-1} - 4a_{n-2}, n \ge 3, a_1 = 2, a_2 = 0$.
  - Char. eq.: $r^2 - 2r + 4 = 0 \implies r = 1 \pm i\sqrt{3} = 2(\cos\frac{\pi}{3} \pm i\sin\frac{\pi}{3})$.
  - $a_n = 2^n(A\cos\frac{n\pi}{3} + B\sin\frac{n\pi}{3})$. Plug $n=1,2$: $A+\sqrt{3}B=2$, $-A+\sqrt{3}B=0 \implies A=1, B=\frac{1}{\sqrt{3}}$.
- **Example D — First-Order Compound Interest (Dec 2023 Q8, 3m):** 6% yearly interest on Rs 1000:
  - $a_n = 1.06\, a_{n-1}$, $a_0 = 1000 \implies a_n = 1000(1.06)^n$. After 12 years: $a_{12} = 1000(1.06)^{12} \approx \text{Rs } 2012.20$.

**Grader Keywords:** **Characteristic equation**, **Homogeneous solution $a_n^{(h)}$**, **Particular solution $a_n^{(p)}$**, **Multiplicity / Resonance ($n^s$)**, **Initial conditions applied to total solution**.  
**Memory Hook:** *"Char-roots first, Particular next (bump by $n$ if RHS clashes with a root), Plug $a_0, a_1$ dead last."*

---

### Q4.2: Ordinary Generating Functions (OGF) & Coefficient Extraction
**Frequency:** **5/5 papers** *(Model QP Q17–18; Dec 2020 Q8; Dec 2021 Q7, Q8; Dec 2022 Q18a; Dec 2023 Q7, Q17b, Q18b)*

**Exam-Ready Answer:**
- **Definition:** The OGF of sequence $\{a_n\}_{n\ge 0}$ is $G(x) = \sum_{n=0}^{\infty} a_n x^n$.
- **3 Essential Identities (Memorize Cold):**
  1. $\frac{1}{1 - kx} = \sum_{r=0}^{\infty} k^r x^r$
  2. **Negative Binomial / Extended Binomial:**
     $$(1 - x)^{-n} = \sum_{r=0}^{\infty} \binom{n + r - 1}{r} x^r \qquad \text{and} \qquad (1 - kx)^{-n} = \sum_{r=0}^{\infty} \binom{n + r - 1}{r} k^r x^r$$
  3. **Finite Sum:** $1 + x + x^2 + \dots + x^n = \frac{1 - x^{n+1}}{1 - x}$ *(Dec 2021 Q7, 3m)*.

**Worked PYQ Examples:**
- **Dec 2020 Q8 (3m) & Dec 2023 Q18b (7m):** Find coeff. of $x^{15}$ in $f(x) = (x^2 + x^3 + x^4 + \dots)^4$.
  - Factor out $x^2$ from each of the 4 factors: $f(x) = x^8(1 + x + x^2 + \dots)^4 = x^8 (1 - x)^{-4}$.
  - Coeff of $x^{15}$ in $f(x)$ $=$ Coeff of $x^{15-8} = x^7$ in $(1-x)^{-4} = \binom{4+7-1}{7} = \binom{10}{7} = \binom{10}{3} = \mathbf{120}$.
- **Dec 2023 Q17b (7m):** Coeff of $x^5$ in $(1 - 2x)^{-7}$:
  - $= \binom{7 + 5 - 1}{5} 2^5 = \binom{11}{5} \cdot 32 = 462 \times 32 = \mathbf{14784}$.
- **Dec 2021 Q8 (3m):** Coeff of $x^7$ in $(1 + x + x^2 + \dots)^{15} = (1 - x)^{-15}$:
  - $= \binom{15+7-1}{7} = \binom{21}{7} = \mathbf{116280}$.
- **Dec 2022 Q18a (6m):** Distribute 24 rifle shells to 4 officers, $3 \le x_i \le 8$:
  - Need coeff of $x^{24}$ in $(x^3 + x^4 + \dots + x^8)^4 = x^{12}(1 - x^6)^4(1 - x)^{-4}$.
  - Need coeff of $x^{12}$ in $(1 - 4x^6 + 6x^{12} - \dots)(1 - x)^{-4}$:
    $$= \binom{4+12-1}{12} - 4\binom{4+6-1}{6} + 6\binom{4+0-1}{0} = \binom{15}{3} - 4\binom{9}{3} + 6(1) = 455 - 336 + 6 = \mathbf{125}.$$

**Grader Keywords:** **Geometric series $\frac{1}{1-x}$**, **Extended Binomial Theorem**, **$\binom{n+r-1}{r}$**, **Factor out lowest power**.  
**Memory Hook:** *"Factor out $x^{\text{min}}$, convert $(1+x+\dots)^n$ to $(1-x)^{-n}$, and coeff of $x^r$ is always $\binom{n+r-1}{r}$."*

---

### Q4.3: Exponential Generating Functions (EGF) vs OGF
**Frequency:** **4/5 papers** *(Model QP Q7; Dec 2021 Q17b; Dec 2022 Q8; Dec 2023 Q7)*

**Exam-Ready Answer:**
| Feature | Ordinary Generating Function (OGF) | Exponential Generating Function (EGF) |
| :--- | :--- | :--- |
| **Formula** | $G(x) = \sum_{n=0}^{\infty} a_n x^n$ | $E(x) = \sum_{n=0}^{\infty} a_n \frac{x^n}{n!}$ |
| **Use Case** | Selections / Combinations (order doesn't matter) | Arrangements / Permutations (order matters) |
| **Sequence $1,1,1,\dots$** | $\frac{1}{1-x} = 1 + x + x^2 + \dots$ | $e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots$ |
| **Sequence $1,-1,1,-1,\dots$** *(Dec 2022 Q8)* | $\frac{1}{1+x}$ | $e^{-x} = \sum_{n=0}^{\infty} (-1)^n \frac{x^n}{n!}$ |

- **Dec 2021 Q17b (6m):** Find sequence generated by EGF $f(x) = \frac{1}{1-x}$:
  - Expand: $\frac{1}{1-x} = \sum_{n=0}^{\infty} x^n = \sum_{n=0}^{\infty} \mathbf{n!} \cdot \frac{x^n}{n!}$.
  - Therefore $a_n = n!$, i.e., sequence is **$1, 1, 2, 6, 24, 120, \dots$** *(Note: if $f(x) = \frac{1}{1-x} + 2x^3$ as in `Important Qs.pdf`, then $2x^3 = 12\frac{x^3}{3!}$, so $a_3 = 3! + 12 = 18$ and $a_n = n!$ for $n \neq 3$).*

**Grader Keywords:** **$\sum_{n=0}^\infty a_n \frac{x^n}{n!}$**, **$e^x$ / $e^{-x}$**, **$a_n = n!$**.  
**Memory Hook:** *"EGF puts $n!$ under $x^n$ — so to read $a_n$, multiply the plain $x^n$ coefficient by $n!$."*

---

### Step 3: Rapid-Fire Check (Module 4)
1. Find the coefficient of $x^{12}$ in $(x + x^2 + x^3 + \dots)^5$. *(3 Marks)*
2. Find the sequence generated by the exponential generating function $E(x) = e^{3x}$. *(3 Marks)*
3. Solve $a_{n+2} - 5a_{n+1} + 6a_n = 4^n$, $n \ge 0$, given $a_0 = 0, a_1 = 2$. *(7 Marks)*

---

## Step 2: Module 3 — High-Frequency PYQ Answer Bank (Priority #2)

### Q3.1: Posets, Hasse Diagrams ($D_{42}$, $P(A)$, Divisibility) & Lattice Complements
**Frequency:** **5/5 papers** *(Model QP Q5, Q15b; Dec 2020 Q6, Q15b, Q16b; Dec 2021 Q16a, Q16b; Dec 2022 Q6, Q15a, Q16a, Q16b; Dec 2023 Q6, Q16a, Q16b)*

**Exam-Ready Answer:**
- **Partial Order Relation ($R$ on $A$):** Must be **Reflexive** ($aRa$), **Antisymmetric** ($aRb \land bRa \implies a=b$), and **Transitive** ($aRb \land bRc \implies aRc$). $(A, R)$ is a **Poset**.
- **Hasse Diagram Rules:** Draw smaller elements below larger ones; **omit self-loops** (reflexivity), **omit transitive shortcuts** (e.g., if $2\mid 6$ and $6\mid 42$, omit $2\to 42$), and **omit arrowheads** (edges go upward).
- **Lattice:** A poset where every pair $\{a, b\}$ has a **GLB (meet, $a \land b$)** and **LUB (join, $a \lor b$)**.
  - **Bounded Lattice:** Has a least element $0$ and greatest element $1$.
  - **Complement of $a$:** Element $b$ such that $a \lor b = 1$ and $a \land b = 0$.
  - **Distributive Lattice:** $a \land (b \lor c) = (a \land b) \lor (a \land c)$ and $a \lor (b \land c) = (a \lor b) \land (a \lor c)$.

**Worked PYQ Examples:**
- **Hasse Diagram & Complements of $D_{42}$ (Dec 2020 Q16b, 8m & Dec 2023 Q16b, 7m):**
  $42 = 2 \times 3 \times 7$. Divisors $D_{42} = \{1, 2, 3, 6, 7, 14, 21, 42\}$ under divisibility ($\mid$). Here $0 = 1$, $1_{\text{top}} = 42$, $a \land b = \gcd(a,b)$, $a \lor b = \text{lcm}(a,b)$.
  ```text
           42
         / | \
        6  14 21
       /| / \ |\
      2  3   7  (edges: 2-6, 2-14; 3-6, 3-21; 7-14, 7-21)
       \ | /
         1
  ```
  *(Exact edges: $1\to 2,3,7$; $2\to 6,14$; $3\to 6,21$; $7\to 14,21$; $6,14,21\to 42$.)*  
  **Complements** (since $a \land b = \gcd(a,b)=1$ and $a \lor b = \text{lcm}(a,b)=42 \implies \bar{a} = 42/a$):
  | Element | $1$ | $2$ | $3$ | $6$ | $7$ | $14$ | $21$ | $42$ |
  | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
  | **Complement** | $42$ | $21$ | $14$ | $7$ | $6$ | $3$ | $2$ | $1$ |

- **Proper Subsets $Q(A)$ vs Power Set $P(A)$ for $A=\{a,b,c\}$ (Dec 2020 Q15b, Dec 2021 Q16a, Dec 2022 Q16a):**
  - $(P(A), \subseteq)$ has 8 elements ($\emptyset$ at bottom, $\{a,b,c\}$ at top) → identical cube Hasse diagram to $D_{42}$ → **IS a Boolean/Distributive Lattice**.
  - $Q(A) = P(A) \setminus \{A\}$ (7 proper subsets): **Minimal** = $\{\emptyset\}$, **Maximal** = $\{\{a,b\}, \{a,c\}, \{b,c\}\}$. **NOT a lattice** because $\{a,b\} \lor \{a,c\} = \{a,b,c\} \notin Q(A)$ (no LUB exists!).
- **Distributive Lattice Cancellation Law (Dec 2023 Q16a, 7m):** Given $a \lor b = a \lor c$ and $a \land b = a \land c$, prove $b = c$:
  $$b = b \land (b \lor a) = b \land (a \lor c) = (b \land a) \lor (b \land c) = (a \land c) \lor (b \land c) = (a \lor b) \land c = (a \lor c) \land c = c.$$
  *(Uses Absorption + Substitution + Distributivity + Commutativity + Absorption!)*

**Grader Keywords:** **Reflexive, Antisymmetric, Transitive**, **Cover relation (no loops/transitive edges)**, **GLB ($\gcd$) & LUB ($\text{lcm}$)**, **$a \lor b = 1, a \land b = 0$**, **Distributive / Absorption laws**.  
**Memory Hook:** *"In $D_{42}$, the Hasse diagram is a 3D cube of primes $\{2,3,7\}$, and every complement is literally $42/x$."*

---

### Q3.2: Properties of Relations & Equivalence Classes ($\bmod k$)
**Frequency:** **5/5 papers** *(Model QP Q15a, Q16b; Dec 2020 Q5, Q16a; Dec 2021 Q15a, Q15b; Dec 2022 Q15b; Dec 2023 Q5)*

**Exam-Ready Answer:**
- **Equivalence Relation:** **Reflexive** ($\forall a, (a,a)\in R$), **Symmetric** ($(a,b)\in R \implies (b,a)\in R$), and **Transitive** ($(a,b),(b,c)\in R \implies (a,c)\in R$).
- **Equivalence Class of $a$:** $[a] = \{x \in A \mid (x, a) \in R\}$. Equivalence classes form a **partition** of $A$ (disjoint, union $= A$).

**Worked PYQ Examples:**
- **Dec 2020 Q16a (6m):** $R$ on $\mathbb{Z}$ by $xRy$ iff $4 \mid (x-y)$. Find all equivalence classes:
  - By division algorithm, remainders mod 4 are $0, 1, 2, 3$. Thus there are **4 equivalence classes**:
    - $[0] = \{\dots, -8, -4, 0, 4, 8, \dots\} = 4\mathbb{Z}$
    - $[1] = \{\dots, -7, -3, 1, 5, 9, \dots\} = 4\mathbb{Z}+1$
    - $[2] = \{\dots, -6, -2, 2, 6, 10, \dots\} = 4\mathbb{Z}+2$
    - $[3] = \{\dots, -5, -1, 3, 7, 11, \dots\} = 4\mathbb{Z}+3$
- **Model QP Q15a (8m):** On $A\times A$ where $A=\{1,\dots,12\}$, $(a,b)R(c,d) \iff a+d = b+c$ (i.e., $a-b = c-d$):
  - Equivalence class of $(2,5)$: need $2-5 = c-d = -3 \implies d = c + 3$.
  - With $c, d \in \{1,\dots,12\}$: $[(2,5)] = \{(1,4), (2,5), (3,6), (4,7), (5,8), (6,9), (7,10), (8,11), (9,12)\}$.
- **Dec 2021 Q15b (6m):** $R = \{(1,2), (2,1), (2,3)\}$ on $A=\{1,2,3\}$:
  - **Not symmetric** ($(2,3)\in R$ but $(3,2)\notin R$). **Not antisymmetric** ($(1,2),(2,1)\in R$ with $1\neq 2$).
- **Dec 2020 Q5 (3m):** Relation on $\{1,2,3,4\}$ that is reflexive & transitive, not symmetric:
  - $R = \{(1,1),(2,2),(3,3),(4,4),(1,2)\}$.

**Grader Keywords:** **Reflexive**, **Symmetric**, **Transitive**, **Partition of $A$**, **Equivalence class $[a]$**.  
**Memory Hook:** *"Equivalence = R-S-T (slices set into disjoint buckets); Poset = R-A-T (builds a hierarchy)."*

---

### Q3.3: Functions, Composition, Domain/Range & Counting Relations
**Frequency:** **5/5 papers** *(Model QP Q6, Q16a; Dec 2020 Q15a; Dec 2021 Q5, Q6; Dec 2022 Q5; Dec 2023 Q15a, Q15b)*

**Exam-Ready Answer:**
- **Composition:** $(f \circ g)(x) = f(g(x))$ *(apply $g$ FIRST, then $f$)*.
  - *Dec 2020 Q15a (6m):* $f(n)=n^2, g(n)=n+1, h(n)=n-1$:
    - $(f \circ g \circ h)(n) = f(g(n-1)) = f(n) = n^2$
    - $(g \circ f \circ h)(n) = g(f(n-1)) = (n-1)^2 + 1$
    - $(h \circ f \circ g)(n) = h(f(n+1)) = (n+1)^2 - 1 = n^2 + 2n$
- **Well-Defined Function Check (*Dec 2021 Q6, 3m*):** $f(x) = \frac{1}{x^2 - 2}$:
  - $f:\mathbb{R}\to\mathbb{R}$: **NO** (undefined at $x = \pm\sqrt{2} \in \mathbb{R}$).
  - $f:\mathbb{Z}\to\mathbb{R}$: **YES** ($\pm\sqrt{2} \notin \mathbb{Z}$, so denominator never zero for integers).
- **Counting Subsets / Relations (*Dec 2021 Q5, 3m*):** $|A|=8, |B|=5 \implies |A\times B| = 40 \implies |P(A\times B)| = \mathbf{2^{40}}$ (also equals the number of binary relations from $A$ to $B$).
- **Image of Subsets (*Dec 2023 Q15b, 8m*):** $f(S) = \{f(x) \mid x \in S\}$. For $f=\{(1,w),(2,x),(3,x),(4,y),(5,y)\}$: $f(\{1,2\})=\{w,x\}$, $f(\{1,2,3\})=\{w,x\}$, $f(\{2,3\})=\{x\}$, $f(\{2,3,4,5\})=\{x,y\}$.

**Grader Keywords:** **$(f \circ g)(x) = f(g(x))$**, **Domain / Well-defined**, **One-to-one ($f(a)=f(b)\implies a=b$)**, **$|P(A\times B)| = 2^{|A||B|}$**.  
**Memory Hook:** *"In $f \circ g$, the function closest to $x$ acts first; $|P(A\times B)| = 2^{mn}$."*

---

### Step 3: Rapid-Fire Check (Module 3)
1. Let $A = \{1,2,3\}$ and $B = \{a,b,c,d\}$. How many binary relations exist from $A$ to $B$? *(3 Marks)*
2. Check if $R = \{(x,y) \in \mathbb{Z}\times\mathbb{Z} \mid x - y \text{ is even}\}$ is an equivalence relation; list all equivalence classes. *(6 Marks)*
3. Draw the Hasse diagram of $D_{30}$ ($30 = 2\times 3\times 5$) under divisibility and list the complement of every element. *(8 Marks)*

---

## Step 2: Module 1 — High-Frequency PYQ Answer Bank (Priority #3)

### Q1.1: Argument Validity (Rules of Inference & Proof by Contradiction)
**Frequency:** **5/5 papers** *(Model QP Q11a, Q12a, Q12b; Dec 2020 Q11b, Q12b; Dec 2021 Q11a, Q12a; Dec 2022 Q11b, Q12a; Dec 2023 Q11a, Q12a)*

**Exam-Ready Answer:**
**Must-Know Rules of Inference Table:**
| Rule | Premises | Conclusion | Rule | Premises | Conclusion |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Modus Ponens (MP)** | $p, \; p\to q$ | $q$ | **Disjunctive Syllogism (DS)** | $p\lor q, \; \neg p$ | $q$ |
| **Modus Tollens (MT)** | $\neg q, \; p\to q$ | $\neg p$ | **Simplification** | $p \land q$ | $p$ |
| **Hypothetical Syllogism (HS)** | $p\to q, \; q\to r$ | $p\to r$ | **Conjunction / Addition** | $p, q$ / $p$ | $p\land q$ / $p\lor q$ |

- **Two Proof Methods:**
  1. **Direct Method:** Apply MP, MT, HS, DS, De Morgan's step-by-step to derive conclusion $C$.
  2. **Indirect / Proof by Contradiction:** Add **$\neg C$ (negated conclusion)** as an extra premise and derive $p \land \neg p$ (contradiction). *(Best whenever conclusion is $p \to q$ or $\neg r \to \neg t$: assume $\neg(\neg r \to \neg t) \equiv \neg r \land t$!)*
  3. **Disproving Invalid Arguments (*Dec 2022 Q12a*):** Find ONE truth assignment making **all premises True** and the **conclusion False**.

**Worked PYQ Examples:**
- **Word Problem — Dec 2021 Q11a (8m) (Rochelle):**
  Let $s$: supervisor, $w$: works hard, $r$: pay raise, $c$: new car.
  Premises: (1) $(s\land w)\to r$, (2) $r\to c$, (3) $\neg c$. Conclusion: $\neg s \lor \neg w$.
  1. From (1) & (2) by **HS**: $(s\land w) \to c$.
  2. With (3) $\neg c$ by **MT**: $\neg(s\land w)$.
  3. By **De Morgan's Law**: $\neg s \lor \neg w$. **Valid!**
- **Symbolic Proof by Contradiction — Dec 2023 Q12a (7m):**
  Premises: (1) $p\to(q\to r)$, (2) $p\lor s$, (3) $t\to q$, (4) $\neg s$. Conclusion: $\neg r \to \neg t$.
  1. Assume negation of conclusion: $\neg(\neg r \to \neg t) \equiv \neg r \land t \implies$ (5) $\neg r$ and (6) $t$ (Simplification).
  2. From (2) $p\lor s$ and (4) $\neg s$ by **DS**: (7) $p$.
  3. From (7) $p$ and (1) $p\to(q\to r)$ by **MP**: (8) $q\to r$.
  4. From (6) $t$ and (3) $t\to q$ by **MP**: (9) $q$.
  5. From (9) $q$ and (8) $q\to r$ by **MP**: (10) $r$.
  6. (5) $\neg r$ and (10) $r$ give **$r \land \neg r$ (Contradiction)**. Hence **Valid!**
- **Invalid Argument Counterexample — Dec 2022 Q12a (6m):**
  Premises: $p$, $p\lor q$, $q\to(r\to s)$, $t\to r$. Conclusion: $\neg s \to \neg t$.
  - Need conclusion False: $\neg s = T \implies s = F$, and $\neg t = F \implies t = T$.
  - Set $p=T, r=T, q=F$: Premises are $p(T)$, $p\lor q(T)$, $F\to(T\to F)(T)$, $T\to T(T)$ — all True! Conclusion is $T\to F = F$. **Invalid!**

**Grader Keywords:** **Modus Ponens**, **Modus Tollens**, **Disjunctive Syllogism**, **Hypothetical Syllogism**, **De Morgan's Law**, **Proof by Contradiction ($r\land\neg r$)**.  
**Memory Hook:** *"When stuck on an implication conclusion $A\to B$, assume $A \land \neg B$ and watch the dominoes fall into $X \land \neg X$."*

---

### Q1.2: Truth Tables, Logical Equivalences (Laws of Logic) & Duality
**Frequency:** **5/5 papers** *(Model QP Q1; Dec 2020 Q1, Q11a, Q12a; Dec 2021 Q1, Q2; Dec 2022 Q1, Q11a; Dec 2023 Q1, Q12b)*

**Exam-Ready Answer:**
**Essential Laws of Logic:**
- **Implication:** $p \to q \equiv \neg p \lor q$ *(Used in almost every no-truth-table proof!)*
- **De Morgan's:** $\neg(p \land q) \equiv \neg p \lor \neg q$, $\quad \neg(p \lor q) \equiv \neg p \land \neg q$
- **Distributive:** $p \land (q \lor r) \equiv (p \land q) \lor (p \land r)$, $\quad p \lor (q \land r) \equiv (p \lor q) \land (p \lor r)$
- **Absorption:** $p \lor (p \land q) \equiv p$, $\quad p \land (p \lor q) \equiv p$
- **Domination / Identity:** $p \lor T_0 \equiv T_0, \; p \land T_0 \equiv p, \; p \lor F_0 \equiv p, \; p \land F_0 \equiv F_0$
- **Principle of Duality:** Replace $\land \leftrightarrow \lor$ and $T_0 \leftrightarrow F_0$ (leave variables and $\neg$ unchanged).

**Worked PYQ Examples:**
- **Without Truth Table — Dec 2020 Q1 (3m):** Show $p\to(q\to r) \equiv p\to(\neg q\lor r) \equiv (p\land q)\to r$:
  - $p \to (q \to r) \equiv p \to (\neg q \lor r)$ *(Implication law on inner)*
  - $\equiv \neg p \lor (\neg q \lor r) \equiv (\neg p \lor \neg q) \lor r$ *(Implication + Associative)*
  - $\equiv \neg(p \land q) \lor r \equiv (p \land q) \to r$ *(De Morgan's + Implication)*.
- **Without Truth Table — Dec 2022 Q11a (6m):** Show $(p \lor q) \land \neg(\neg p \land q) \equiv p$:
  - $= (p \lor q) \land (p \lor \neg q)$ *(De Morgan's + Double Negation)*
  - $= p \lor (q \land \neg q)$ *(Distributive)*
  - $= p \lor F_0 = p$ *(Complement + Identity)*.
- **Dual + Laws of Logic — Dec 2023 Q12b (7m):** Dual of $(\neg p \land \neg q) \lor (T_0 \land p) \lor p$:
  - **Dual:** $(\neg p \lor \neg q) \land (F_0 \lor p) \land p$
  - $= (\neg p \lor \neg q) \land p \land p = (\neg p \lor \neg q) \land p$ *(Identity + Idempotent)*
  - $= (\neg p \land p) \lor (\neg q \land p) = F_0 \lor (p \land \neg q) = p \land \neg q$ *(Distributive + Complement + Identity)*.
- **Truth Table Equivalence — Dec 2022 Q1 / Dec 2023 Q1 (3m):** Verify $[p \to (q \lor r)] \iff [\neg r \to (p \to q)]$:
  - Build 8-row table ($p,q,r$); columns for $p\to(q\lor r)$ and $\neg r\to(p\to q)$ are both `F` **only** when $p=T, q=F, r=F$, and `T` on the other 7 rows → **Logically Equivalent**.

**Grader Keywords:** **Implication Law ($\neg p \lor q$)**, **De Morgan's**, **Distributive**, **Identity ($T_0, F_0$)**, **Principle of Duality ($\land\leftrightarrow\lor, T_0\leftrightarrow F_0$)**.  
**Memory Hook:** *"Step 1 of every no-truth-table proof: kill every $\to$ using $p\to q \equiv \neg p \lor q$."*

---

### Q1.3: Converse, Inverse, Contrapositive, Negation & Quantifier Negation
**Frequency:** **4/5 papers** *(Model QP Q2; Dec 2020 Q2; Dec 2021 Q11b, Q12b; Dec 2022 Q2, Q12b; Dec 2023 Q2, Q11b)*

**Exam-Ready Answer:**
For conditional **$p \to q$**:
| Variant | Symbolic | Note / Negation |
| :--- | :--- | :--- |
| **Converse** | $q \to p$ | Not equivalent to $p \to q$ |
| **Inverse** | $\neg p \to \neg q$ | Equivalent to Converse |
| **Contrapositive** | $\neg q \to \neg p$ | **Logically equivalent to $p \to q$** |
| **Negation** | **$\neg(p \to q) \equiv p \land \neg q$** | *"p holds AND q fails"* (NO "if-then" in negation!) |

- **Quantifier Negation (*Dec 2021 Q11b, 6m*):**
  - $\neg \forall x [p(x) \to q(x)] \equiv \exists x \neg[p(x) \to q(x)] \equiv \mathbf{\exists x [p(x) \land \neg q(x)]}$.
- **Negation in Words (*Dec 2023 Q2, 3m*):** *"If cow is black then milk is white"* ($p \to q$).
  - Negation: $p \land \neg q \to$ **"Cow is black and milk is not white."**
- **Converse/Inverse/Contrapositive (*Dec 2023 Q11b, 7m*):** *"If $x$ is even, then $x$ is not divisible by 5"* ($\forall x [E(x) \to \neg D(x)]$):
  - **Converse:** $\neg D(x) \to E(x)$ ("If $x$ is not divisible by 5, then $x$ is even").
  - **Inverse:** $\neg E(x) \to D(x)$ ("If $x$ is not even, then $x$ is divisible by 5").
  - **Contrapositive:** $D(x) \to \neg E(x)$ ("If $x$ is divisible by 5, then $x$ is not even").

**Grader Keywords:** **Contrapositive ($\neg q\to\neg p$)**, **Converse ($q\to p$)**, **Inverse ($\neg p\to\neg q$)**, **Negation ($p \land \neg q$)**, **$\exists x [p(x)\land\neg q(x)]$**.  
**Memory Hook:** *"Negate an arrow ($p\to q$) by keeping the left, flipping $\to$ to $\land$, and negating the right: $p \land \neg q$."*

---

### Step 3: Rapid-Fire Check (Module 1)
1. Write the negation of *"If I study, then I will pass"* both symbolically and in words. *(3 Marks)*
2. Without using truth tables, show that $(p \to q) \land (p \to r) \equiv p \to (q \land r)$. *(6 Marks)*
3. Test validity: $p \to q$, $q \to \neg r$, $r$, $\therefore \neg p$. *(6 Marks)*

---

## Step 2: Module 2 — High-Frequency PYQ Answer Bank (Priority #4)

### Q2.1: Pigeonhole Principle (PHP)
**Frequency:** **5/5 papers** *(Model QP Q3; Dec 2020 Q3, Q14a; Dec 2021 Q13b; Dec 2022 Q13a; Dec 2023 Q3)*

**Exam-Ready Answer:**
- **Basic PHP:** If $n+1$ or more pigeons are placed in $n$ holes, at least one hole contains $\ge 2$ pigeons.
- **Generalized PHP:** If $N$ pigeons are placed in $k$ holes, at least one hole contains at least **$\lceil N/k \rceil$** pigeons.

**Worked PYQ Examples:**
- **Dec 2020 Q3 (3m):** 100 people, min born in same month?
  - $N = 100$ people, $k = 12$ months $\implies \lceil 100/12 \rceil = \lceil 8.33 \rceil = \mathbf{9}$ people.
- **Dec 2022 Q13a (6m) & Dec 2023 Q3 (3m):** $S \subset \mathbb{Z}^+, |S|=37$. Show at least 2 elements have same remainder mod 36:
  - Possible remainders upon division by 36 are $\{0, 1, \dots, 35\} \implies k = 36$ holes.
  - With $N = 37$ integers (pigeons), by PHP, at least $\lceil 37/36 \rceil = \mathbf{2}$ elements share the same remainder.
- **Dec 2020 Q14a (6m):** Select 7 distinct numbers from $\{1, 2, \dots, 11\}$; prove two sum to 12:
  - Form 6 holes (5 pairs summing to 12 + 1 singleton): $\{1,11\}, \{2,10\}, \{3,9\}, \{4,8\}, \{5,7\}, \{6\}$.
  - Selecting 7 numbers into 6 holes forces at least 2 numbers from the same pair, whose sum is $12$.
- **Dec 2021 Q13b (6m):** Auditorium seats 800; guarantee 2 people with same first & last initials:
  - Total initial pairs (holes) $= 26 \times 26 = 676$. By PHP, **$676 + 1 = 677$** seats must be occupied.

**Grader Keywords:** **Pigeons ($N$)**, **Pigeonholes ($k$)**, **Generalized PHP $\lceil N/k \rceil$**.  
**Memory Hook:** *"Always name your Pigeons and your Holes explicitly first — once $N > k$, PHP gives the remaining 2 marks for free."*

---

### Q2.2: Principle of Inclusion–Exclusion (PIE) & Derangements
**Frequency:** **5/5 papers** *(Model QP Q14a; Dec 2020 Q13b; Dec 2021 Q3; Dec 2022 Q4, Q14b; Dec 2023 Q13b, Q14b)*

**Exam-Ready Answer:**
- **3-Set PIE (Divisibility Formula):**
  $$|A_1' \cap A_2' \cap A_3'| = N - (|A_1|+|A_2|+|A_3|) + (|A_1\cap A_2|+|A_1\cap A_3|+|A_2\cap A_3|) - |A_1\cap A_2\cap A_3|$$
- **Derangements $D_n$** (permutations of $n$ items with **NO** item in its original spot):
  $$D_n = n!\left(1 - \frac{1}{1!} + \frac{1}{2!} - \frac{1}{3!} + \dots + \frac{(-1)^n}{n!}\right) \qquad \left(\text{for } n \ge 5, \;\; \frac{D_n}{n!} \approx e^{-1} \approx 0.3679\right)$$

**Worked PYQ Examples:**
- **Dec 2020 Q13b (8m):** Positive integers $1 \le n \le 100$ NOT divisible by 2, 3, or 5:
  - $N = 100$. $|A_2|=\lfloor 100/2\rfloor=50$, $|A_3|=33$, $|A_5|=20$.
  - $|A_2\cap A_3|=\lfloor 100/6\rfloor=16$, $|A_2\cap A_5|=10$, $|A_3\cap A_5|=6$. $|A_2\cap A_3\cap A_5|=\lfloor 100/30\rfloor=3$.
  - Answer $= 100 - (50+33+20) + (16+10+6) - 3 = 100 - 103 + 32 - 3 = \mathbf{26}$.
- **Dec 2023 Q14b (6m):** Same for $1 \le n \le 2000$ not divisible by 2, 3, or 5:
  - $= 2000 - (1000 + 666 + 400) + (333 + 200 + 133) - 66 = 2000 - 2066 + 666 - 66 = \mathbf{534}$.
- **Dec 2021 Q3 (3m):** Permutations of $1,2,3,4,5,6,7$ that are **NOT** derangements:
  - $D_7 = 7!\left(1 - 1 + \frac{1}{2} - \frac{1}{6} + \frac{1}{24} - \frac{1}{120} + \frac{1}{720} - \frac{1}{5040}\right) = 2520 - 840 + 210 - 42 + 7 - 1 = 1854$.
  - Not derangements $= 7! - D_7 = 5040 - 1854 = \mathbf{3186}$.
- **Dec 2022 Q4 (3m):** Probability 100 letters all in wrong envelopes $= \frac{D_{100}}{100!} = \sum_{k=0}^{100} \frac{(-1)^k}{k!} \approx e^{-1} \approx \mathbf{0.3679}$.

**Grader Keywords:** **Inclusion–Exclusion**, **$\lfloor N/d \rfloor$**, **Derangement $D_n$**, **Alternating sum $\frac{(-1)^k}{k!}$**.  
**Memory Hook:** *"PIE alternates $+ \text{All} - \text{Singles} + \text{Pairs} - \text{Triples}$; Derangement does the exact same alternating sign with $1/k!$."*

---

### Q2.3: Word/Digit Permutations, Combinations, Binomial/Multinomial & Stars-and-Bars
**Frequency:** **5/5 papers** *(Model QP Q4, Q13a, Q13b, Q14b; Dec 2020 Q4, Q13a, Q14b; Dec 2021 Q4, Q13a, Q14a, Q14b; Dec 2022 Q3, Q13b, Q14a; Dec 2023 Q4, Q13a, Q14a)*

**Exam-Ready Answer:**
1. **Permutations with Repeated Letters:** $\frac{n!}{n_1!\,n_2!\cdots n_k!}$.
   - **Block Trick ("together"):** Tie the grouped letters into 1 super-letter, arrange all units, then multiply by internal arrangements of the block!
   - *Dec 2020 Q4 (3m) — `MATHEMATICS` (11 letters: M2, A2, T2; Vowels: A,A,E,I):*
     8 units (7 consonants + 1 vowel block) $\to \frac{8!}{2!\,2!} \times \frac{4!}{2!} = 10080 \times 12 = \mathbf{120960}$.
   - *Dec 2022 Q3 (3m) — `SOCIOLOGICAL` (12 letters: O3, C2, I2, L2) with A & G adjacent:*
     11 units $\times$ $2!$ internal $= \frac{11!}{3!\,2!\,2!\,2!} \times 2 = \mathbf{1663200}$.
2. **Binomial & Multinomial Coefficients:**
   - $(ax + by)^n = \sum_{k=0}^n \binom{n}{k} (ax)^{n-k}(by)^k$. *(Dec 2021 Q14b: coeff of $x^9y^3$ in $(2x-3y)^{12} = \binom{12}{3}2^9(-3)^3 = \mathbf{-3041280}$.)*
   - Multinomial coeff of $x_1^{n_1}x_2^{n_2}x_3^{n_3}$ in $(c_1 x_1 + c_2 x_2 + c_3 x_3)^n$ is $\frac{n!}{n_1!n_2!n_3!} c_1^{n_1} c_2^{n_2} c_3^{n_3}$. *(Dec 2020 Q13a: $xyz^2$ in $(2x-y-z)^4 = \frac{4!}{1!1!2!}(2)^1(-1)^1(-1)^2 = \mathbf{-24}$.)*
3. **Stars and Bars (Integer Solutions to $x_1 + x_2 + \dots + x_r = n$):**
   - Non-negative ($x_i \ge 0$): **$\binom{n + r - 1}{r - 1}$**
   - Positive ($x_i \ge 1$): **$\binom{n - 1}{r - 1}$** *(give 1 to each first)*
   - General lower bound ($x_i \ge L_i$): Substitute $y_i = x_i - L_i \ge 0$, solve for $\sum y_i = n - \sum L_i$.
   - *Dec 2022 Q13b (8m) — $x_1+x_2+x_3+x_4 = 32$:*
     (i) $x_i \ge 0$: $\binom{35}{3} = 6545$; (ii) $x_i > 0$: $\binom{31}{3} = 4495$; (iii) $x_i \ge -2$ ($y_i = x_i+2 \ge 0 \implies \sum y_i = 40$): $\binom{43}{3} = 12341$.

**Grader Keywords:** **Permutations with repetition ($\frac{n!}{n_1!\dots}$)**, **Binomial / Multinomial theorem**, **Stars and Bars $\binom{n+r-1}{r-1}$**.  
**Memory Hook:** *"Lower bound $x_i \ge L$? Shift $y_i = x_i - L$ so every variable starts at $0$, then apply $\binom{N+r-1}{r-1}$."*

---

### Step 3: Rapid-Fire Check (Module 2)
1. In how many ways can the letters of `ALLAHABAD` be arranged? *(3 Marks)*
2. Find the number of integers from $1$ to $500$ that are NOT divisible by $2, 3,$ or $5$. *(6 Marks)*
3. Find the number of non-negative integer solutions to $x_1 + x_2 + x_3 + x_4 = 20$ where $x_1 \ge 2$ and $x_2 \ge 3$. *(6 Marks)*

---

## Step 2: Module 5 — High-Frequency PYQ Answer Bank (Priority #5 — Selective Mastery)

### Q5.1: Algebraic Systems, Short Abelian Proofs & Idempotents (Easiest Module 5 Points!)
**Frequency:** **5/5 papers** *(Model QP Q9, Q10, Q19a, Q20b; Dec 2020 Q9, Q10; Dec 2021 Q19a; Dec 2022 Q9, Q19a; Dec 2023 Q9, Q10, Q19a, Q20a, Q20b)*

**Exam-Ready Answer:**
**Hierarchy of Algebraic Structures $(G, *)$:**
1. **Semigroup:** Closure + **Associativity** $(a*b)*c = a*(b*c)$. *(Counterexample: $(\mathbb{Z}, -)$ is NOT a semigroup since $(5-3)-2=0 \neq 5-(3-2)=4$ — Dec 2023 Q9, 3m!)*
2. **Monoid:** Semigroup + **Identity $e$** ($a*e = e*a = a$). *(Example: $(\mathbb{N}_0, +)$ with $e=0$ — Dec 2022 Q9, 3m.)*
3. **Group:** Monoid + **Inverse $a^{-1}$** for every $a \in G$ ($a*a^{-1}=e$). *(Counterexample: $(\mathbb{R}, \cdot)$ is NOT a group because $0 \in \mathbb{R}$ has no multiplicative inverse — Dec 2021 Q19a, 8m!)*
4. **Abelian Group:** Group + **Commutativity** ($a*b = b*a$).

**3 Short High-Frequency Proofs (Memorize These Exact 4-Line Proofs!):**
- **Proof 1 — Abelian iff $(ab)^2 = a^2 b^2$ *(Model QP Q20b, Dec 2022 Q19a, Dec 2023 Q20b — 6–7 Marks!)*:**
  - ($\Rightarrow$) If $G$ is abelian: $(ab)^2 = (ab)(ab) = a(ba)b = a(ab)b = a^2 b^2$.
  - ($\Leftarrow$) If $(ab)^2 = a^2 b^2$: then $abab = aabb$. Left-cancel $a$ and right-cancel $b$ (multiply by $a^{-1}$ on left, $b^{-1}$ on right) $\implies ba = ab$. Thus $G$ is abelian.
- **Proof 2 — Idempotent Elements of an Abelian Monoid $(M, *, e)$ Form a Submonoid *(Dec 2020 Q10, Dec 2023 Q20a — 3–7 Marks!)*:**
  - Let $S = \{a \in M \mid a * a = a\}$.
  - **Identity:** $e * e = e \implies e \in S$ ($S \neq \emptyset$).
  - **Closure:** For $a, b \in S$, $(a*b)*(a*b) = (a*a)*(b*b)$ *(by associativity & commutativity)* $= a*b \implies a*b \in S$.
  - **Associativity** is inherited from $M$. Hence $(S, *, e)$ is a submonoid.
- **Proof 3 — $(\mathbb{Q}\setminus\{1\}, *)$ with $a * b = a + b - ab$ is an Abelian Group *(Model QP Q19a, 8m)*:**
  - **Closure:** If $a*b = 1 \implies a+b-ab = 1 \implies (1-a)(1-b)=0 \implies a=1$ or $b=1$ (impossible).
  - **Associativity & Commutativity:** $a*b = a+b-ab = b*a$; $(a*b)*c = a+b+c - ab - bc - ca + abc = a*(b*c)$.
  - **Identity:** $a*e = a \implies a+e-ae=a \implies e(1-a)=0 \implies \mathbf{e = 0}$.
  - **Inverse:** $a*a^{-1} = 0 \implies a + a^{-1}(1-a) = 0 \implies \mathbf{a^{-1} = \frac{-a}{1-a} \neq 1}$.

**Grader Keywords:** **Closure**, **Associativity**, **Identity element $e$**, **Inverse $a^{-1}$**, **Cancellation law**, **Idempotent ($a*a=a$)**.  
**Memory Hook:** *"C-A-I-I-C: Semigroup (C-A) → Monoid (+Id) → Group (+Inv) → Abelian (+Comm)."*

---

### Q5.2: Cyclic Groups, Generators ($\mathbb{Z}_n, \{1,-1,i,-i\}$) & Homomorphisms
**Frequency:** **5/5 papers** *(Dec 2020 Q19a, Q20b; Dec 2021 Q9, Q10, Q20a; Dec 2022 Q19b, Q20a; Dec 2023 Q19b)*

**Exam-Ready Answer:**
- **Generators of $(\mathbb{Z}_n, +_n)$ (*Dec 2021 Q10, 3m*):** $k \in \mathbb{Z}_n$ is a generator iff **$\gcd(k, n) = 1$**.
  - $\mathbb{Z}_{12}$: Generators $= \mathbf{\{1, 5, 7, 11\}}$.
  - $\mathbb{Z}_p$ ($p$ prime): Generators $= \mathbf{\{1, 2, \dots, p-1\}}$.
- **Group $G = \{1, -1, i, -i\}$ under multiplication (*Dec 2022 Q19b, 8m*):**
  - **Cayley Table** confirms closure, associativity (complex mult), identity $= 1$, inverses ($1^{-1}=1, (-1)^{-1}=-1, i^{-1}=-i, (-i)^{-1}=i$).
  - **Cyclic?** Yes! Generators are **$i$** ($i^1=i, i^2=-1, i^3=-i, i^4=1$) and **$-i$**.
  - **Element Orders:** $o(1)=1$, $o(-1)=2$, $o(i)=4$, $o(-i)=4$.
- **Homomorphism Check (*Dec 2021 Q9, Dec 2022 Q20a*):** $f:(S,+)\to(T,\cdot)$ is a homomorphism iff **$f(a+b) = f(a)\cdot f(b)$** (plus $f(e_S)=e_T$ for monoid homomorphism).
  - $f(n) = 3^n$: $f(a+b) = 3^{a+b} = 3^a\cdot 3^b = f(a)\cdot f(b)$ and $f(0)=3^0=1$ → **YES (Monoid homomorphism)**.
  - $f(n) = n$: $f(a+b) = a+b \neq ab = f(a)\cdot f(b)$ → **NO**.
- **Cyclic Monoid is Abelian (*Dec 2023 Q19b, 7m*):** Let $M = \langle a \rangle = \{a^k \mid k \ge 0\}$. For any $x, y \in M$, $x = a^m, y = a^n$. Then $x*y = a^m * a^n = a^{m+n} = a^{n+m} = a^n * a^m = y*x$.

**Grader Keywords:** **Generator ($\gcd(k,n)=1$)**, **Order of element ($a^k = e$)**, **Structure-preserving $f(a*b)=f(a)\circ f(b)$**.  
**Memory Hook:** *"In $\mathbb{Z}_n$, coprimes generate; in homomorphisms, $f(a+b)=f(a)\cdot f(b)$ means exponentials like $3^n$ and $\ln x$ always pass."*

---

### Q5.3: Subgroups, Cosets & Lagrange's Theorem (Skip Unless Aiming for 75+)
**Frequency:** **4/5 papers** *(Model QP Q19b, Q20a; Dec 2020 Q19b, Q20a; Dec 2021 Q19b, Q20b; Dec 2022 Q10, Q20b)*

**Exam-Ready Answer (Key Statements & Quick Templates):**
- **Lagrange's Theorem (*Dec 2020 Q20a, Dec 2022 Q10*):** If $H$ is a subgroup of a finite group $G$, then the **order of $H$ divides the order of $G$** ($|H| \mid |G|$), and $|G| = [G:H] \cdot |H|$.
  - *Proof Outline:* Partition $G$ into distinct left cosets $aH$; show $|aH| = |H|$ via bijection $h \mapsto ah$; since $G = \bigsqcup_{i=1}^k a_i H$, $|G| = k|H|$.
- **Left Cosets Example (*Dec 2021 Q20b, 6m*):** $G = (\mathbb{Z}, +)$, $H = 4\mathbb{Z} = \{\dots, -4, 0, 4, 8, \dots\}$.
  - Distinct left cosets ($a + H$): **$H$**, **$1 + H$**, **$2 + H$**, **$3 + H$** (exact same 4 buckets as mod 4 equivalence classes!).
- **Intersection of Subgroups $H \cap K$ (*Dec 2021 Q19b, 6m*):** Non-empty ($e \in H \cap K$). If $a, b \in H \cap K$, then $ab^{-1} \in H$ and $ab^{-1} \in K$ (since $H, K$ are subgroups) $\implies ab^{-1} \in H \cap K \implies H \cap K$ is a subgroup.

**Grader Keywords:** **Left coset $aH$**, **Bijection $|aH|=|H|$**, **Disjoint partition of $G$**, **One-step subgroup test ($ab^{-1} \in H$)**.  
**Memory Hook:** *"Cosets are just modular buckets — every bucket has exact size $|H|$, so $|H|$ must divide $|G|$."*

---

### Step 3: Rapid-Fire Check (Module 5)
1. Is $(\mathbb{Z}, -)$ a semigroup? Justify your answer. *(3 Marks)*
2. List all generators of $(\mathbb{Z}_{10}, +_{10})$ and find the order of element $4 \in \mathbb{Z}_{10}$. *(3 Marks)*
3. Prove that a group $G$ is abelian if and only if $(ab)^2 = a^2 b^2$ for all $a, b \in G$. *(6 Marks)*
