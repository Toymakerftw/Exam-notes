# CST302: Compiler Design — 80/20 Pass-Mark Exam Prep

> **Target:** Guaranteed Pass Mark (**40/100**) + Safety Buffer (**55–65/100**) in minimum study time.
>
> **Sources Analyzed:**
> - Syllabus & Model QP: [COMPILER DESIGN.pdf](COMPILER%20DESIGN.pdf)
> - PYQs: [June 2022](PYQ/CST302%20COMPILER%20DESIGN,%20JUNE%202022.pdf) | [June 2023](PYQ/CST302%20COMPILER%20DESIGN,%20JUNE%202023.pdf) | [May 2024](PYQ/CST302%20COMPILER%20DESIGN%20MAY%202024.pdf) | [April 2025](PYQ/CST302%20COMPILER%20DESIGN,%20APRIL%202025.pdf) *(5 distinct papers total; duplicate scans excluded)*

---

## Step 1: Pass-Mark Strategy & Frequency Analysis

**Exam Blueprint (100 Marks | 3 Hours):**
* **Part A:** 10 compulsory × 3 marks = **30 marks** (2 Qs per module)
* **Part B:** 5 modules × 14 marks (1 out of 2 per module) = **70 marks**
* **Pass Mark:** **40/100** (Target with safety buffer: **55–60/100**)

### 1. The 80/20 List: Top ~20% Topics = 60–70% of Exam Marks

These **9 topics** appeared in **4/5 or 5/5 papers** and carry **62–72 marks** in every paper:

| Rank | Module | High-Frequency Topic | Papers Appeared | Typical Marks / Paper |
| :--- | :--- | :--- | :---: | :---: |
| 1 | **M1** | **Phases of a Compiler** (diagram + tracing an assignment statement) | **5/5** | 8–10 |
| 2 | **M1** | **Tokens, Lexemes, Patterns** + **Transition Diagrams** (`relop`, `id`) | **5/5** | 6–12 |
| 3 | **M1** | **Compiler Construction Tools** (Lex, Yacc, etc.) | **5/5** | 4–6 |
| 4 | **M4** | **Three-Address Code, Quadruples, Triples & DAG** | **5/5** | 6–10 |
| 5 | **M4** | **Storage Allocation Strategies** (Static, Stack, Heap) & **Activation Record** | **5/5** | 6–11 |
| 6 | **M4** | **Synthesized vs Inherited Attributes** + **Desk Calculator / Type Decl SDD** | **5/5** | 8–14 |
| 7 | **M5** | **Principal Sources of Optimization** (CSE, Dead Code, Copy Prop, Loop Opt) | **5/5** | 7–14 |
| 8 | **M5** | **Issues in Code Generator Design** + **Peephole Optimization** | **5/5** | 6–14 |
| 9 | **M2** | **Left Recursion Removal + FIRST/FOLLOW + LL(1) Parsing Table** | **5/5** | 10–14 |

### 2. Module Ranking (Easiest & Highest-Scoring → Hardest / Skip)

| Priority | Module | Effort vs. Marks | Why This Rank? |
| :--- | :--- | :--- | :--- |
| **#1** | **Module 1** *(Intro & Lexical Analysis)* | **Lowest Effort / Highest ROI** | Pure theory + simple transition diagrams. **Q11** (`Phases` + `Tools`) or **Q12** (`Buffering/Bootstrapping` + `Transition Diagrams`) gives a near-guaranteed **17–20 marks** (Part A + Part B). |
| **#2** | **Module 4** *(SDT, Runtime & ICG)* | **Low-Medium Effort / Very High ROI** | Almost zero tricky edge cases. **Q18** is reliably `Storage Allocation (Static/Stack/Heap)` + `TAC/Quadruples/Triples/DAG`. Add `S vs L-attributed` + `Desk Calculator SDD` for **17–20 marks**. |
| **#3** | **Module 5** *(Code Opt & Generation)* | **Low Effort / High ROI** | Mostly theory + small examples (`Principal Sources of Optimization`, `Basic Block Transformations`, `Peephole`, `Code Generator Issues`). **Q19** is pure optimization theory almost every year → **17–20 marks**. |
| **#4** | **Module 2** *(Top-Down Parsing)* | **Medium Effort / Mechanical** | Algorithmic rules (Left Recursion, Left Factoring, `FIRST`/`FOLLOW`, `LL(1)` table). Same grammar `S -> (L) \| a, L -> L,S \| S` repeated in **3 consecutive papers (2023, 2024, 2025)**. |
| **#5** | **Module 3** *(Bottom-Up Parsing)* | **Hardest / Skip Part B if Short on Time** | Drawing `LR(0)`/`CLR(1)`/`LALR` item sets by hand takes 25–35 mins and one missed closure breaks the table. **Only learn the 3-mark Part A theory** (SR actions, SR/RR conflicts, Operator grammar, Viable prefixes, CLR vs LALR). |

### 3. Minimum Mastery Plan to Guarantee Pass (+ Safety Buffer)

* **Core Plan (3 Modules: M1 + M4 + M5):**
  * Part B: 3 × 14 = **42 marks**
  * Part A: 6 × 3 = **18 marks**
  * **Ceiling: 60/100** (even with 70% accuracy, you score **42+/100** and pass).
* **Safety Buffer (+Half of M2 + M3 Part A):**
  * Add `Left Recursion` + `FIRST/FOLLOW` + `LL(1) Table` (**+10–14 marks**) and `Module 3 Part A definitions` (**+6 marks**).
  * **Safe Target: 55–65/100** while skipping heavy `CLR(1)`/`LALR` table constructions completely.

---

## Step 2: Module 1 — High-Frequency PYQ Answer Bank
*(Introduction to Compilers & Lexical Analysis — Target: 17–20 Marks)*

### Q1. Phases of a Compiler (with Diagram & Example Trace)
* **Frequency:** **5/5 papers** (Model Q11a, Jun 2022 Q11a, Jun 2023 Q11a, May 2024 Q11a, Apr 2025 Q11a — **8–10 marks**)

