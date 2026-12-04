# CST203: Logic System Design — 80/20 Exam Prep

**Target:** Pass (**40/100**) + Safety Buffer (**55–65/100**) | **Scheme:** KTU 2019 (S3 CSE)

## Source PDFs Analyzed
- **Syllabus & Model Question Paper:** [LOGIC SYSTEM DESIGN .pdf](./LOGIC%20SYSTEM%20DESIGN%20.pdf)
- **Dec 2020 (`0800CST203122001`):** [CST203 LOGIC SYSTEM DESIGN, DECEMBER 2020.pdf](./PYQ/CST203%20LOGIC%20SYSTEM%20DESIGN,%20DECEMBER%202020.pdf)
- **Dec 2021 (`0800CST203122004`):** [CST203 LOGIC SYSTEM DESIGN, DECEMBER 2021.pdf](./PYQ/CST203%20LOGIC%20SYSTEM%20DESIGN,%20DECEMBER%202021.pdf)
- **Dec 2022 (`0800CST203122101`):** [CST203 LOGIC SYSTEM DESIGN, DECEMBER 2022.pdf](./PYQ/CST203%20LOGIC%20SYSTEM%20DESIGN,%20DECEMBER%202022.pdf)
- **Dec 2023 (`0800CST203122103`):** [CST203 LOGIC SYSTEM DESIGN, DECEMBER 2023.pdf](./PYQ/CST203%20LOGIC%20SYSTEM%20DESIGN,%20DECEMBER%202023.pdf)
- **Nov 2024 (`08000CST203062401`):** [CST203 LOGIC SYSTEM DESIGN, NOVEMBER 2024.pdf](./PYQ/CST203%20LOGIC%20SYSTEM%20DESIGN,%20NOVEMBER%202024.pdf)
- **May 2025 (`0800CST203122003`):** [CST203 LOGIC SYSTEM DESIGN, MAY 2025.pdf](./PYQ/CST203%20LOGIC%20SYSTEM%20DESIGN,%20MAY%202025.pdf)

---

## Step 1: Pass-Mark Strategy & Frequency Analysis

### Exam Blueprint (100 Marks | 3 Hours)
| Section | Structure | Marks per Question | Total Marks | Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **Part A** | 10 compulsory questions (2 per module) | 3 | **30** | Never leave blank; definitions, 1-line proofs, and quick conversions grab 20–24 easy marks. |
| **Part B** | 5 modules × (Choose 1 of 2 questions) | 14 | **70** | Pick the **mechanical/template** OR option in each module; avoid Quine-McCluskey and 4-bit comparators unless forced. |