* **Diagram to Draw (ASCII Blueprint):**
```text
               Source Program
                     |
                     v
           +-------------------+
           | Lexical Analyzer  |<----+
           +-------------------+     |
                     | (Tokens)      |
                     v               |
           +-------------------+     |
           |  Syntax Analyzer  |<----+----> +--------------+
           +-------------------+     |      | Symbol Table |
                     | (Parse Tree)  |      |   Manager    |
                     v               |      +--------------+
+--------+ +-------------------+     |             ^
| Error  | | Semantic Analyzer |<----+             |
|Handler | +-------------------+                   |
+--------+           | (Annotated Tree)            |
    ^                v                             |
    |      +-------------------+                   |
    |      | Intermediate Code |<------------------+
    |      |     Generator     |                   |
    |      +-------------------+                   |
    |                | (3-Address Code)            |
    |                v                             |
    |      +-------------------+                   |
    +----->|  Code Optimizer   |<------------------+
           +-------------------+                   |
                     | (Optimized TAC)             |
                     v                             |
           +-------------------+                   |
           |  Code Generator   |<------------------+
           +-------------------+
                     |
                     v
               Target Program
```
*(Draw **Error Handler** on the left connected to all 6 boxes, and **Symbol Table Manager** on the right connected to all 6 boxes.)*

* **Exam-Ready Answer (6 Phases + Running Trace for `position = initial + rate * 60`, assuming `float`):**
  * **Analysis Phase (Front-End — machine independent):**
    1. **Lexical Analysis (Scanner):** Groups characters into **lexemes** and outputs **tokens**.
       * *Output:* `<id,1> <=> <id,2> <+> <id,3> <*> <60>`
    2. **Syntax Analysis (Parser):** Checks grammar rules and builds a **Parse Tree / Syntax Tree**.
       * *Output:* Tree with `=` at root; left child `id1`; right child `+` (`id2` and `*` (`id3`, `60`)).
    3. **Semantic Analysis:** Performs **type checking** and inserts type conversions.
       * *Output:* Inserts **`inttofloat(60)`** if `position, initial, rate` are `float`. *(Note: If question says variables are **integer**, like Apr 2025, skip `inttofloat`!)*
  * **Synthesis Phase (Back-End — machine dependent):**
    4. **Intermediate Code Generation:** Produces machine-independent **Three-Address Code (TAC)** (max 1 operator on RHS).
       * *Output:* `t1 = inttofloat(60)` → `t2 = id3 * t1` → `t3 = id2 + t2` → `id1 = t3`
    5. **Code Optimization:** Eliminates redundant instructions to improve speed/memory.
       * *Output:* `t1 = id3 * 60.0` → `id1 = id2 + t1`
    6. **Code Generation:** Maps TAC to target **assembly/machine instructions** using **registers**.
       * *Output:* `LDF R2, id3` → `MULF R2, R2, #60.0` → `LDF R1, id2` → `ADDF R1, R1, R2` → `STF id1, R1`
  * **Support Modules:** **Symbol Table Manager** (stores identifier names, types, scope) & **Error Handler** (detects/reports errors in each phase).

* **Grader Keywords:** **Analysis & Synthesis**, **Lexemes / Tokens**, **Parse Tree**, **Type Checking**, **Three-Address Code (TAC)**, **`inttofloat`**, **Symbol Table**, **Error Handler**, **Target Assembly (`LDF`/`MULF`/`ADDF`/`STF`)**.
* **Memory Hook:** **"Lazy Snakes Sleep In Cold Caves"** → **L**exical, **S**yntax, **S**emantic, **I**ntermediate, **C**ode Opt, **C**ode Gen.

---

### Q2. Tokens, Patterns, and Lexemes (Define & Identify)
* **Frequency:** **5/5 papers** (Model Q2, Jun 2022 Q1, Jun 2023 Q11b, May 2024 Q1, Apr 2025 Q1 — **3–6 marks**)

* **Exam-Ready Answer:**

| Term | Definition | Example from `sum = a * (b - 10);` |
| :--- | :--- | :--- |
| **Token** | A pair `<token-name, attribute-value>` representing a category of lexical units. | `id`, `assign_op`, `op`, `number`, `punct` |
| **Pattern** | A rule/description (usually a **regular expression**) defining all strings that match a token. | `letter (letter \| digit)*` for `id`; `digit+` for `number` |
| **Lexeme** | The actual **sequence of characters** in the source program that matches a pattern. | `sum`, `=`, `a`, `*`, `(`, `b`, `-`, `10`, `)`, `;` |

* **Grader Keywords:** **Token (`<token-name, attribute-value>`)**, **Pattern (Regular Expression)**, **Lexeme (Character Sequence)**.
* **Memory Hook:** **P**attern = **R**ecipe (Regex), **L**exeme = **L**iteral text, **T**oken = **T**ype tag.

---

### Q3. Compiler Construction / Writing Tools
* **Frequency:** **5/5 papers** (Model Q11b, Jun 2022 Q11b, Jun 2023 Q12a, May 2024 Q12b, Apr 2025 Q11b — **4–6 marks**)

* **Exam-Ready Answer (Write any 4–5):**
  1. **Scanner Generators** *(e.g., **Lex**, **Flex**)*: Automatically generate **lexical analyzers** from **regular expression** descriptions of tokens.
  2. **Parser Generators** *(e.g., **Yacc**, **Bison**)*: Automatically produce **syntax analyzers** (bottom-up LALR parsers) from a **Context-Free Grammar (CFG)**.
  3. **Syntax-Directed Translation Engines**: Produce routines that walk a **parse tree** and generate **intermediate code**.
  4. **Code-Generator Generators**: Produce a **code generator** from rules mapping **intermediate language** operations to **target machine** instructions.
  5. **Data-Flow Analysis Engines**: Gather info about how values flow across program blocks to support **code optimization**.
  6. **Compiler-Construction Toolkits**: Integrated sets of routines for building phases (e.g., **LLVM**).

* **Grader Keywords:** **Lex / Flex**, **Yacc / Bison**, **Regular Expressions**, **Context-Free Grammar (CFG)**, **Syntax-Directed Translation**, **Data-Flow Analysis**.
* **Memory Hook:** **Lex** scans **RegEx**, **Yacc** parses **CFG**; the rest are literally named `<Phase>-Generator/Engine`.

---

### Q4. Transition Diagrams for Recognizing Tokens (`relop`, `id`, `digits/number`)
* **Frequency:** **5/5 papers** (Model Q12b, Jun 2022 Q12a, Jun 2023 Q2, May 2024 Q11b, Apr 2025 Q12b — **3–9 marks**)

* **Exam-Ready Answer:**
  * A **Transition Diagram** is a flowchart/automaton with **states** (circles), **start state** (arrow), **accepting states** (double circle), and **`*` (retract)** to push back an extra lookahead character.

  * **1) Relational Operators (`relop`: `<`, `<=`, `<>`, `=`, `>`, `>=`):**
```text
           '<'       '='
     +--->( 1 )------------->(( 2 ))   return(relop, LE)
     |      | \ '>'
     |      |  +------------>(( 3 ))   return(relop, NE)
     |      | other
     |      +--------------->(( 4 ))*  return(relop, LT)
     |
--> (0) ---'='-------------->(( 5 ))   return(relop, EQ)
     |
     |     '>'       '='
     +--->( 6 )------------->(( 7 ))   return(relop, GE)
            | other
            +--------------->(( 8 ))*  return(relop, GT)
```

  * **2) Identifiers (`id` = `letter (letter | digit)*`):**
```text
             letter or digit
                +-----+
                v     |
--> (9) --letter--> (10) --other--> ((11))*   return(getToken(), installID())
```

  * **3) Unsigned Numbers / Digits (`digit+ (. digit+)? (E (+|-)? digit+)?` — simplified integer/float):**
```text
             digit            digit
            +----+           +----+
            v    |           v    |
--> (12) --digit--> (13) --'.'--> (14) --digit--> (15) --other--> ((16))*  return(NUM)
                     |
                     +---other----------------------------------> ((17))*  return(INT)
```

* **Grader Keywords:** **Start State**, **Accepting State (Double Circle)**, **Lookahead**, **Retract (`*`)**, **`other` transition**, **`installID()`**.
* **Memory Hook:** Every **`other`** branch ends in **`((state))*`** because you peeked 1 char too far and must step back (`*`).

---

### Q5. Input Buffering (Two-Buffer Scheme & Sentinels)
* **Frequency:** **3/5 papers** (Jun 2022 Q2, Jun 2023 Q1 & Q12b, May 2024 Q12a — **3–8 marks**)

* **Diagram to Draw:**
```text
+---+---+---+---+---+---+---+---+---+---+---+-------+
| E | = | M | * | C | * | * | 2 |eof|   |   |  eof  |
+---+---+---+---+---+---+---+---+---+---+---+-------+
  ^       ^                       ^               ^
lexemeBegin forward            sentinel        sentinel
|<----- Buffer 1 (N bytes) ----->|<-- Buffer 2 -->|
```