### 80/20 High-ROI Topic Table (Top ~20% Topics = 60–70% Marks)
| Rank | Topic | Module | Frequency (6 PYQs) | Exact PYQ Appearances | Avg Marks/Paper |
| :---: | :--- | :---: | :---: | :--- | :---: |
| 1 | **Base Conversions & Negative Reps (1's, 2's, r's, (r-1)'s)** | M1 | **6/6** | Dec20(Q1,2,11a,12), Dec21(Q1,2,11,12b), Dec22(Q1,2,11a,12a), Dec23(Q1,11b,12), Nov24(Q1,2,12a), May25(Q1,2b,11a,12) | 12–16 |
| 2 | **BCD / Octal / Hex Arithmetic** | M1 | **6/6** | Dec20(Q11b), Dec21(Q12), Dec22(Q11b,12b), Dec23(Q11), Nov24(Q11a,c), May25(Q1,11b,12b) | 6–8 |
| 3 | **K-Map Simplification (SOP & POS + Don't Cares)** | M2 | **6/6** | Dec20(Q13), Dec21(Q14a), Dec22(Q13b,14a), Dec23(Q13b), Nov24(Q14b), May25(Q4,13a) | 9–12 |
| 4 | **Universal Gates (NAND/NOR) & De Morgan's Laws** | M2 | **6/6** | Dec20(Q3,4), Dec21(Q3,13b), Dec22(Q13a,b,14a), Dec23(Q3,13a,14b), Nov24(Q3,4,13b), May25(Q3,13b,14a) | 7–10 |
| 5 | **Flip-Flops (SR, JK, T, D) + Master-Slave Race-Around** | M4 | **6/6** | Dec20(Q7,17a), Dec21(Q7,8,18), Dec22(Q7,17a), Dec23(Q8,17b,18a), Nov24(Q7,17a), May25(Q7,8) | 10–14 |
| 6 | **Asynchronous & Synchronous Counters (Up/Down/BCD)** | M4 | **6/6** | Dec20(Q17b,18), Dec21(Q17), Dec22(Q8,18), Dec23(Q7,17a,18b), Nov24(Q8,18), May25(Q17,18) | 10–14 |
| 7 | **Ring & Johnson Counters + Shift Registers** | M5 | **6/6** | Dec20(Q9,19), Dec21(Q19), Dec22(Q9,20a), Dec23(Q10,19b,20a), Nov24(Q10,20a), May25(Q20a) | 8–12 |
| 8 | **PLA & ROM Implementations** | M5 | **6/6** | Dec20(Q10), Dec21(Q10,20b), Dec22(Q10,19a), Dec23(Q20b), Nov24(Q20b), May25(Q10) | 5–7 |
| 9 | **Adders / Subtractors & BCD Adder** | M3 | **6/6** | Dec20(Q5,15a,16a), Dec21(Q6,15), Dec22(Q15,16a), Dec23(Q5,15b,16a), Nov24(Q16a), May25(Q5,15a,16b) | 8–14 |
| 10 | **IEEE 754 Floating-Point & Arithmetic Flowcharts** | M5 | **5/6** | Dec20(Q20), Dec21(Q9,20a), Dec22(Q19b,20b), Dec23(Q9,19a), Nov24(Q9,19a), May25(Q9,19,20b) | 7–14 |
| 11 | **MUX / Decoder Realizations & Code Converters** | M3 | **5/6** | Dec20(Q6,15b), Dec21(Q5,16), Dec22(Q6,16), Dec23(Q5,16b), Nov24(Q6,15a), May25(Q6) | 6–9 |

### Module Ranking (Easiest / Highest-ROI → Hardest / Lower-ROI)
| Priority | Module | Difficulty | Safe Marks Target | Why This Rank? |
| :---: | :--- | :---: | :---: | :--- |
| **#1** | **Module 1: Number Systems, Operations & Codes** | Very Easy | **16–20 / 20** | Pure mechanical arithmetic (conversions, complements, BCD/octal/hex). Zero circuit diagrams to memorize. |
| **#2** | **Module 2: Boolean Algebra & K-Maps** | Easy | **14–18 / 20** | Fixed rules for K-maps (SOP/POS), De Morgan's, canonical forms, and bubble-pushing for NAND/NOR. Skip Tabulation if K-map OR option exists. |
| **#3** | **Module 4: Sequential Logic Circuits** | Medium-Easy | **13–17 / 20** | Ultra-repetitive: Master-Slave JK + 4 flip-flop excitation tables + standard Async/Sync counter templates. |
| **#4** | **Module 5: Shift Registers, Algorithms & PLDs** | Medium | **11–15 / 20** | High-yield templates: Ring vs Johnson counter, PLA array, IEEE 754 float format, Bidirectional shift register, Sign-Mag/FP flowcharts. |
| **#5** | **Module 3: Combinational Logic Circuits** | Medium-Hard | **10–14 / 20** | Largest variety of circuits (FA, FS, CLA, BCD Adder, Code Converters, 2/4-bit Comparators, MUX/Decoder, Parity). Focus on 80/20 core only. |

### Minimum Mastery Plan (40 Pass → 60+ Safety Buffer)
1. **Lock 32+ marks first (M1 + M2):** Master base conversions, complement subtraction, BCD add/sub, 4-var SOP/POS K-maps with don't cares, and NAND/NOR redraws.
2. **Add 22+ marks (M4 + M5):** Memorize Flip-Flop excitation tables, Master-Slave JK diagram, 3-bit Sync/Async counter design, Ring vs Johnson counters, IEEE 754 single-precision, and PLA diagram.
3. **Grab 10+ insurance marks (M3):** Memorize Full Adder (2 HAs + NAND), BCD Adder block diagram (`+0110` rule), 8×1/4×1 MUX realization, and Parity Generator/Checker.
4. **Exam-Hall Rule:** Always choose the **K-map / Universal Gate** option over Quine-McCluskey in M2, and choose **Counter / Flip-Flop** questions carefully by verifying excitation transitions before drawing gates.

---

## Step 2: Module 1 — High-Frequency PYQ Answer Bank (Priority #1)

### 1. Number Base Conversions (Integer + Fractional)
**Frequency:** **6/6 papers** — Dec 2020 (Q1, Q11a), Dec 2021 (Q1, Q11a), Dec 2022 (Q1, Q11a), Dec 2023 (Q1, Q12b), Nov 2024 (Q2, Q12a), May 2025 (Q12b)

#### Exam-Ready Answer
- **Decimal → Base $r$:**
  - **Integer part:** Repeatedly divide by $r$; read remainders **bottom-to-top**.
  - **Fractional part:** Repeatedly multiply by $r$; take integer parts **top-to-bottom** (stop when fraction = 0 or after 4–5 digits).
- **Binary ↔ Octal / Hex Shortcut:**
  - **Octal:** Group binary digits in **3s** outward from the binary point (`101 101 . 101`).
  - **Hexadecimal:** Group binary digits in **4s** outward from the binary point (`1011 0101 . 1010`).
  - **Hex ↔ Octal:** Convert **Hex → 4-bit Binary → 3-bit Octal** (never go via decimal!).

**Worked Example A — Convert $(89.625)_{10}$ to Binary, Octal, and Hex (May 2025 Q12b):**
- Integer $89_{10}$: $89 \div 2 = 44\text{ R}1$, $44\div 2=22\text{ R}0$, $22\div 2=11\text{ R}0$, $11\div 2=5\text{ R}1$, $5\div 2=2\text{ R}1$, $2\div 2=1\text{ R}0$, $1\div 2=0\text{ R}1 \implies (1011001)_2$.
- Fraction $0.625$: $0.625\times 2 = \mathbf{1}.25$, $0.25\times 2 = \mathbf{0}.50$, $0.50\times 2 = \mathbf{1}.00 \implies (.101)_2$.
- **Binary:** $(1011001.101)_2$
- **Octal** (group in 3s: `001 011 001 . 101`): $(131.5)_8$
- **Hex** (group in 4s: `0101 1001 . 1010`): $(59.\text{A})_{16}$

**Worked Example B — Convert $(250.5)_{10}$ to Base 7 and Base 8 (Dec 2023 Q1):**
- **Base 7:** $250 \div 7 = 35\text{ R}5$, $35 \div 7 = 5\text{ R}0$, $5 \div 7 = 0\text{ R}5 \implies 505$. Fraction: $0.5 \times 7 = \mathbf{3}.5$, $0.5 \times 7 = \mathbf{3}.5 \dots \implies (505.333\dots)_7$.
- **Base 8:** $250 \div 8 = 31\text{ R}2$, $31 \div 8 = 3\text{ R}7$, $3 \div 8 = 0\text{ R}3 \implies 372$. Fraction: $0.5 \times 8 = \mathbf{4}.0 \implies (372.4)_8$.

- **Grader Keywords:** **Radix / Base $r$**, **Repeated division** (bottom-to-top), **Repeated multiplication** (top-to-bottom), **3-bit / 4-bit grouping**.
- **Memory Hook:** *"Divide Integer Upwards, Multiply Fraction Downwards; Octal = 3 bits, Hex = 4 bits."*

---

### 2. Negative Number Representations & Complement Subtraction ($r$'s and $(r-1)$'s)
**Frequency:** **6/6 papers** — Dec 2020 (Q2, Q12), Dec 2021 (Q2, Q11b, Q12b), Dec 2022 (Q2, Q12a), Dec 2023 (Q11b, Q12a), Nov 2024 (Q1, Q12a), May 2025 (Q1, Q2b, Q11a, Q12)

#### Exam-Ready Answer
- **3 Signed Binary Schemes (for $n$ bits, e.g., 8 bits):**
  1. **Sign-Magnitude:** MSB = sign (`0` for `+`, `1` for `-`), remaining $n-1$ bits = magnitude. Two zeros (`+0`, `-0`).
  2. **1's Complement:** Positive = normal binary; Negative = flip all bits (`0↔1`). Two zeros (`00000000`, `11111111`).
  3. **2's Complement:** `1's complement + 1` (or keep bits up to first `1` from right, flip all bits to the left). Unique zero; range $-2^{n-1}$ to $+(2^{n-1}-1)$.

**Worked Example A — Represent $+100$ and $-100$ in 8-bit SM, 1's, 2's (Nov 2024 Q1):**
- $+100 = (01100100)_2$ in **all three** forms (MSB = `0`).
- **$-100$ Sign-Magnitude:** `11100100` (flip sign bit only)
- **$-100$ 1's Complement:** `10011011` (invert all bits of `+100`)
- **$-100$ 2's Complement:** `10011100` (`10011011 + 1`)

- **Universal Subtraction Algorithm for $M - N$ (same number of $n$ digits in base $r$):**
  1. Pad $M$ and $N$ with leading zeros to equal length $n$.
  2. **Using $r$'s Complement:** Compute $S = M + (r^n - N)$.
     - **End-Carry = 1:** Discard carry; result is **positive** $+S$.
     - **End-Carry = 0:** Result is **negative**: take $-(r\text{'s complement of } S)$.
  3. **Using $(r-1)$'s Complement:** Compute $S = M + (r^n - 1 - N)$.
     - **End-Carry = 1:** **End-Around Carry (EAC)** — add `1` to LSB of $S$; result is $+$.
     - **End-Carry = 0:** Result is **negative**: take $-((r-1)\text{'s complement of } S)$.

**Worked Example B — $(614)_8 - (10000)_8$ using 8's and 7's complement (May 2025 Q1):**
- Pad to 5 octal digits: $M = 00614_8$, $N = 10000_8$.
- **8's Complement of $N$:** $(77777 - 10000) + 1 = 67777 + 1 = 70000_8$.
  - Add: $00614_8 + 70000_8 = 70614_8$ (**No end carry!**).
  - Answer is negative: $-(8\text{'s comp of } 70614_8) = -((77777 - 70614) + 1) = -(07163 + 1) = \mathbf{-(7164)_8}$.
- **7's Complement of $N$:** $77777 - 10000 = 67777_8$.
  - Add: $00614_8 + 67777_8 = 70613_8$ (**No end carry!**).
  - Answer is negative: $-(7\text{'s comp of } 70613_8) = -(77777 - 70613) = \mathbf{-(7164)_8}$.

**Worked Example C — $(+12) - (+50)$ in 8-bit 2's complement (Dec 2023 Q12a):**
- $+12 = 00001100_2$; $+50 = 00110010_2 \implies -50 = 11001110_2$.
- Add: $00001100 + 11001110 = 11011010_2$ (MSB = `1`, negative).
- Magnitude = 2's comp of $11011010 = 00100110_2 = 38 \implies \mathbf{-38}$.

- **Grader Keywords:** **End-around carry (EAC)**, **Discard carry**, **Sign bit**, **Overflow**, **$r$'s complement = $(r-1)$'s complement + 1**.
- **Memory Hook:** *"Carry = Positive (Discard in $r$'s, Add-1 in $(r-1)$'s); No Carry = Negative & Re-complement."*

---

### 3. BCD, Octal & Hexadecimal Arithmetic
**Frequency:** **6/6 papers** — Dec 2020 (Q11b), Dec 2021 (Q12), Dec 2022 (Q11b, Q12b), Dec 2023 (Q11), Nov 2024 (Q11a,c), May 2025 (Q1, Q11b, Q12b)

#### Exam-Ready Answer
- **8421 BCD Addition Rule:**
  1. Add each 4-bit BCD digit column using binary addition (including carry-in).
  2. If the 4-bit sum is **$> 9$ (`1010`–`1111`)** OR produces a **carry-out ($C_4 = 1$)**, it is an invalid BCD digit: **add `0110` (`+6`)** to that digit and propagate the carry to the next higher digit.
- **BCD Subtraction ($M - N$):** Convert $N$ to **9's or 10's complement** (digit-wise `9 - d`, plus `1` for 10's comp) and add in BCD using the `+6` correction rule.
- **Octal / Hex Addition & Subtraction:**
  - Octal carry/borrow weight = **8** (if column sum $\ge 8$, write $\text{sum}-8$ and carry `1`).
  - Hex carry/borrow weight = **16** (if column sum $\ge 16$, write $\text{sum}-16$ and carry `1`; borrow adds `16`).

**Worked Example A — BCD Addition: $528 + 374$ (Dec 2022 Q11b):**
```
  528 ->   0101   0010   1000
+ 374 ->   0011   0111   0100
-----------------------------
  Bin Sum: 1000   1001   1100   (Units = 12 > 9 -> invalid! Add 0110)
  +6 fix:              + 0110
           ----   ----   ----
           1000   1010   0010   (Carry 1 makes Tens = 10 > 9 -> add 0110)
  +6 fix:       + 0110
           ----   ----   ----
  Result:  1001   0000   0010   = 902 (BCD)
```

**Worked Example B — Octal & Hex Addition: $(763)_8 + (456)_8$ and $(\text{B2A})_{16} + (5\text{C7})_{16}$ (Dec 2022 Q12b):**
- **Octal:** $3+6 = 9 = 8+1$ (write `1`, carry `1`); $1+6+5 = 12 = 8+4$ (write `4`, carry `1`); $1+7+4 = 12 = 8+4 \implies \mathbf{(1441)_8}$.
- **Hex:** $\text{A}+7 = 10+7 = 17 = 16+1$ (write `1`, carry `1`); $1+2+\text{C} = 1+2+12 = 15 = \text{F}$ (carry `0`); $\text{B}+5 = 11+5 = 16 = 16+0 \implies \mathbf{(10\text{F1})_{16}}$.

- **Grader Keywords:** **Invalid BCD (`1010`–`1111`)**, **Add `0110` (`+6`) correction**, **10's complement**, **Base-8 / Base-16 carry**.
- **Memory Hook:** *"BCD skips 6 states (`10`–`15`), so anytime a nibble hits `> 9` or overflows, add `6` (`0110`) to jump back into BCD."*

---

### 4. Binary Codes (BCD, Excess-3, 2421, Gray/Reflected, ASCII/EBCDIC)
**Frequency:** **4/6 papers** — Dec 2021 (Q11a), Dec 2023 (Q2, Q12b), Nov 2024 (Q11b, Q12b,c), May 2025 (Q2a)

#### Exam-Ready Answer
| Code | Type | Key Property / Conversion Rule |
| :--- | :--- | :--- |
| **8421 (BCD)** | Weighted | Each decimal digit → 4-bit binary (`0`–`9`). |
| **2421** | Weighted, **Self-complementing** | Bit weights `2-4-2-1`; 9's complement obtained by inverting bits (`0`–`4` use `0000`–`0100`; `5`–`9` use `1011`–`1111`). |
| **Excess-3** | Non-weighted, **Self-complementing** | `BCD digit + 3 (0011)`. Inverting all 4 bits gives its 9's complement. |
| **Gray (Reflected)** | Non-weighted, Unit-distance | Successive numbers differ in **only 1 bit** (reduces switching error). Binary→Gray: $G_n = B_n$, $G_i = B_{i+1} \oplus B_i$. |
| **ASCII / EBCDIC** | Alphanumeric | **ASCII:** 7-bit (128 chars, standard PC/network). **EBCDIC:** 8-bit (256 chars, IBM mainframes). |

**Worked Example A — Represent `8623` in BCD, Excess-3, and 2421 (Dec 2023 Q2):**
- **BCD (8421):** `1000 0110 0010 0011`
- **Excess-3 (+3 each):** `1011 1001 0101 0110`
- **2421:** `1110 1100 0010 0011` (since $8=2+4+2+0$, $6=2+4+0+0$, $2=0+0+2+0$, $3=0+0+2+1$)

**Worked Example B — Reflected (Gray) Code for $(496)_{10}$ (May 2025 Q2a):**
- $(496)_{10} = (111110000)_2$.
- Keep MSB (`1`), then XOR adjacent bits: $1\oplus1=0,\ 1\oplus1=0,\ 1\oplus1=0,\ 1\oplus1=0,\ 1\oplus0=1,\ 0\oplus0=0,\ 0\oplus0=0,\ 0\oplus0=0 \implies \mathbf{100001000}$.

- **Grader Keywords:** **Weighted vs Non-weighted**, **Self-complementing (9's complement by bit inversion)**, **Unit-distance / Reflected code**, **7-bit ASCII / 8-bit EBCDIC**.
- **Memory Hook:** *"Ex-3 & 2421 are self-complementing twins; Gray changes 1 bit at a time via XOR-with-neighbor."*

---

### Step 3: Rapid-Fire Check (Module 1)
1. Convert $(101101.110)_2$ to octal and hexadecimal. *(3 marks)*
2. Subtract $(456)_8 - (612)_8$ using 8's complement method. *(3 marks)*
3. Represent decimal `59` in 8421 BCD, Excess-3, and 2421 code. *(3 marks)*

---

## Step 2: Module 2 — High-Frequency PYQ Answer Bank (Priority #2)

### 1. Karnaugh Map (K-Map) Simplification (SOP, POS & Don't Cares)
**Frequency:** **6/6 papers** — Dec 2020 (Q13), Dec 2021 (Q14a), Dec 2022 (Q13b, Q14a), Dec 2023 (Q13b), Nov 2024 (Q14b), May 2025 (Q4, Q13a)

#### Exam-Ready Answer
- **Golden K-Map Rules:**
  1. Label rows/columns in **Gray order**: `00, 01, 11, 10` (wrap-around edges are adjacent!).
  2. **SOP:** Group **`1`s** (with `X` don't cares if they make a larger power-of-2 group: `8, 4, 2, 1`). `0` → complemented variable ($A'$), `1` → uncomplemented ($A$).
  3. **POS:** Group **`0`s** (with `X` don't cares if helpful). `0` → uncomplemented ($A$), `1` → complemented ($A'$). (Remember: $\Pi M$ lists the **`0`s** directly!)
  4. Never include an `X`-only group.

**Worked Example A — Minimize $F_1(A,B,C,D) = \Sigma m(1,2,5,8,12,13,15) + d(3,9,10)$ in SOP and POS (May 2025 Q13a(i)):**
```
        CD
   AB  00  01  11  10
  +---+---+---+---+
00| 0 | 1 | X | 1 |   m0=0, m1=1, m3=X, m2=1
  +---+---+---+---+
01| 0 | 1 | 0 | 0 |   m4=0, m5=1, m7=0, m6=0
  +---+---+---+---+
11| 1 | 1 | 1 | 0 |   m12=1, m13=1, m15=1, m14=0
  +---+---+---+---+
10| 1 | X | 0 | X |   m8=1, m9=X, m11=0, m10=X
  +---+---+---+---+
```
- **Minimal SOP (group `1`s + useful `X`s):**
  - Quad `(m1, m5, m13, m9(X))` → **$C'D$**
  - Quad `(m12, m13, m8, m9(X))` → **$AC'$**
  - Pair `(m13, m15)` → **$ABD$**
  - Pair `(m2, m10(X))` → **$B'CD'$** *(or `(m2, m3(X))` → $A'B'C$)*
  - **SOP:** $F_1 = C'D + AC' + ABD + B'CD'$.
- **Minimal POS (group `0`s at `{0,4,6,7,11,14}` + useful `X`s):**
  - Pair `(m0, m4)` → $(A+C+D)$
  - Pair `(m6, m14)` → $(B'+C'+D)$
  - Pair `(m7, m3(X))` → $(A+C'+D')$
  - Pair `(m11, m3(X))` → $(B+C'+D')$
  - **POS:** $F_1 = (A+C+D)(B'+C'+D)(A+C'+D')(B+C'+D')$.

**Worked Example B — POS K-Map: $Y(A,B,C,D) = \Pi M(0,1,3,5,6,7,10,14,15)$ (Dec 2023 Q13b):**
- Place `0`s at `{0,1,3,5,6,7,10,14,15}`, `1`s elsewhere:
  - Quad `(m1, m3, m5, m7)` → $(A+D')$
  - Quad `(m6, m7, m14, m15)` → $(B'+C')$
  - Pair `(m0, m1)` → $(A+B+C)$
  - Pair `(m10, m14)` → $(A'+C'+D)$
  - **POS:** $Y = (A+D')(B'+C')(A+B+C)(A'+C'+D)$.

- **Grader Keywords:** **Gray-code adjacency**, **Prime Implicant**, **Essential Prime Implicant (EPI)**, **Don't care (`X`)**, **SOP (minterms)**, **POS (maxterms)**.
- **Memory Hook:** *"SOP = Group 1s (`0` is Barred); POS = Group 0s (`1` is Barred); Wrap edges like a donut."*

---

### 2. Universal Gates (NAND-only & NOR-only) & De Morgan's Laws
**Frequency:** **6/6 papers** — Dec 2020 (Q3, Q4), Dec 2021 (Q3, Q13b), Dec 2022 (Q13a,b, Q14a), Dec 2023 (Q3, Q13a, Q14b), Nov 2024 (Q3, Q4, Q13b), May 2025 (Q3, Q13b, Q14a)

#### Exam-Ready Answer
- **De Morgan's Theorems:**
  1. $(A + B)' = A' \cdot B'$ (NOR = bubbled-input AND)
  2. $(A \cdot B)' = A' + B'$ (NAND = bubbled-input OR)
- **Fast Conversion Rule:**
  - **SOP → NAND-only:** Draw 2-level **AND → OR** circuit, replace **every gate** with a **NAND** gate (invert single literals if needed using tied-input NAND).
  - **POS → NOR-only:** Draw 2-level **OR → AND** circuit, replace **every gate** with a **NOR** gate.
- **Basic Gates using NAND / NOR:**
  - `NOT(A)`: tie both inputs together (`NAND(A,A)` or `NOR(A,A)`).
  - `AND(A,B)` using NOR: `NOR(NOR(A,A), NOR(B,B))` (3 NORs).

**Worked Example A — XOR using 4 NAND gates (Dec 2020 Q4):**
$A \oplus B = A(AB)' + B(AB)' = \big( (A \cdot (AB)')' \cdot (B \cdot (AB)')' \big)'$
```
  A ---+---[NAND1]---+---[NAND2]---+
       |             |             |---[NAND4]---> A XOR B
  B ---|---+         +---[NAND3]---+
       |   |             ^
       +---|-------------+
           +---(from A)
  Gate 1: G1 = (AB)'
  Gate 2: G2 = (A . G1)'
  Gate 3: G3 = (B . G1)'
  Gate 4: (G2 . G3)' = A'B + AB' = A XOR B
```

**Worked Example B — $F = X + YZ$ using (a) NOR only, (b) NAND only (Nov 2024 Q3):**
- **NAND only:** $F = (X' \cdot (YZ)')'$ → tie-input NAND for $X'$, NAND for $(YZ)'$, then final NAND. (3 NAND gates).
- **NOR only:** Write in POS: $F = (X+Y)(X+Z)$. Double-complement: $F = \big((X+Y)' + (X+Z)'\big)'$ → 2-level OR-AND replaced directly by **3 NOR gates**: `NOR(NOR(X,Y), NOR(X,Z))`.

- **Grader Keywords:** **Universal gate**, **De Morgan's equivalence**, **Bubble-pushing**, **Two-level SOP-to-NAND**, **Two-level POS-to-NOR**.
- **Memory Hook:** *"SOP loves NAND, POS loves NOR — draw 2 levels and swap every gate."*

---

### 3. Boolean Algebra Laws, Canonical Forms (SOP ↔ POS) & Proofs
**Frequency:** **6/6 papers** — Dec 2020 (Q13b, Q14b), Dec 2021 (Q4, Q13a), Dec 2022 (Q3, Q4, Q14b), Dec 2023 (Q3, Q4), Nov 2024 (Q13b, Q14a), May 2025 (Q3, Q14b)

#### Exam-Ready Answer
- **Top 5 Exam Laws:**
  1. **Idempotent:** $x + x = x$, $x \cdot x = x$
  2. **Absorption:** $x + xy = x$, $x(x+y) = x$
  3. **Distributive:** $x + yz = (x+y)(x+z)$ *(crucial for POS conversion!)*
  4. **Consensus:** $xy + x'z + yz = xy + x'z$
  5. **Unique Boolean Functions of $n$ variables:** $2^{2^n}$ (since truth table has $2^n$ rows, each output is `0` or `1`).
- **Canonical Forms Recipe:**
  - **Canonical SOP (Sum of Minterms):** Expand every product term by ANDing `(var + var')` for each missing variable.
  - **Canonical POS (Product of Maxterms):** First distribute into OR-terms, then OR `(var · var')` for missing variables — OR find SOP minterms and list all **missing indices** as $\Pi M$.

**Worked Example — Convert $F(A,B,C) = A + B'C$ to Canonical SOP and POS (Nov 2024 Q14a):**
- **Canonical SOP:**
  $F = A(B+B')(C+C') + (A+A')B'C$
  $= ABC + ABC' + AB'C + AB'C' + AB'C + A'B'C$
  $= A'B'C + AB'C' + AB'C + ABC' + ABC = \mathbf{\Sigma m(1, 4, 5, 6, 7)}$.
- **Canonical POS:** Missing minterms from $\{0..7\}$ are $\{0, 2, 3\}$:
  $F = \mathbf{\Pi M(0, 2, 3)} = (A+B+C)(A+B'+C)(A+B'+C')$.

- **Grader Keywords:** **Huntington's postulates**, **Standard/Canonical SOP ($\Sigma m$)**, **Canonical POS ($\Pi M$)**, **Complement relation ($\Sigma m$ vs missing $\Pi M$)**.
- **Memory Hook:** *"Minterms ($\Sigma m$) and Maxterms ($\Pi M$) are exact complements of the same 0..$2^n-1$ checklist."*

---

### 4. Quine-McCluskey (Tabulation Method) — *Know the Steps, Avoid if Optional*
**Frequency:** **4/6 papers** — Dec 2020 (Q14a), Dec 2021 (Q14b), Dec 2023 (Q14a), Nov 2024 (Q14b)

#### Exam-Ready Answer
- **4-Step Algorithm:**
  1. **Group minterms (+ don't cares)** by count of `1`s in binary (Group 0, Group 1, ...).
  2. **Compare adjacent groups:** Combine pairs differing in exactly **1 bit** (mark bit with `-`, tick $\checkmark$ both originals). Repeat until no more merges; unticked terms = **Prime Implicants (PIs)**.
  3. **Prime Implicant Chart:** Columns = **minterms only** (exclude don't cares!). Mark `X` under covered minterms.
  4. **Select Essential PIs** (columns with a single `X`), then pick minimal remaining PIs to cover any leftover columns.
- **Brief Check (`Dec 2023 Q14a`: $F(a,b,c,d) = \Sigma(1,3,4,5,9,10,11) + \Sigma d(6,8)$):**
  - PIs: $b'd(1,3,9,11)$, $a'c'd(1,5)$, $a'bd'(4,6)$, $a'bc'(4,5)$, $ab'(8,9,10,11)$.
  - Essential PIs: $b'd$ (only cover of $m_3$), $ab'$ (only cover of $m_{10}$). Remaining $m_4, m_5$ are both covered by $a'bc'$.
  - Minimal SOP: $F = \mathbf{b'd + ab' + a'bc'}$.

- **Grader Keywords:** **Prime Implicant (PI)**, **Essential Prime Implicant (EPI)**, **PI Chart**, **Don't cares excluded from PI chart**.
- **Memory Hook:** *"Group by 1s → Merge 1-bit diffs → Chart minterms ONLY → Pick lonely X columns."*

---

### Step 3: Rapid-Fire Check (Module 2)
1. Using Boolean postulates, prove $x(x+y) = x$ and simplify $(A+B)'(A'+B')'$. *(3 marks)*
2. Simplify $F(A,B,C,D) = \Sigma m(0,1,2,8,12,13,14) + d(3,5,10,15)$ using K-map and give NAND-only expression. *(6 marks)*
3. Convert $F(x,y,z) = (x+y)(y'+z)$ into canonical SOP ($\Sigma m$) and POS ($\Pi M$). *(4 marks)*

---

## Step 2: Module 4 — High-Frequency PYQ Answer Bank (Priority #3)

### 1. Flip-Flops (SR, JK, T, D) & Master-Slave JK (Race-Around Fix)
**Frequency:** **6/6 papers** — Dec 2020 (Q7, Q17a), Dec 2021 (Q7, Q8, Q18), Dec 2022 (Q7, Q17a), Dec 2023 (Q8, Q17b, Q18a), Nov 2024 (Q7, Q17a), May 2025 (Q7, Q8)

#### Exam-Ready Answer
**Master Reference Table (Memorize This!):**

| Flip-Flop | Characteristic Equation | Excitation Table ($Q_n \to Q_{n+1}$) |
| :--- | :--- | :--- |
| **SR** | $Q_{n+1} = S + R'Q_n$ (with $SR=0$) | `0→0`: `0 X`, `0→1`: `1 0`, `1→0`: `0 1`, `1→1`: `X 0` |
| **JK** | $Q_{n+1} = JQ_n' + K'Q_n$ | `0→0`: `0 X`, `0→1`: `1 X`, `1→0`: `X 1`, `1→1`: `X 0` |
| **D** | $Q_{n+1} = D$ | `0→0`: `0`, `0→1`: `1`, `1→0`: `0`, `1→1`: `1` ($D = Q_{n+1}$) |
| **T** | $Q_{n+1} = T \oplus Q_n = TQ_n' + T'Q_n$ | `0→0`: `0`, `0→1`: `1`, `1→0`: `1`, `1→1`: `0` ($T = Q_n \oplus Q_{n+1}$) |

- **Race-Around Condition (4/6 papers):**
  - Occurs in a **level-triggered JK flip-flop** when **$J = K = 1$** and the clock pulse width **$t_p > \Delta t$** (propagation delay). The output toggles uncontrollably (`0→1→0→1...`) within a single clock pulse, leaving the final state indeterminate.
  - **How Master-Slave JK eliminates it:** Two cascaded gated latches — **Master** (active on `CLK = 1`) and **Slave** (active on `CLK' = 1`, i.e., `CLK = 0`).
    1. When `CLK = 1`: Master responds to $J, K$; Slave is **isolated/locked** (`CLK' = 0`), so feedback from Slave $Q, Q'$ stays constant.
    2. When `CLK = 0`: Master locks; Slave copies Master's state once per clock cycle. Result: **at most one toggle per clock cycle**.
```
           +------------+       +-----------+
  J ------>|   Master   |--Qm-->|   Slave   |-----> Q
  K ------>|   JK FF    |--Qm'->|   SR FF   |-----> Q'
           +-----+------+       +-----+-----+
                 |                    |
  CLK -----------+---->[ NOT ]--------+
```

**Worked Example — Convert SR Flip-Flop to T Flip-Flop (Dec 2023 Q8):**
- Write truth table for desired **T** input + $Q_n \to Q_{n+1}$, then fill required **SR** inputs from SR excitation table:
  - $T=0, Q_n=0 \to Q_{n+1}=0 \implies S=0, R=X$
  - $T=0, Q_n=1 \to Q_{n+1}=1 \implies S=X, R=0$
  - $T=1, Q_n=0 \to Q_{n+1}=1 \implies S=1, R=0$
  - $T=1, Q_n=1 \to Q_{n+1}=0 \implies S=0, R=1$
- K-map gives: **$S = T \cdot Q_n'$**, **$R = T \cdot Q_n$**. (Connect AND gates from $T, Q'$ to $S$ and $T, Q$ to $R$).

- **Grader Keywords:** **Characteristic equation**, **Excitation table**, **Race-around condition ($J=K=1, t_p > \Delta t$)**, **Master-Slave isolation**, **Edge triggering**.
- **Memory Hook:** *"JK excitation = `0X, 1X, X1, X0` (mirror symmetry!); Master-Slave splits the clock so feedback never chases its own tail."*

---

### 2. Asynchronous (Ripple) Counters — Binary & BCD (Decade)
**Frequency:** **6/6 papers** — Dec 2020 (Q18a), Dec 2021 (Q17), Dec 2022 (Q8, Q18a), Dec 2023 (Q7, Q18b), Nov 2024 (Q8, Q18a), May 2025 (Q17b, Q18)

#### Exam-Ready Answer
- **Sync vs Async Quick Comparison:**
  - **Asynchronous (Ripple):** Only LSB flip-flop gets external `CLK`; others clocked by previous FF's output. Simple hardware, **high propagation delay (ripple)**, frequency limited.
  - **Synchronous:** **All FFs share the same `CLK`**. Faster, no cumulative delay, requires combinational excitation logic.
- **Ripple Up/Down Wiring Rule (Negative-Edge Triggered FFs, $J=K=1$ or $T=1$):**
  - **UP Counter:** Connect **$Q$** of previous stage to **`CLK`** of next stage.
  - **DOWN Counter:** Connect **$Q'$** of previous stage to **`CLK`** of next stage (or $Q$ to positive-edge `CLK`).
- **Asynchronous BCD / Decade (Mod-10) Counter using JK FFs (Dec 2020 Q18a, Dec 2021 Q17b, May 2025 Q18):**
  - Needs 4 FFs ($Q_3 Q_2 Q_1 Q_0$, where $Q_3$ is MSB). Counts `0000` (`0`) to `1001` (`9`).
  - On reaching **`1010` (`10`)** ($Q_3 = 1, Q_1 = 1$), a **2-input NAND gate** $(Q_3 \cdot Q_1)'$ drives active-low **`CLR'`** of all 4 FFs, resetting immediately to `0000`.
```
        '1'              '1'              '1'              '1'
       --+--            --+--            --+--            --+--
       | J |            | J |            | J |            | J |
  CLK >|   |---Q0------>|   |---Q1------>|   |---Q2------>|   |---Q3
       | K |            | K |            | K |            | K |
       --+--            --+--            --+--            --+--
         | CLR'           | CLR'           | CLR'           | CLR'
         +----------------+----------------+----------------+---< NAND(Q3, Q1)
```
  - **State Sequence:** `0000 → 0001 → ... → 1001 → (1010 transient) → 0000`. (For Mod-5 counter in Dec 2023 Q18b, use 3 FFs and reset on `101` via `NAND(Q2, Q0)`).

- **Grader Keywords:** **Negative-edge triggered**, **Cumulative propagation delay**, **Asynchronous active-low `CLR'`** / **Reset logic**, **Mod-10 / Decade (`1010` reset)**.
- **Memory Hook:** *"UP = Clock from $Q$; DOWN = Clock from $Q'$; Mod-$N$ = NAND the `1`-bits of number $N$ into `CLR'`."*

---

### 3. Synchronous Counter Design (Up/Down & Custom Sequence)
**Frequency:** **5/6 papers** — Dec 2020 (Q17b, Q18b), Dec 2022 (Q18b), Dec 2023 (Q17a), Nov 2024 (Q18b), May 2025 (Q17a)

#### Exam-Ready Answer
- **Universal 5-Step Design Template:**
  1. Determine FF count $n$ ($2^n \ge \text{states}$) and choose FF type (usually **T** or **JK**).
  2. Draw **State Diagram** & **State Excitation Table** (Present State → Next State → FF Inputs).
  3. Put unused states as **Don't Cares (`X`)** in K-maps.
  4. Simplify K-maps for each FF input ($T_A, T_B, T_C\dots$).
  5. Draw logic diagram with **common `CLK`**.

**Worked Example — Synchronous Counter for `0 → 1 → 3 → 7 → 6 → 4 → 0` using T FFs (Dec 2023 Q17a):**
- 3 FFs ($A, B, C$ where $A$ = MSB). Unused states `2 (010)` and `5 (101)` = `X`.

| Present ($A B C$) | Next ($A^+ B^+ C^+$) | $T_A = A \oplus A^+$ | $T_B = B \oplus B^+$ | $T_C = C \oplus C^+$ |
| :---: | :---: | :---: | :---: | :---: |
| `0 0 0` (0) | `0 0 1` (1) | `0` | `0` | `1` |
| `0 0 1` (1) | `0 1 1` (3) | `0` | `1` | `0` |
| `0 1 1` (3) | `1 1 1` (7) | `1` | `0` | `0` |
| `1 1 1` (7) | `1 1 0` (6) | `0` | `0` | `1` |
| `1 1 0` (6) | `1 0 0` (4) | `0` | `1` | `0` |
| `1 0 0` (4) | `0 0 0` (0) | `1` | `0` | `0` |

- **K-Map Minimization (with $m_2, m_5 = X$):**
  - $T_A = \Sigma m(3,4) + d(2,5) = \mathbf{A'B + AB' = A \oplus B}$
  - $T_B = \Sigma m(1,6) + d(2,5) = \mathbf{B'C + BC' = B \oplus C}$
  - $T_C = \Sigma m(0,7) + d(2,5) = \mathbf{A'C' + AC = (A \oplus C)'}$
- **3-bit Synchronous Up-Down Counter Shortcut (Mode $M=0$ Up, $M=1$ Down, using T FFs):**
  - $T_0 = 1$, $T_1 = M'Q_0 + MQ_0'$, $T_2 = M'Q_1Q_0 + MQ_1'Q_0'$.

- **Grader Keywords:** **Common clock**, **State transition table**, **Excitation table**, **Unused states as Don't cares (`X`)**.
- **Memory Hook:** *"Present → Next → Excitation → K-map (unused=`X`) → Common Clock."*

---

### Step 3: Rapid-Fire Check (Module 4)
1. Explain race-around condition in JK flip-flop and state two ways to eliminate it. *(3 marks)*
2. Derive the characteristic equation and excitation table of a JK flip-flop. *(4 marks)*
3. Design a 3-bit synchronous UP counter using T flip-flops (excitation table + simplified equations). *(6 marks)*

---

## Step 2: Module 5 — High-Frequency PYQ Answer Bank (Priority #4)

### 1. Ring Counter, Johnson Counter & Shift Registers
**Frequency:** **6/6 papers** — Dec 2020 (Q9, Q19), Dec 2021 (Q19), Dec 2022 (Q9, Q20a), Dec 2023 (Q10, Q19b, Q20a), Nov 2024 (Q10, Q20a), May 2025 (Q20a)

#### Exam-Ready Answer
| Feature | Ring Counter ($n$-bit) | Johnson (Twisted Ring) Counter ($n$-bit) |
| :--- | :--- | :--- |
| **Feedback Connection** | Last **$Q$** → First **$D$** ($D_0 = Q_{n-1}$) | Last **$Q'$** → First **$D$** ($D_0 = Q'_{n-1}$) |
| **Modulus (Valid States)** | **$n$** states | **$2n$** states |
| **4-bit Sequence** | `1000 → 0100 → 0010 → 0001 → 1000` | `0000 → 1000 → 1100 → 1110 → 1111 → 0111 → 0011 → 0001 → 0000` |
| **8-bit Modulus (Dec 23 Q10)** | **8** (vs Sync binary = $2^8 = 256$) | **16** |
| **Decoding Logic** | None needed (1-hot output) | Needs $2n$ two-input AND gates |

```
  Johnson Counter (4-bit):
       +---------------------------------------+ (Q3' feedback!)
       v                                       |
    [ D0  Q0 ]--->[ D1  Q1 ]--->[ D2  Q2 ]--->[ D3  Q3' ]
       ^             ^             ^             ^
  CLK -+-------------+-------------+-------------+
```
- **4-Bit Bidirectional Shift Register with Parallel Load (Universal Shift Register) (3/6 papers):**
  - Uses 4 D flip-flops, each fed by a **4×1 MUX** controlled by mode pins $(S_1, S_0)$:
    - `00`: **Hold** (no change, $Q_i \to D_i$)
    - `01`: **Shift Right** ($Q_{i-1} \to D_i$, serial right input to $D_0$)
    - `10`: **Shift Left** ($Q_{i+1} \to D_i$, serial left input to $D_3$)
    - `11`: **Parallel Load** ($I_i \to D_i$)
- **4 Shift Register Modes:** **SISO** (delay line), **SIPO** (serial-to-parallel converter), **PISO** (parallel-to-serial), **PIPO** (storage register).

- **Grader Keywords:** **Circular feedback ($Q_{n-1} \to D_0$)**, **Twisted feedback ($Q'_{n-1} \to D_0$)**, **Mod-$n$ vs Mod-$2n$**, **4×1 MUX per stage**, **Mode select $(S_1, S_0)$**.
- **Memory Hook:** *"Ring loops $Q$ ($n$ states); Johnson twists $Q'$ ($2n$ states); Universal Shift = 4×1 MUX (`00` Hold, `01` Right, `10` Left, `11` Load)."*

---

### 2. Programmable Logic Devices (PLA & ROM)
**Frequency:** **6/6 papers** — Dec 2020 (Q10), Dec 2021 (Q10, Q20b), Dec 2022 (Q10, Q19a), Dec 2023 (Q20b), Nov 2024 (Q20b), May 2025 (Q10)

#### Exam-Ready Answer
- **ROM vs PLA (Dec 2020 Q10):**
  - **ROM:** **Fixed AND** array (full $n$-to-$2^n$ decoder generating all minterms) + **Programmable OR** array. Best when **most minterms are used** (e.g., lookup tables, code converters).
  - **PLA:** **Programmable AND** array + **Programmable OR** array. Best when functions have **many don't cares or few shared product terms** (avoids wasting decoder gates).
```
  Inputs ---> [ Programmable AND Array ] ---> Product Terms ---> [ Programmable OR Array ] ---> Outputs
```

**Worked Example — Minimized PLA for $F_1(A,B,C,D) = \Sigma m(2,4,5,6,7,10,14,15)$ and $F_2(A,B,C,D) = \Sigma m(4,5,9,11,15)$ (May 2025 Q10):**
1. Minimize via K-map looking for **shared product terms**:
   - $F_1$: $CD'$ covers `{2,6,10,14}`, $BC$ covers `{6,7,14,15}`, and remaining `{4,5}` can use **$A'BC'$** (instead of $A'B$, so it is **shared** with $F_2$!).
   - $F_2$: **$A'BC'$** `{4,5}` + $AB'D$ `{9,11}` + $ACD$ `{11,15}`.
2. **Total Unique Product Terms = 5:** $P_1 = CD'$, $P_2 = BC$, $P_3 = A'BC'$, $P_4 = AB'D$, $P_5 = ACD$.
3. **PLA Program Table:**

| Product Term | Inputs ($A, B, C, D$) | Outputs ($F_1, F_2$) |
| :--- | :---: | :---: |
| $P_1 = CD'$ | `- - 1 0` | `1 -` |
| $P_2 = BC$ | `- 1 1 -` | `1 -` |
| $P_3 = A'BC'$ | `0 1 0 -` | `1 1` *(shared!)* |
| $P_4 = AB'D$ | `1 0 - 1` | `- 1` |
| $P_5 = ACD$ | `1 - 1 1` | `- 1` |

- **ROM Code Converter (Dec 2023 Q20b):** BCD to Excess-3 needs **4 inputs** ($2^4 = 16$ words) and **4 outputs** → **`16 × 4` ROM** (store $0011$ at addr `0` up to $1100$ at addr `9`).

- **Grader Keywords:** **Fixed AND / Programmable OR (ROM)**, **Programmable AND / Programmable OR (PLA)**, **Shared product terms**, **PLA programming table (`1`, `0`, `-`)**.
- **Memory Hook:** *"ROM = Fixed AND (all minterms); PLA = Both Programmable (share product terms to shrink size)."*

---

### 3. IEEE 754 Floating-Point Format & Addition/Subtraction Flowchart
**Frequency:** **5/6 papers** — Dec 2020 (Q20a), Dec 2022 (Q20b), Dec 2023 (Q9), Nov 2024 (Q9, Q19a), May 2025 (Q9, Q19, Q20b)

#### Exam-Ready Answer
- **IEEE 754 Formats:** Value $= (-1)^S \times (1.M)_2 \times 2^{(E - \text{Bias})}$
  - **Single Precision (32-bit):** `1` Sign bit ($S$) + `8` Exponent bits ($E$, **Bias = 127**) + `23` Mantissa bits ($M$).
  - **Double Precision (64-bit):** `1` Sign bit ($S$) + `11` Exponent bits ($E$, **Bias = 1023**) + `52` Mantissa bits ($M$).

**Worked Example A — Represent $-6.25$ in Single & Double Precision (May 2025 Q9):**
- Sign: negative $\implies S = 1$.
- Binary: $6.25_{10} = 110.01_2 = 1.1001_2 \times 2^2 \implies$ true exponent $e = 2$, mantissa fraction $= 100100\dots0$.
- **Single Precision:** $E = 2 + 127 = 129 = 10000001_2$.
  `1 | 10000001 | 10010000000000000000000`
- **Double Precision:** $E = 2 + 1023 = 1025 = 10000000001_2$.
  `1 | 10000000001 | 100100000...(total 52 bits)`

**Worked Example B — Decode `(1 10000011 11101100000000000000000)_2` (May 2025 Q20b):**
- $S = 1$ (negative); $E = 10000011_2 = 131 \implies e = 131 - 127 = 4$.
- $1.M = 1.111011_2 \implies \text{Value} = -1.111011_2 \times 2^4 = -11110.11_2 = -(30 + 0.5 + 0.25) = \mathbf{-30.75}$.

- **Floating-Point Addition/Subtraction Algorithm (5 Steps):**
  1. **Check for zeros:** If either operand is `0`, return the other (or negated other for subtraction).
  2. **Align exponents:** Compare exponents ($e_1, e_2$); shift the mantissa of the **smaller exponent right** while incrementing its exponent until $e_1 = e_2$.
  3. **Add/Subtract mantissas** (using signed-magnitude rules).
  4. **Check for zero result:** If mantissa sum = `0`, set result to `0`.
  5. **Normalize:**
     - If mantissa overflows (`1x.xx`), **shift right 1** and **increment exponent**.
     - If leading zeros (`0.01x`), **shift left** and **decrement exponent** until MSB = `1`.

- **Grader Keywords:** **Sign-Exponent-Mantissa**, **Bias 127 / 1023**, **Implicit leading `1`**, **Exponent alignment**, **Post-normalization**.
- **Memory Hook:** *"Sign (1) + Biased Exp (8/11) + Mantissa (23/52); Flow = Zero-check → Align → Add/Sub → Normalize."*

---

### 4. Signed-Magnitude & 2's Complement Addition/Subtraction Algorithms
**Frequency:** **5/6 papers** — Dec 2020 (Q20b), Dec 2021 (Q9, Q20a), Dec 2022 (Q19b), Dec 2023 (Q19a), Nov 2024 (Q19a)

#### Exam-Ready Answer
- **Signed-Magnitude Addition/Subtraction ($A \pm B$, signs $A_s, B_s$, magnitudes $A, B$):**
  1. **Add signs identical** (`A + B` with $A_s = B_s$) OR **Subtract signs opposite** (`A - B` with $A_s \ne B_s$):
     - Add magnitudes: $EA \leftarrow A + B$ (where $E$ = carry/overflow bit, $A_s$ unchanged).
  2. **Add signs opposite** (`A + B` with $A_s \ne B_s$) OR **Subtract signs identical** (`A - B` with $A_s = B_s$):
     - Compute $EA \leftarrow A + \overline{B} + 1$ (2's comp subtraction).
     - If **$E = 1$** ($A \ge B$): Result = $A$, sign = $A_s$ (if $A=0$, force $A_s=0$).
     - If **$E = 0$** ($A < B$): Complement $A \leftarrow \overline{A} + 1$, flip sign $A_s \leftarrow \overline{A_s}$.
- **Why 2's Complement is Preferred (Dec 2022 Q19b):**
  - Single representation for zero (`0000...0`), sign bit participates directly in addition, **no sign-comparison hardware needed**, and subtraction uses the same adder ($A + \overline{B} + 1$).

- **Grader Keywords:** **$A_s \oplus B_s$ sign comparison**, **Carry/Borrow $E$**, **2's complement adder-subtractor**, **Unique zero**.
- **Memory Hook:** *"Same-op signs = Add magnitudes ($E$ is overflow); Diff-op signs = 2's comp subtract ($E=1$ keeps $A_s$, $E=0$ flips $A$ and $A_s$)."*

---

### Step 3: Rapid-Fire Check (Module 5)
1. Find the modulus of a 6-bit Ring counter and a 6-bit Johnson counter, and state how their feedback differs. *(3 marks)*
2. Convert $(17.5)_{10}$ to 32-bit IEEE 754 single-precision floating-point format. *(3 marks)*
3. Implement $Y_1 = AB' + AC$ and $Y_2 = BC + AC$ using a minimized PLA table. *(4 marks)*

---

## Step 2: Module 3 — High-Frequency PYQ Answer Bank (Priority #5)

### 1. Adders, Subtractors & 4-bit BCD Adder
**Frequency:** **6/6 papers** — Dec 2020 (Q5, Q15a, Q16a), Dec 2021 (Q6, Q15), Dec 2022 (Q15, Q16a), Dec 2023 (Q5, Q15b, Q16a), Nov 2024 (Q16a), May 2025 (Q5, Q15a, Q16b)

#### Exam-Ready Answer
- **Half Adder:** $S = A \oplus B$, $C = AB$.
- **Full Adder:** $S = A \oplus B \oplus C_{in}$, $C_{out} = AB + C_{in}(A \oplus B)$ (can be built from **2 Half Adders + 1 OR gate**, or **9 NAND gates**).
- **Full Subtractor:** $D = A \oplus B \oplus B_{in}$, $B_{out} = A'B + B_{in}(A \oplus B)'$.
- **4-bit Parallel Adder/Subtractor (Dec 2021 Q15a):** 4 Full Adders with XOR gates on $B_i$ controlled by mode $M$ (`M=0`: Add $A+B$; `M=1`: Subtract via $A + \overline{B} + 1$ with $C_0 = M$).
- **4-bit BCD Adder (4/6 papers — Dec 20, Dec 22, Dec 23, May 25):**
  1. Top **4-bit binary adder** adds $A + B + C_{in}$ to give binary sum $(K, Z_8, Z_4, Z_2, Z_1)$.
  2. **Correction Logic** detects sum $> 9$: **$C_{out} = K + Z_8 Z_4 + Z_8 Z_2$**.
  3. Bottom **4-bit binary adder** adds **`0110`** when $C_{out} = 1$ (feeds $C_{out}$ to middle 2 bits `[0, C_out, C_out, 0]`) and **`0000`** when $C_{out} = 0$.
```
    A[3:0]    B[3:0]
       \      /
   +---[ 4-bit Binary Adder 1 ]<--- Cin
   |       |  |  |  |
   K      Z8 Z4 Z2 Z1
   |       |__|__|          Correction: Cout = K + Z8.Z4 + Z8.Z2
   +---->[ Logic ]-----> Cout (to next BCD stage)
             |
        [0, Cout, Cout, 0]  (= 0110 if Cout=1, else 0000)
             |     Z[3:0]
             \      /
        [ 4-bit Binary Adder 2 ] ---> BCD Sum S[3:0]
```
- **Carry Look-Ahead (CLA) Adder (2/6 papers):** Eliminates ripple delay using **Propagate** $P_i = A_i \oplus B_i$ and **Generate** $G_i = A_i B_i$:
  - $C_1 = G_0 + P_0 C_0$, $C_2 = G_1 + P_1 G_0 + P_1 P_0 C_0$, $C_3 = G_2 + P_2 G_1 + P_2 P_1 G_0 + P_2 P_1 P_0 C_0$.

- **Grader Keywords:** **2 Half Adders + OR**, **Correction condition $K + Z_8 Z_4 + Z_8 Z_2$**, **Add `0110`**, **Propagate ($P_i$) & Generate ($G_i$)**.
- **Memory Hook:** *"BCD Adder = Binary Adder + `>9` Detector ($K + Z_8Z_4 + Z_8Z_2$) + Second Adder adding `0110`."*

---

### 2. Multiplexers (MUX) & Decoders Function Realization
**Frequency:** **6/6 papers** — Dec 2020 (Q6), Dec 2021 (Q5, Q16b), Dec 2022 (Q6, Q16a), Dec 2023 (Q5, Q16b), Nov 2024 (Q15a), May 2025 (Q6)

#### Exam-Ready Answer
- **Decoder vs Demux (Dec 2021 Q5):** Decoder has $n$ inputs → $2^n$ outputs (activates one line matching binary code); Demux has **1 data input** routed to $2^n$ outputs via $n$ select lines (decoder + `Enable` pin = Demux).
- **$2^n \times 1$ MUX Implementation Recipe (for $(n+1)$-variable function):**
  1. Connect the first $n$ variables ($A, B, \dots$) to the **select lines**.
  2. Pair minterms $(2i, 2i+1)$ for each data input $I_i$:
     - Neither present → **`0`**; Both present → **`1`**; Only even ($2i$) → **`D'`**; Only odd ($2i+1$) → **`D`**.

**Worked Example A — $F(A,B,C,D) = \Sigma m(0,1,3,4,8,9,15)$ using $8\times 1$ MUX (Dec 2023 Q16b):**
- Select lines: $S_2 S_1 S_0 = A, B, C$. Data variable = $D$.
  - $I_0 (0,1)$: both in $F \implies \mathbf{1}$
  - $I_1 (2,3)$: only $3 \implies \mathbf{D}$
  - $I_2 (4,5)$: only $4 \implies \mathbf{D'}$
  - $I_3 (6,7)$: neither $\implies \mathbf{0}$
  - $I_4 (8,9)$: both $\implies \mathbf{1}$
  - $I_5 (10,11)$: neither $\implies \mathbf{0}$
  - $I_6 (12,13)$: neither $\implies \mathbf{0}$
  - $I_7 (14,15)$: only $15 \implies \mathbf{D}$

**Worked Example B — $F(A,B,C) = \Sigma m(1,3,5,6)$ using $4\times 1$ MUX (May 2025 Q6):**
- Select lines $A, B$; data variable $C$: $I_0(0,1)=\mathbf{C}$, $I_1(2,3)=\mathbf{C}$, $I_2(4,5)=\mathbf{C}$, $I_3(6,7)=\mathbf{C'}$.

- **Full Adder using 3×8 Decoder (Dec 2022 Q16a):** OR outputs `(1,2,4,7)` for **Sum $S$**, and OR outputs `(3,5,6,7)` for **Carry $C_{out}$**.

- **Grader Keywords:** **Select lines ($S_n$)**, **Data inputs (`0, 1, D, D'`)**, **Decoder + OR gates**, **Enable pin = Demux**.
- **Memory Hook:** *"Pair minterms `(2i, 2i+1)`: Both=`1`, None=`0`, Even=`D'`, Odd=`D`."*

---

### 3. Code Converters (BCD-to-Excess-3 & Gray-to-Binary)
**Frequency:** **4/6 papers** — Dec 2020 (Q15b), Dec 2021 (Q16a), Dec 2022 (Q16b), Nov 2024 (Q6)

#### Exam-Ready Answer
- **3-bit Gray ($G_2 G_1 G_0$) to Binary ($B_2 B_1 B_0$) (Dec 2022 Q16b, Nov 2024 Q6):**
  - $B_2 = G_2$
  - $B_1 = G_2 \oplus G_1$
  - $B_0 = B_1 \oplus G_0 = G_2 \oplus G_1 \oplus G_0$ *(cascade of 2 XOR gates!)*.
- **BCD ($A,B,C,D$) to Excess-3 ($W,X,Y,Z$) (Dec 2020 Q15b):**
  - Inputs `0..9` map to `(input + 3)`; inputs `10..15` are **Don't Cares (`X`)**.
  - K-map simplified equations:
    - $Z = D'$
    - $Y = CD + C'D' = (C \oplus D)'$
    - $X = B'C + B'D + BC'D' = B'(C+D) + B(C+D)' = B \oplus (C+D)$
    - $W = A + BC + BD = A + B(C+D)$

- **Grader Keywords:** **Cascaded XOR (Gray→Binary)**, **Don't cares `10`–`15` (BCD→Ex-3)**, **Truth table → K-map → Gate diagram**.
- **Memory Hook:** *"Gray→Bin cascades XOR diagonally; BCD→Ex-3 uses `C+D` everywhere ($W=A+B(C+D)$, $X=B \oplus (C+D)$)."*

---

### 4. Magnitude Comparator (2-bit) & Parity Generator/Checker
**Frequency:** **4/6 papers each** — Comparator: Dec 20(Q16b), Dec 23(Q15a), Nov 24(Q5), May 25(Q15b) | Parity: Dec 22(Q5), Dec 23(Q6), Nov 24(Q15b), May 25(Q16a)

#### Exam-Ready Answer
- **2-Bit Magnitude Comparator ($A = A_1 A_0$, $B = B_1 B_0$):**
  Let $x_1 = (A_1 \oplus B_1)'$ (XNOR) and $x_0 = (A_0 \oplus B_0)'$ (XNOR):
  - **$(A = B)$:** $x_1 \cdot x_0$
  - **$(A > B)$:** $A_1 B_1' + x_1 A_0 B_0'$
  - **$(A < B)$:** $A_1' B_1 + x_1 A_0' B_0$
  *(For 4-bit comparator in Dec 2023 Q15a, extend the same pattern: $(A=B)=x_3x_2x_1x_0$, $(A>B)=A_3B_3' + x_3A_2B_2' + x_3x_2A_1B_1' + x_3x_2x_1A_0B_0'$.)*
- **Parity Generator & Checker (XOR / XNOR trees):**
  - **4-bit Even Parity Generator** (inputs $w,x,y,z$): Parity bit $P_{even} = w \oplus x \oplus y \oplus z$ (outputs `1` if odd number of `1`s so total becomes even).
  - **4-bit Odd Parity Checker** (received bits $x,y,z,p$, May 2025 Q16a, Dec 2023 Q6): Error flag $E = (x \oplus y \oplus z \oplus p)'$ (XNOR chain: $E = 0$ if total `1`s is **odd** [valid], $E = 1$ if total `1`s is **even** [error!]).

- **Grader Keywords:** **XNOR equality ($x_i$)**, **Cascaded comparison**, **Even/Odd parity error bit**, **XOR/XNOR gate tree**.
- **Memory Hook:** *"Comparator checks MSB first, then XNOR-gates lower bits; Parity is just an XOR chain (inverted for Odd Checker)."*

---

### Step 3: Rapid-Fire Check (Module 3)
1. Implement $F(A,B,C,D) = \Sigma m(0,1,3,4,8,9,15)$ using an $8 \times 1$ MUX. *(4 marks)*
2. State the correction logic equation of a 4-bit BCD adder and explain why `0110` is added. *(4 marks)*
3. Write the Boolean equations for a 2-bit Magnitude Comparator ($A>B, A=B, A<B$) and a 4-bit Odd Parity Checker. *(4 marks)*