* **Exam-Ready Answer:**
  * **Why Input Buffering?** Disk reads per character are slow; reading blocks into memory reduces **I/O overhead**.
  * **Two-Buffer Scheme (Buffer Pairs):**
    * Two buffers of size **$N$** (usually 4096 bytes = 1 disk block) are filled alternately.
    * Uses two pointers: **`lexemeBegin`** (marks start of current lexeme) and **`forward`** (scans ahead until a pattern matches).
  * **Importance of Sentinels (`eof`):**
    * Normally, advancing `forward` requires **two checks** per character: *(1) is it end of buffer? (2) what character is it?*
    * Placing a special **`eof` (sentinel)** character at the end of each buffer reduces this to **one check** per character (normal characters don't match `eof`; end-of-buffer triggers reload only when `eof` is hit).

* **Grader Keywords:** **Two-Buffer Scheme**, **`lexemeBegin`**, **`forward`**, **Sentinel (`eof`)**, **Single Test per Character**, **Disk Block ($N$)**.
* **Memory Hook:** **Sentinel = Guard at the Gate** — you don't check if the road ended on every step; you only stop when you hit the guard (`eof`).

---

### Q6. Bootstrapping (T-Diagrams)
* **Frequency:** **2/5 papers** (Jun 2022 Q12b, May 2024 Q2 — **3–7 marks**)

* **Diagram to Draw (T-Diagram):**
```text
+-------------------+      A compiler written in language I
|   S    |    T     |      that translates Source S -> Target T
+--------+----------+
      |    I    |
      +---------+
```

* **Exam-Ready Answer:**
  * **Bootstrapping:** Writing a compiler for a new language **$L$** using a subset of **$L$** itself (self-hosting compiler).
  * **Steps (Cross-Compilation on Machine $A$ → Machine $B$):**
    1. Write compiler **$L_A^A$** (subset of $L$ in assembly/existing language) to get running compiler on $A$.
    2. Write full compiler **$L_L^B$** (written in $L$, targeting $B$).
    3. Compile **$L_L^B$** using **$L_A^A$** → produces **$L_A^B$** (runs on $A$, targets $B$).
    4. Compile **$L_L^B$** using **$L_A^B$** → produces **$L_B^B$** (native compiler on $B$).

* **Grader Keywords:** **T-Diagram**, **Source ($S$)**, **Target ($T$)**, **Implementation Language ($I$)**, **Self-Hosting**, **Cross-Compiler**.

---

## Step 3: Rapid-Fire Check (Module 1)

1. **(3 Marks)** Identify the **lexemes** and corresponding **tokens** for the statement: `if (x <= 50) y = x + 1;`
2. **(3 Marks)** Why are **sentinels** used in input buffering? Name the two pointers used in a buffer pair.
3. **(4 Marks)** Trace the output of the **first 4 phases** (Lexical → Syntax → Semantic → Intermediate Code) for: `a := b + c * 5` (assume `a, b, c` are **float** variables).

---

## Step 2: Module 4 — High-Frequency PYQ Answer Bank
*(Syntax-Directed Translation, Run-Time Environments & Intermediate Code — Target: 17–20 Marks)*

### Q1. Synthesized vs Inherited Attributes (and S-Attributed vs L-Attributed SDD)
* **Frequency:** **5/5 papers** (Model Q7, Jun 2022 Q7, Jun 2023 Q8, May 2024 Q8, Apr 2025 Q17a — **3–5 marks**)

* **Exam-Ready Answer:**

| Feature | Synthesized Attribute | Inherited Attribute |
| :--- | :--- | :--- |
| **Computed From** | Attribute values of its **children** (and itself). | Attribute values of its **parent** and/or **siblings** (and itself). |
| **Direction of Flow** | **Bottom-Up** (leaves → root). | **Top-Down / Sideways** (parent/siblings → child). |
| **Example** | `E -> E1 + T { E.val = E1.val + T.val }` | `D -> T L { L.in = T.type }` (type declarations) |

* **S-Attributed vs L-Attributed SDD:**
  * **S-Attributed SDD:** Uses **only synthesized attributes**. Always evaluated **bottom-up** (postorder traversal / LR parser).
  * **L-Attributed SDD:** Each attribute is either **synthesized**, or **inherited** depending only on the **parent** or **left siblings** (`X1 ... X_{j-1}`). Evaluated **top-down** (depth-first left-to-right). *(Every S-attributed SDD is also L-attributed.)*

* **Grader Keywords:** **Synthesized (Children)**, **Inherited (Parent / Siblings)**, **S-Attributed (Bottom-Up)**, **L-Attributed (Left-to-Right / Parent + Left Siblings)**.
* **Memory Hook:** **S**ynthesized = **S**ons (children); **I**nherited = **I**n-laws/Parents; **L**-attributed = **L**eft siblings only.

---

### Q2. SDD for Desk Calculator & Bottom-Up Evaluation
* **Frequency:** **5/5 papers** (Model Q17a/b, Jun 2022 Q17b, Jun 2023 Q18a, May 2024 Q17a, Apr 2025 Q7 & Q17b — **7–9 marks**)

* **Exam-Ready Answer (Standard S-Attributed SDD):**

| Production | Semantic Rules |
| :--- | :--- |
| `L -> E n` | `print(E.val)` |
| `E -> E1 + T` | `E.val = E1.val + T.val` |
| `E -> E1 - T` | `E.val = E1.val - T.val` |
| `E -> T` | `E.val = T.val` |
| `T -> T1 * F` | `T.val = T1.val * F.val` |
| `T -> T1 / F` | `T.val = T1.val / F.val` |
| `T -> F` | `T.val = F.val` |
| `F -> ( E )` | `F.val = E.val` |
| `F -> digit` | `F.val = digit.lexval` |

* **Annotated Parse Tree & Bottom-Up Steps for `(4 * 5) - 2`** *(Apr 2025 Q17b)*:
```text
               L (prints 18)
              / \
          E.val=18  n
         /   |   \
   E.val=20  -  T.val=2
      |            |
   T.val=20     F.val=2
      |            |
   F.val=20     digit (2)
   /   |   \
  (  E.val=20 )
       |
     T.val=20
    /   |   \
T.val=4 *  F.val=5
   |          |
F.val=4    digit (5)
   |
digit (4)
```
  * **Bottom-Up Evaluation Steps:**
    1. `digit(4) -> F` (`F.val = 4`) → `T` (`T.val = 4`)
    2. `digit(5) -> F` (`F.val = 5`)
    3. `T * F -> T` (`T.val = 4 * 5 = 20`) → `E` (`E.val = 20`)
    4. `( E ) -> F` (`F.val = 20`) → `T` (`T.val = 20`) → `E` (`E.val = 20`)
    5. `digit(2) -> F` (`F.val = 2`) → `T` (`T.val = 2`)
    6. `E - T -> E` (`E.val = 20 - 2 = 18`) → `L -> E n` (**prints 18**).

* **Grader Keywords:** **S-Attributed SDD**, **`digit.lexval`**, **Annotated Parse Tree**, **Bottom-Up Evaluation (Postorder)**.
* **Memory Hook:** Evaluate **leaves first**, pass `.val` **upwards** every time you reduce.

---

### Q3. SDD for Simple Type Declaration (`float a, b, c` / `int a, b, c`)
* **Frequency:** **2/5 papers** (Jun 2022 Q17a, May 2024 Q17b — **6–7 marks**)

* **Exam-Ready Answer:**

| Production | Semantic Rules |
| :--- | :--- |
| `D -> T L` | `L.in = T.type` |
| `T -> int` | `T.type = integer` |
| `T -> float` | `T.type = float` |
| `L -> L1 , id` | `L1.in = L.in; addtype(id.entry, L.in)` |
| `L -> id` | `addtype(id.entry, L.in)` |

* **Annotated Parse Tree for `float a, b, c`:**
```text
             D
           /   \
   T.type=float   L.in=float
       |         /    |     \
     float   L1.in=float ,  id(c)  [addtype(c, float)]
             /    |    \
        L2.in=float ,  id(b)       [addtype(b, float)]
            |
          id(a)                    [addtype(a, float)]
```
  * **Evaluation Order:** `T.type = float` is synthesized first → passed sideways as inherited attribute `L.in = float` → passed down to `L1.in`, `L2.in` → `addtype()` updates the **symbol table** for `a, b, c`.

* **Grader Keywords:** **`T.type` (Synthesized)**, **`L.in` (Inherited)**, **`addtype(id.entry, L.in)`**, **Symbol Table**.

---

### Q4. Three-Address Code (TAC), Quadruples, Triples & DAG
* **Frequency:** **5/5 papers** (Model Q8, Jun 2022 Q18b, Jun 2023 Q7 & Q17a, May 2024 Q9 & Q18b, Apr 2025 Q8 & Q18a — **6–10 marks**)

* **Exam-Ready Answer:**
  * **Three-Address Code (TAC):** Linearized IR where each instruction has **at most one operator** on the RHS (e.g., `x = y op z`).
  * **Representations:**
    1. **Quadruples `(op, arg1, arg2, result)`:** Uses explicit temporary names (`t1, t2`). Easy to move/optimize instructions.
    2. **Triples `(op, arg1, arg2)`:** Avoids temporaries by referencing the **instruction index** `(0), (1)...`. Saves memory, hard to reorder code.
    3. **Indirect Triples:** Stores an array of **pointers to triples** (reordering only swaps pointers).

* **Worked Example 1 — `a[i] = b * c - b * d` into TAC & Quadruple** *(Model Q8 & Apr 2025 Q8)*:
  * **TAC:** `t1 = b * c` → `t2 = b * d` → `t3 = t1 - t2` → `a[i] = t3`
  * **Quadruples:**

| # | `op` | `arg1` | `arg2` | `result` |
| :-: | :-: | :-: | :-: | :-: |
| **(0)** | `*` | `b` | `c` | `t1` |
| **(1)** | `*` | `b` | `d` | `t2` |
| **(2)** | `-` | `t1` | `t2` | `t3` |
| **(3)** | `[]=` | `a` | `i` | `t3` |

*(Note: In Triples for the same expression, replace `t1, t2, t3` with `(0), (1), (2)` and omit the `result` column.)*

* **Worked Example 2 — TAC & DAG for `s = (a - b) * (b + c) + (a - b)`** *(Apr 2025 Q18a)*:
  * **TAC:** `t1 = a - b` → `t2 = b + c` → `t3 = t1 * t2` → `t4 = t3 + t1` → `s = t4` *(Note: `(a - b)` is reused!)*
  * **DAG (Shared Subexpression `(a - b)`):**
```text
          + (s, t4)
         / \
      * (t3)\
     /   \   \
    -     +   |     <-- Notice the shared '-' node!
   / \   / \ /
  a   b  b  c
```
*(In the DAG, node `-` has children `a, b` and is pointed to by both `*` and `+`; `b` is shared by `-` and `+`.)*

* **Grader Keywords:** **Quadruple `(op, arg1, arg2, result)`**, **Triple `(op, arg1, arg2)`**, **Instruction Index `(0)`**, **Indirect Triples**, **DAG (Common Subexpression Sharing)**.
* **Memory Hook:** **Quad** = **4** cols (names `t1`); **Triple** = **3** cols (points to `(row)`).

---

### Q5. Storage Allocation Strategies & Activation Record
* **Frequency:** **5/5 papers** (Model Q18b, Jun 2022 Q8 & Q18a, Jun 2023 Q17b, May 2024 Q7 & Q18a, Apr 2025 Q18b — **6–11 marks**)

* **Exam-Ready Answer:**

| Strategy | When Allocated | Advantages | Limitations |
| :--- | :--- | :--- | :--- |
| **Static Allocation** | **Compile time** (fixed addresses). | Fast access, no runtime overhead. | Sizes must be known at compile time; **no recursion**; no dynamic data structures. |
| **Stack Allocation** | **Runtime** (LIFO stack of activation records). | Supports **recursion**; automatic deallocation on return. | Local values lost after procedure returns; size must be known at call time. |
| **Heap Allocation** | **Runtime** (arbitrary order via `malloc`/`new`). | Supports **dynamic data** & objects outliving the call. | Slower; risk of **fragmentation** and **memory leaks** (needs GC/free). |

* **Activation Record (Stack Frame) Diagram** *(Jun 2022 Q8, May 2024 Q7)*:
```text
+---------------------------+
|     Returned Value        |  (Result passed back to caller)
+---------------------------+
|    Actual Parameters      |  (Arguments passed by caller)
+---------------------------+
|  Optional Control Link    |  (Points to caller's activation record)
+---------------------------+
|   Optional Access Link    |  (Points to non-local data / lexical parent)
+---------------------------+
|   Saved Machine Status    |  (Return PC, registers)
+---------------------------+
|       Local Data          |  (Local variables of procedure)
+---------------------------+
|       Temporaries         |  (Intermediate expression values)
+---------------------------+
```

* **Grader Keywords:** **Compile Time vs Runtime**, **Recursion**, **LIFO**, **Activation Record**, **Control Link (Dynamic)**, **Access Link (Static)**, **Fragmentation**.
* **Memory Hook:** **Static** = Fixed at birth; **Stack** = LIFO plates (recursion); **Heap** = Rental locker (`malloc`/`free`).

---

### Step 3: Rapid-Fire Check (Module 4)
1. **(3 Marks)** Differentiate **S-attributed** and **L-attributed** SDDs.
2. **(3 Marks)** Convert `x = (a + b) * (a + b)` into **Three-Address Code** and **Quadruples**.
3. **(4 Marks)** Compare **Static**, **Stack**, and **Heap** allocation strategies on **recursion support** and **when memory is bound**.

---

## Step 2: Module 5 — High-Frequency PYQ Answer Bank
*(Code Optimization & Code Generation — Target: 17–20 Marks)*

### Q1. Principal Sources of Optimization (Need + Techniques)
* **Frequency:** **5/5 papers** (Model Q19a, Jun 2022 Q9 & Q19a, Jun 2023 Q9 & Q19a, May 2024 Q10 & Q19a, Apr 2025 Q19a/b — **7–14 marks**)

* **Exam-Ready Answer:**
  * **Need for Optimization:** Produces faster, smaller, and more energy-efficient target code while **preserving program semantics** (output must remain unchanged).
  * **1) Function-Preserving Transformations:**
    1. **Common Subexpression Elimination (CSE):** Avoid recomputing an expression whose value is already available and operands haven't changed.
       * *Example:* `a = b + c; d = b + c;` → `a = b + c; d = a;`
    2. **Copy Propagation:** Replace uses of `u` with `v` after `u = v` (often exposes dead code).
       * *Example:* `x = y; z = x + 1;` → `z = y + 1;`
    3. **Dead-Code Elimination:** Remove statements whose results are never used or branches that are unreachable.
       * *Example:* `debug = false; if (debug) print();` → delete `if` block.
    4. **Constant Folding:** Evaluate constant expressions at compile time.
       * *Example:* `x = 2 * 3.14;` → `x = 6.28;`
  * **2) Loop Optimizations:**
    1. **Code Motion (Frequency Reduction):** Move loop-invariant computations outside the loop.
       * *Example:* `while (i <= limit - 2)` → `t = limit - 2; while (i <= t)`
    2. **Induction Variable Elimination:** When two variables change in lockstep (`i` and `t = 4*i`), eliminate `i` or update `t` incrementally.
    3. **Strength Reduction:** Replace expensive operations (`*`, `/`) with cheaper ones (`+`, `<<`).
       * *Example:* `t = 4 * i` inside loop → `t = t + 4` per iteration.

* **Grader Keywords:** **Semantic Equivalence**, **Common Subexpression Elimination**, **Copy Propagation**, **Dead-Code Elimination**, **Constant Folding**, **Code Motion (Loop-Invariant)**, **Induction Variable Elimination**, **Strength Reduction**.
* **Memory Hook:** **4 Function-Preservers = "CCDC"** (**C**SE, **C**opy Prop, **D**ead Code, **C**onstant Folding); **3 Loop Opts = "CIS"** (**C**ode Motion, **I**nduction Var, **S**trength Reduction).

---

### Q2. Basic Blocks (Partitioning Algorithm & Structure-Preserving Transformations)
* **Frequency:** **4/5 papers** (Model Q19b, Jun 2022 Q10 & Q19b, Jun 2023 Q20b, May 2024 Q19b — **6–10 marks**)

* **Exam-Ready Answer:**
  * **Basic Block:** A maximal sequence of consecutive three-address instructions with **one entry point** (first instruction) and **one exit point** (last instruction); flow enters at the top and leaves at the bottom without halting or branching in between.
  * **Algorithm to Partition TAC into Basic Blocks (Finding Leaders):**
    1. The **first** three-address instruction in the program is a **leader**.
    2. Any instruction that is the **target** of a conditional or unconditional **jump** is a **leader**.
    3. Any instruction that **immediately follows** a conditional or unconditional **jump** is a **leader**.
    * *Rule:* Each **Basic Block** consists of a **leader** and all instructions up to (but not including) the next leader.
  * **4 Structure-Preserving Transformations on a Basic Block:**
    1. **Common Subexpression Elimination** (using a DAG).
    2. **Dead-Code Elimination** (remove `x = y + z` if `x` is never used).
    3. **Renaming of Temporary Variables** (`t1 = b + c` → `u = b + c`, making a **normal-form block**).
    4. **Interchange of Two Independent Adjacent Statements** (`t1 = b + c; t2 = x + y` can swap if neither uses the variable defined by the other).

* **Grader Keywords:** **Single Entry / Single Exit**, **Leader**, **Jump Target**, **Statement Following Jump**, **Normal-Form Block**, **DAG**.
* **Memory Hook:** **3 Leaders = "First, Target, Next"** (1st line, Jump Target, Line right after Jump).

---

### Q3. Issues in the Design of a Code Generator (+ Register & Address Descriptors)
* **Frequency:** **5/5 papers** (Model Q10, Jun 2022 Q20a, Jun 2023 Q20a, May 2024 Q20b, Apr 2025 Q10 & Q20a/b — **6–14 marks**)

* **Exam-Ready Answer (Write all 6 Issues):**
  1. **Input to the Code Generator:** Consists of **intermediate representation (IR)** (TAC, quadruples, triples, DAGs) + **symbol table** information. Assumes input is free of syntactic/semantic errors.
  2. **Target Program:** Choice of output format: **absolute machine language** (fast, fixed location), **relocatable machine language** (allows linking), or **assembly language** (easier generation via macro/assembler).
  3. **Memory Management:** Mapping names in the source/IR to addresses in **run-time memory** (static, stack, heap) using symbol table entries.
  4. **Instruction Selection:** Choosing efficient target machine instructions for each IR operator (e.g., `INC R0` instead of `ADD R0, #1`). Uniformity and completeness of the ISA matter.
  5. **Register Allocation & Assignment:**
     * *Register Allocation:* Deciding **which values** stay in registers (fastest memory).
     * *Register Assignment:* Deciding **which specific register** (`R0`, `R1`...) holds each value.
  6. **Evaluation Order:** Order in which computations are performed affects the **minimum number of registers** required.

* **Register & Address Descriptors** *(Apr 2025 Q20b)*:
  * **Register Descriptor:** Keeps track of **what variables/values are currently in each register** (initially all empty).
  * **Address Descriptor:** Keeps track of **where the current value of each variable can be found** at runtime (in a register, memory location, stack, or both).

* **Grader Keywords:** **IR Input**, **Target Program (Absolute/Relocatable/Assembly)**, **Memory Management**, **Instruction Selection**, **Register Allocation vs Assignment**, **Evaluation Order**, **Register Descriptor**, **Address Descriptor**.
* **Memory Hook:** **"I Tell My Instructors: Registers Evaluate"** → **I**nput, **T**arget, **M**emory, **I**nstruction Selection, **R**egisters, **E**valuation Order.

---

### Q4. Peephole Optimization
* **Frequency:** **4/5 papers** (Model Q9, Jun 2023 Q10, May 2024 Q20a, Apr 2025 Q9 — **3–8 marks**)

* **Exam-Ready Answer:**
  * **Definition:** A local, machine-dependent optimization that inspects a short sliding sequence of target instructions (called a **peephole**) and replaces inefficient sequences with faster/shorter equivalents.
  * **3 Characteristics** *(Apr 2025 Q9)*:
    1. Examines only a **small sliding window** of target instructions.
    2. **Iterative:** Each optimization may create opportunities for further peephole optimizations.
    3. Simple, fast, and **machine-dependent**.
  * **Key Peephole Techniques (with Examples):**
    1. **Redundant-Instruction Elimination:** Remove redundant loads/stores (`MOV R0, a` followed by `MOV a, R0` → drop 2nd) and **unreachable code**.
    2. **Flow-of-Control Optimizations:** Eliminate jumps-to-jumps (`goto L1` where `L1: goto L2` → `goto L2`).
    3. **Algebraic Simplifications & Reduction in Strength:** Remove `x = x + 0` or `x = x * 1`; replace `x^2` → `x * x`, `x * 2` → `x << 1`.
    4. **Use of Machine Idioms:** Replace general ops with hardware instructions (`ADD R0, #1` → `INC R0`).

* **Grader Keywords:** **Sliding Window (Peephole)**, **Redundant Loads/Stores**, **Unreachable Code**, **Flow-of-Control (Jump-to-Jump)**, **Algebraic Simplification**, **Strength Reduction**, **Machine Idioms**.
* **Memory Hook:** Looking through a **door peephole** — you only see 2–3 lines at a time and fix obvious silly steps (`load then store`, `jump to jump`, `+ 0`).

---

### Q5. Simple Code Generation Algorithm (`getreg`) + Target Code Example
* **Frequency:** **3/5 papers** (Model Q20a/b, Jun 2022 Q20b, Jun 2023 Q19b — **6–14 marks**)

* **Exam-Ready Answer (`x = y op z`):**
  1. Call **`getreg(x = y op z)`** to pick location `L` (preferably a register) for result `x`.
  2. Consult **Address Descriptor** for `y` to find its current location `y'` (prefer register if in both register & memory). If `y` is not already in `L`, emit **`MOV y', L`**.
  3. Find current location `z'` of `z` and emit **`OP z', L`** *(using `OP src, dst` convention where `dst = dst op src`)*.
  4. Update **Address Descriptor** of `x` to `L` and **Register Descriptor** of `L` to hold only `x` (remove `x` from other locations; if `y`/`z` are dead, free their registers).

* **Worked Example — `d = (a - b) + (a - c) + (a - c)`** *(Model Q20b, Jun 2023 Q19b)*:
  * **TAC:** `t = a - b` → `u = a - c` → `v = t + u` → `d = v + u`
  * **Generated Code (`OP src, dst`):**

| Statement | Code Generated | Register Descriptor | Address Descriptor |
| :--- | :--- | :--- | :--- |
| `t = a - b` | `MOV a, R0`<br>`SUB b, R0` | `R0: t` | `t` in `R0` |
| `u = a - c` | `MOV a, R1`<br>`SUB c, R1` | `R0: t`, `R1: u` | `t` in `R0`, `u` in `R1` |
| `v = t + u` | `ADD R1, R0` | `R0: v`, `R1: u` | `v` in `R0`, `u` in `R1` |
| `d = v + u` | `ADD R1, R0`<br>`MOV R0, d` | `R0: d` | `d` in `R0` and memory |

* **Grader Keywords:** **`getreg`**, **Register Descriptor**, **Address Descriptor**, **Live/Dead on Exit**, **`MOV` / `ADD` / `SUB`**.

---

### Step 3: Rapid-Fire Check (Module 5)
1. **(3 Marks)** List the **3 rules** to identify **leaders** when partitioning TAC into basic blocks.
2. **(3 Marks)** Give **3 peephole optimization** techniques with a 1-line example each.
3. **(4 Marks)** Define **Common Subexpression Elimination**, **Copy Propagation**, **Dead-Code Elimination**, and **Code Motion** with 1-line code examples.

---

## Step 2: Module 2 — High-Frequency PYQ Answer Bank
*(Top-Down Syntax Analysis — Target: 10–17 Marks)*

### Q1. Removing Left Recursion & Left Factoring
* **Frequency:** **5/5 papers** (Model Q4 & Q13b, Jun 2022 Q3, Jun 2023 Q3 & Q4, May 2024 Q3, Q4 & Q13a, Apr 2025 Q14a — **3–6 marks**)

* **Exam-Ready Answer:**
  * **1) Left Recursion Removal:** Top-down parsers loop infinitely on `A -> Aα`.
    * **Rule:** Replace `A -> Aα | β` with:
      * **`A -> βA'`**
      * **`A' -> αA' | ε`**
    * *Example:* `E -> E + T | T` becomes `E -> TE'`, `E' -> +TE' | ε`.
  * **2) Left Factoring:** Needed when two productions share a common prefix (cannot pick without backtracking).
    * **Rule:** Replace `A -> αβ1 | αβ2 | γ` with:
      * **`A -> αA' | γ`**
      * **`A' -> β1 | β2`**
    * *Example:* `S -> abAA | ab` *(May 2024 Q4)* becomes `S -> abS'`, `S' -> AA | ε`.

* **Grader Keywords:** **Infinite Loop (Top-Down)**, **`A -> βA'`**, **`A' -> αA' | ε`**, **Common Prefix (`α`)**, **Predictive Parsing**.
* **Memory Hook:** **Left Recursion:** **B**eta first, **A'** after (`βA'`), then **A**lpha loops (`αA' | ε`).

---

### Q2. FIRST & FOLLOW + LL(1) Predictive Parsing Table
* **Frequency:** **5/5 papers** (Model Q13b & Q14b, Jun 2022 Q4 & Q14, Jun 2023 Q13a & Q14b, May 2024 Q13a & Q14, Apr 2025 Q5, Q13b & Q14a — **10–17 marks**)

* **Exam-Ready Rules:**
  * **`FIRST(X)`:** Set of terminals that begin strings derived from `X`.
    1. If `X` is a terminal → `FIRST(X) = {X}`.
    2. If `X -> ε` → add `ε` to `FIRST(X)`.
    3. If `X -> Y1 Y2 ... Yk` → add `FIRST(Y1) - {ε}`; if `ε ∈ FIRST(Y1)`, add `FIRST(Y2) - {ε}`, etc.; if all `Yi` derive `ε`, add `ε`.
  * **`FOLLOW(A)`:** Set of terminals that can appear immediately to the right of `A` (for nonterminals only).
    1. Add **`$`** to `FOLLOW(S)` (start symbol).
    2. If `B -> α A β` → add `FIRST(β) - {ε}` to `FOLLOW(A)`.
    3. If `B -> α A` OR (`B -> α A β` and `ε ∈ FIRST(β)`) → add `FOLLOW(B)` to `FOLLOW(A)`.
  * **LL(1) Parsing Table Construction (`M[A, a]`):**
    1. For each production `A -> α`:
       * For each terminal `a ∈ FIRST(α)`, add `A -> α` to **`M[A, a]`**.
       * If `ε ∈ FIRST(α)`, for each `b ∈ FOLLOW(A)` (including `$`), add `A -> α` to **`M[A, b]`**.
    2. **LL(1) Check:** Grammar is **LL(1)** iff **every cell** in table `M` has **at most one production** (no multiple entries/conflicts).

* **MOST REPEATED PYQ — Exact Grammar in Jun 2023 Q14b, May 2024 Q13a, Apr 2025 Q14a (3/5 papers!):**
  * **Grammar:** `S -> (L) | a`, `L -> L,S | S`
  * **(i) Remove Left Recursion:**
    * `S -> (L) | a`
    * `L -> S L'`
    * `L' -> , S L' | ε`
  * **(ii) FIRST & FOLLOW Sets:**
    * `FIRST(S) = { (, a }` | `FOLLOW(S) = { $, ,, ) }`
    * `FIRST(L) = { (, a }` | `FOLLOW(L) = { ) }`
    * `FIRST(L') = { ,, ε }` | `FOLLOW(L') = { ) }`
  * **(iii) Predictive Parsing Table `M`:**

| Nonterminal | `(` | `)` | `a` | `,` | `$` |
| :-: | :-: | :-: | :-: | :-: | :-: |
| **`S`** | `S -> (L)` | | `S -> a` | | |
| **`L`** | `L -> S L'` | | `L -> S L'` | | |
| **`L'`** | | `L' -> ε` | | `L' -> , S L'` | |

  * **(iv) Justify LL(1):** Since **no cell has more than one production**, the grammar is **LL(1)**.

* **Grader Keywords:** **`FIRST(X)`**, **`FOLLOW(A)`**, **Endmarker (`$`)**, **Predictive Parsing Table `M[A, a]`**, **At Most One Entry (No Multiple Definitions)**.
* **Memory Hook:** **FIRST** looks at the **head** of RHS; **FOLLOW** looks **behind** `A` (and runs to the parent's `FOLLOW` if the tail vanishes to `ε`).

---

### Q3. Ambiguous Grammar (Show & Eliminate)
* **Frequency:** **4/5 papers** (Model Q3, Jun 2022 Q13a, Jun 2023 Q14a, Apr 2025 Q4 & Q13a — **3–7 marks**)

* **Exam-Ready Answer:**
  * **Definition:** A CFG is **ambiguous** if there exists at least one string with **two or more distinct parse trees** (equivalently, two distinct leftmost derivations or two rightmost derivations).
  * **Example Proof:** `E -> E + E | E * E | id` for string **`id + id * id`**:
    * **Tree 1** (`+` at root, `*` lower → `(id + id * id)`): `id + (id * id)`
    * **Tree 2** (`*` at root, `+` lower): `(id + id) * id`
    * Two distinct parse trees ⇒ **Ambiguous**.
  * **Eliminating Ambiguity (Enforce Precedence & Left-Associativity):**
    * Lower-precedence operator goes highest (`E`), higher-precedence operator goes deeper (`T`), base items at bottom (`F`):
      * `E -> E + T | T`
      * `T -> T * F | F`
      * `F -> (E) | id`

* **Grader Keywords:** **Two Distinct Parse Trees**, **Two Leftmost/Rightmost Derivations**, **Operator Precedence**, **Associativity**.

---

### Q4. Recursive Descent Parsing (Drawbacks & Procedure)
* **Frequency:** **4/5 papers** (Model Q13a & Q14a/b, Jun 2022 Q13b, May 2024 Q13b, Apr 2025 Q14b — **4–8 marks**)

* **Exam-Ready Answer:**
  * **Definition:** A **top-down parser** made of a set of recursive procedures, one for each nonterminal, using **backtracking** if multiple productions exist.
  * **Drawbacks / Challenges:**
    1. **Infinite loop** on **left-recursive** grammars (`A -> Aα`).
    2. **Backtracking** is slow (exponential time) and requires restoring input pointer / side effects.
    3. Fails to pick the right production early unless **left-factored**.
  * **Procedure Template (`S -> iCtSS' | a`, `S' -> eS | ε`, `C -> b`)** *(May 2024 Q13b)*:
```c
void S() {
    if (lookahead == 'i') {
        match('i'); C(); match('t'); S(); S_dash();
    } else if (lookahead == 'a') {
        match('a');
    } else error();
}
void S_dash() {
    if (lookahead == 'e') {
        match('e'); S();
    } // else epsilon: do nothing
}
void C() { match('b'); }
```

* **Grader Keywords:** **Top-Down**, **Recursive Procedures per Nonterminal**, **Backtracking**, **Left Recursion Infinite Loop**, **`match()`**, **`lookahead`**.

---

### Step 3: Rapid-Fire Check (Module 2)
1. **(3 Marks)** Remove left recursion from: `A -> Aab | Ac | d`
2. **(4 Marks)** Compute `FIRST` and `FOLLOW` for: `S -> aB | c`, `B -> bB | ε`
3. **(3 Marks)** List **2 drawbacks** of Recursive Descent Parsing and define an **ambiguous grammar**.

---

## Step 2: Module 3 — Part A High-ROI Survival Kit
*(Bottom-Up Parsing — Target: 6–11 Easy Marks without 35-min CLR/LALR tables)*

### Q1. Shift-Reduce Parser Actions & Conflicts
* **Frequency:** **5/5 papers** (Model Q6, Jun 2022 Q6, Jun 2023 Q6 & Q15a, May 2024 Q6 & Q16b, Apr 2025 Q15b — **3–7 marks**)

* **Exam-Ready Answer:**
  * **4 Possible Actions of a Shift-Reduce Parser:**
    1. **Shift:** Push the next input symbol onto the top of the stack.
    2. **Reduce:** Replace a **handle** on top of the stack (matching RHS of a production) with the LHS nonterminal.
    3. **Accept:** Announce successful completion of parsing (stack has `$S`, input at `$`).
    4. **Error:** Discover a syntax error and call an error-recovery routine.
  * **2 Parsing Conflicts (SLR / LR(0)):**
    1. **Shift-Reduce (SR) Conflict:** Parser cannot decide whether to **shift** the next input symbol or **reduce** the current handle (e.g., dangling `if-then-else`, or `S -> L = R | R`, `R -> L` on lookahead `=`).
    2. **Reduce-Reduce (RR) Conflict:** Parser has two valid completed productions on stack and cannot decide **which one to reduce by** (e.g., `A -> id` and `B -> id`).

* **Grader Keywords:** **Shift**, **Reduce**, **Accept**, **Error**, **Shift-Reduce (SR) Conflict**, **Reduce-Reduce (RR) Conflict**.

---

### Q2. Viable Prefixes, Handles & Handle Pruning
* **Frequency:** **3/5 papers** (Jun 2022 Q5 & Q15b, May 2024 Q15b — **3–6 marks**)

* **Exam-Ready Answer:**
  * **Handle:** A substring of a right-sentential form that matches the RHS of a production and whose reduction to the LHS represents **one step along the reverse of a rightmost derivation**.
  * **Handle Pruning:** The bottom-up process of repeatedly locating a **handle** and reducing it to its LHS nonterminal until only the start symbol `S` remains.
  * **Viable Prefix:** Any prefix of a **right-sentential form** that does not extend past the right end of its handle (i.e., valid prefixes that can appear on a shift-reduce parser's stack).

* **Grader Keywords:** **Right-Sentential Form**, **Reverse of Rightmost Derivation**, **Handle Pruning**, **Viable Prefix**.

---

### Q3. Compare Bottom-Up Parsers (SLR vs LALR vs CLR)
* **Frequency:** **3/5 papers** (Model Q5, Jun 2023 Q5 — **3 marks**)

* **Exam-Ready Answer:**

| Feature | SLR(1) | LALR(1) | CLR(1) / Canonical LR |
| :--- | :--- | :--- | :--- |
| **Items Used** | **LR(0) items** | **LR(1) items** (merged cores) | **LR(1) items** (with lookahead) |
| **Table Size (States)** | Smallest (= LALR) | **Same as SLR** (merged states) | **Largest** (many states) |
| **Parsing Power** | Weakest (`SLR ⊂ LALR`) | Intermediate (`LALR ⊂ CLR`) | **Most powerful** |
| **Conflict Risk** | Most SR/RR conflicts | Merging can cause **RR conflicts** (never SR) | Fewest conflicts |

* **Grader Keywords:** **LR(0) vs LR(1) Items**, **Lookahead**, **Merged Cores**, **`SLR(1) ⊂ LALR(1) ⊂ CLR(1)`**, **RR Conflict on Merge**.

---

### Q4. Operator Grammar & Operator Precedence
* **Frequency:** **2/5 papers** (May 2024 Q5, Apr 2025 Q6 — **3 marks**)

* **Exam-Ready Answer:**
  * **Operator Grammar:** A Context-Free Grammar satisfying **two conditions**:
    1. **No `ε`-productions** (no production has `ε` on RHS).
    2. **No two adjacent nonterminals** appear on the RHS of any production.
  * *Example:* `E -> E + E | E * E | id` **is** an operator grammar. (`E -> E A E` is **not**, because `E` and `A` are adjacent.)

* **Grader Keywords:** **No `ε`-Productions**, **No Adjacent Nonterminals**.

---

### Step 3: Rapid-Fire Check (Module 3 Part A)
1. **(3 Marks)** List the **4 actions** of a shift-reduce parser and explain **SR vs RR conflict**.
2. **(3 Marks)** Differentiate **CLR** and **LALR** parsers on item type, table size, and conflict risk.
3. **(3 Marks)** State the **two rules** of an **operator grammar**. Is `S -> AB | a`, `A -> a`, `B -> b` an operator grammar? Why?
