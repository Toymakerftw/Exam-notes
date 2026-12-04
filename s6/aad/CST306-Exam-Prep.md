# CST306: Algorithm Analysis and Design — 80/20 Pass-Mark Exam Prep

> **Target:** Guaranteed Pass Mark (**40/100**) + Safety Buffer (**55–65/100**) in minimum study time.
>
> **Sources Analyzed:**
> - Syllabus & Model QP: [ALGORITHM ANALYSIS And DESIGN.pdf](ALGORITHM%20ANALYSIS%20And%20DESIGN.pdf)
> - Valuation Key: [CST306-DRAFT SCHEME.pdf](PYQ/CST306-DRAFT%20SCHEME.pdf)
> - PYQs (+ Solved Booklets): [June 2022](PYQ/CST306%20ALGORITHM%20ANALYSIS%20AND%20DESIGN,%20JUNE%202022.pdf) ([Solved QP1](PYQ/QP1.pdf)) | [May 2023](PYQ/CST306%20ALGORITHM%20ANALYSIS%20AND%20DESIGN,%20MAY%202023.pdf) ([Solved QP2](PYQ/QP2.pdf)) | [June 2023](PYQ/CST306%20ALGORITHM%20ANALYSIS%20AND%20DESIGN,%20JUNE%202023.pdf) ([Solved QP3](PYQ/QP3.pdf)) | [January 2024](PYQ/CST306%20ALGORITHM%20ANALYSIS%20AND%20DESIGN,%20JANUARY%202024.pdf) ([Solved QP4](PYQ/QP4.pdf)) | [MEC Series 1](PYQ/AAD%20MEC%20Series%201.pdf) | [MEC Series 2](PYQ/AAD%20MEC%20Series%202.pdf)

---

## Step 1: Pass-Mark Strategy & Frequency Analysis

**Exam Blueprint (100 Marks | 3 Hours):**
* **Part A:** 10 compulsory × 3 marks = **30 marks** (2 Qs per module)
* **Part B:** 5 modules × 14 marks (1 out of 2 per module) = **70 marks**
* **Pass Mark:** **40/100** (Target with safety buffer: **55–65/100**)

### 1. The 80/20 List: Top ~20% Topics = 60–70% of Exam Marks

These **10 topics** appeared in **5/5 official KTU papers** (Model, Jun 2022, May 2023, Jun 2023, Jan 2024) and cover **65–75 marks** in every paper:

| Rank | Module | High-Frequency Topic | Papers Appeared | Typical Marks / Paper |
| :-: | :-: | :--- | :---: | :---: |
| 1 | **M1** | **Asymptotic Notations (`O`, `Ω`, `Θ`) + Graphs + Master's Theorem** | **5/5** | 9–11 |
| 2 | **M1** | **Recursion Tree / Iteration Method + Best/Worst/Avg Case** | **5/5** | 10–14 |
| 3 | **M3** | **Fractional Knapsack** + **2-Way Merge Sort** (`[15,12,14,17,11,13,12,16]`) | **5/5** | 14–17 |
| 4 | **M3** | **Dijkstra's / Kruskal's Algorithm** + **D&C / Greedy Control Abstractions** | **5/5** | 10–14 |
| 5 | **M5** | **Las Vegas vs Monte Carlo + Randomized Quicksort** | **5/5** | 14–17 |
| 6 | **M5** | **Bin Packing (First Fit / FFD)** + **P / NP / NP-Complete (Clique / Vertex Cover)** | **5/5** | 10–13 |
| 7 | **M2** | **AVL Tree Rotations (LL, RR, LR, RL)** + **Disjoint Sets (`MakeSet/Union/Find`)** | **5/5** | 10–14 |
| 8 | **M2** | **BFS / DFS Traversals (Complexity + Edge Types) + Topological Sort / SCC** | **5/5** | 10–14 |
| 9 | **M4** | **Floyd-Warshall (`O(n³)`)** + **4-Queens Backtracking State Space Tree** | **5/5** | 11–14 |
| 10 | **M4** | **Matrix Chain Multiplication (`m`/`s` tables)** + **Backtracking vs B&B** | **5/5** | 8–12 |

### 2. Module Ranking (Easiest & Highest-Scoring → Hardest / Slowest)

| Priority | Module | Effort vs. Marks | Why This Rank? |
| :-: | :--- | :--- | :--- |
| **#1** | **Module 1** *(Algorithm Analysis)* | **Lowest Effort / Highest ROI** | Pure formulas & short proofs. **Master's Theorem** is literally Q2 every year (3m); **Big-O/Ω/Θ + Recursion Tree (`T(n)=T(n/3)+T(2n/3)+cn`) + Linear/Binary/Insertion Sort cases** lock in **17–20 marks**. |
| **#2** | **Module 3** *(D&C and Greedy)* | **Low Effort / Very High ROI** | Standard, short, deterministic algorithms: **Merge Sort**, **Fractional Knapsack** (sort by `p/w`), **Kruskal's**, **Dijkstra's**, plus **Control Abstractions** & **Strassen** in Part A → **17–20 marks**. |
| **#3** | **Module 5** *(Complexity Theory)* | **Low-Medium Effort / High ROI** | Pure theory + fixed templates! **Las Vegas vs Monte Carlo + Randomized Quicksort** is a recurring 14-mark question; **Bin Packing (First Fit / FFD)** + **P/NP + Clique or Vertex Cover proof** repeats every paper → **17–20 marks**. |
| **#4** | **Module 2** *(AVL, Disjoint Sets, Graphs)* | **Medium Effort / Trace-Heavy** | **AVL Rotations**, **BFS/DFS**, **Topological Sort**, **SCC**, and **Disjoint Sets** are straightforward once practiced, just take careful step-by-step tracing → **14–17 marks**. |
| **#5** | **Module 4** *(DP, Backtracking, B&B)* | **Highest Calculation Time** | **TSP Branch & Bound** reduced-cost matrices take 25+ mins and are error-prone. **Smart shortcut:** Master **Floyd-Warshall (`O(n³)`) + 4-Queens State Space Tree + Matrix Chain Multiplication** and skip heavy TSP B&B if short on time → **11–14 marks**. |

### 3. Minimum Mastery Plan to Guarantee Pass (+ Safety Buffer)

* **Core Plan (3 Modules: M1 + M3 + M5):**
  * Part B: 3 × 14 = **42 marks**
  * Part A: 6 × 3 = **18 marks**
  * **Ceiling: 60/100** (even at 70% accuracy → **42+/100**, safe pass).
* **Safety Buffer (+ M2 Basics + M4 Floyd-Warshall & 4-Queens):**
  * Add **AVL Rotations + BFS/DFS + Topological Sort + Disjoint Sets** (**+10–14 marks**) and **Floyd-Warshall + 4-Queens + B&B vs Backtracking** (**+11–14 marks**).
  * **Safe Target: 60–75/100** without wasting time on long TSP Branch & Bound matrices.

---

## Step 2: Module 1 — High-Frequency PYQ Answer Bank
*(Introduction to Algorithm Analysis — Target: 17–20 Marks)*

### Q1. Asymptotic Notations (`O`, `Ω`, `Θ`, `o`, `ω`) + Graphical Illustration & Proofs
* **Frequency:** **5/5 papers** (Model Q1 & Q11a, Jun 2022 Q1 & Q12b, May 2023 Q1 & Q11a, Jun 2023 Q1 & Q11a, Jan 2024 Q11b — **8–10 marks**)

* **Exam-Ready Answer:**

| Notation | Meaning | Formal Definition (∃ positive constants $c, c_1, c_2, n_0$) |
| :-: | :--- | :--- |
| **Big-Oh ($O$)** | **Upper Bound** (Worst-case ceiling) | $f(n) = O(g(n))$ iff $0 \le f(n) \le c \cdot g(n)$ for all $n \ge n_0$. |
| **Big-Omega ($\Omega$)** | **Lower Bound** (Best-case floor) | $f(n) = \Omega(g(n))$ iff $0 \le c \cdot g(n) \le f(n)$ for all $n \ge n_0$. |
| **Big-Theta ($\Theta$)** | **Tight Bound** (Same order) | $f(n) = \Theta(g(n))$ iff $c_1 g(n) \le f(n) \le c_2 g(n)$ for all $n \ge n_0$. |
| **Little-oh ($o$)** | **Strict Upper Bound** | $\lim_{n \to \infty} \frac{f(n)}{g(n)} = 0$ (holds for *every* $c > 0$). |
| **Little-omega ($\omega$)** | **Strict Lower Bound** | $\lim_{n \to \infty} \frac{f(n)}{g(n)} = \infty$. |

* **Graphs to Draw (Label axes: $n$ horizontal, Time/Value vertical; mark $n_0$):**
```text
Big-O: f(n) <= c*g(n)      Big-Omega: f(n) >= c*g(n)     Big-Theta: sandwiched
  ^        c*g(n)            ^        f(n)                 ^       c2*g(n)
  |       /                  |       /                     |      / f(n)
  |      / f(n)              |      / c*g(n)               |     / / c1*g(n)
  |  ---/----                |  ---/----                   |  --/-/--
  +----n0--------> n         +----n0--------> n            +---n0------> n
```
* **Quick 3-Mark Proof Template:** *Prove $3n^3 + 2n^2 + 3 = O(n^3)$* *(Jun 2022 Q1)*:
  * $3n^3 + 2n^2 + 3 \le 3n^3 + 2n^3 + 3n^3 = 8n^3$ for all $n \ge 1$.
  * Choose **$c = 8, n_0 = 1$** → $f(n) \le c \cdot n^3 \ \forall n \ge n_0$ ⇒ **$f(n) = O(n^3)$**.

* **Growth Order (Lowest → Highest):** $2^{100} < \log n < \log(n^3) < n^{0.3} < 2^{\log n} (=n) < n^2 \log n < n^3 < 2^n < n^n$.

* **Grader Keywords:** **Upper / Lower / Tight Bound**, **Positive Constants ($c, c_1, c_2, n_0$)**, **$n \ge n_0$**, **Graphical Intersection at $n_0$**.
* **Memory Hook:** **$O$ = Ceiling**, **$\Omega$ = Floor**, **$\Theta$ = Sandwich**; lowercase ($o, \omega$) = **strict** (`<` / `>`, never `=`).

---

### Q2. Master's Theorem (Statement & Problem Solving)
* **Frequency:** **5/5 papers** (Model Q2, Jun 2022 Q2, May 2023 Q2, Jun 2023 Q2, Jan 2024 Q2 — **3 marks EVERY YEAR**)

* **Exam-Ready Answer:**
  * For **$T(n) = aT(n/b) + f(n)$** where $a \ge 1, b > 1$, compare $f(n)$ with **$n^{\log_b a}$**:
    1. **Case 1 (Leaves dominate):** If $f(n) = O(n^{\log_b a - \epsilon})$ for some $\epsilon > 0$ → **$T(n) = \Theta(n^{\log_b a})$**.
    2. **Case 2 (Equal work):** If $f(n) = \Theta(n^{\log_b a} \log^k n)$ ($k \ge 0$) → **$T(n) = \Theta(n^{\log_b a} \log^{k+1} n)$**.
    3. **Case 3 (Root dominates):** If $f(n) = \Omega(n^{\log_b a + \epsilon})$ and $a f(n/b) \le c f(n)$ ($c < 1$) → **$T(n) = \Theta(f(n))$**.
  * **Quick Solved PYQs:**
    * $T(n) = 8T(n/2) + n^2$: $a=8, b=2 \Rightarrow n^{\log_2 8} = n^3$; $f(n)=n^2 = O(n^{3-1})$ → **Case 1:** **$T(n) = \Theta(n^3)$**.
    * $T(n) = 2T(n/2) + n \log n$: $a=2, b=2 \Rightarrow n^{\log_2 2} = n$; $f(n) = n \log^1 n$ ($k=1$) → **Case 2:** **$T(n) = \Theta(n \log^2 n)$**.
    * $T(n) = 4T(n/2) + n^3$: $a=4, b=2 \Rightarrow n^{\log_2 4} = n^2$; $f(n)=n^3 = \Omega(n^{2+1})$ → **Case 3:** **$T(n) = \Theta(n^3)$**.

* **Grader Keywords:** **$a \ge 1, b > 1$**, **$n^{\log_b a}$**, **Regularity Condition ($a f(n/b) \le c f(n)$)**, **Cases 1, 2, 3**.
* **Memory Hook:** Compare **$f(n)$** vs **$n^{\log_b a}$**: Smaller = **Case 1** (pick $n^{\log_b a}$); Equal = **Case 2** (multiply by $\log n$); Larger = **Case 3** (pick $f(n)$).

---

### Q3. Recursion Tree & Iteration Methods
* **Frequency:** **5/5 papers** (Model Q11b & Q12a, Jun 2022 Q11b & Q12a, May 2023 Q11b, Jun 2023 Q12b, Jan 2024 Q11a & Q12b — **7–8 marks**)

* **Exam-Ready Answer — Most Repeated Recurrence: $T(n) = T(n/3) + T(2n/3) + cn$** *(4/5 papers!)*:
```text
Level 0:            cn                          --> sum = cn
                 /      \
Level 1:     cn/3        2cn/3                  --> sum = cn
            /    \       /    \
Level 2: cn/9  2cn/9  2cn/9   4cn/9             --> sum = cn
          ...                  ...
```
  * **Cost per full level** = $cn$.
  * **Longest path to leaf (1):** $n \cdot (2/3)^k = 1 \Rightarrow k = \log_{3/2} n$.
  * **Total Cost:** $T(n) \le cn \cdot \log_{3/2} n \Rightarrow$ **$T(n) = O(n \log n)$** (tight bound $\Theta(n \log n)$).

* **Iteration Method Example: $T(n) = 2T(n/2) + n, \ T(1) = 1$** *(Jun 2022 Q11b, Jan 2024 Q11a)*:
  * $T(n) = 2[2T(n/4) + n/2] + n = 4T(n/4) + 2n$
  * After $k$ steps: $T(n) = 2^k T(n/2^k) + kn$.
  * Stop when $n/2^k = 1 \Rightarrow k = \log_2 n, \ 2^k = n$:
  * $T(n) = n \cdot T(1) + n \log_2 n = n + n \log_2 n \Rightarrow$ **$T(n) = \Theta(n \log n)$**.

* **Grader Keywords:** **Level Cost**, **Tree Height ($\log_{3/2} n$)**, **Unfolding / Substitution**, **Base Case $T(1) = 1$**.

---

### Q4. Best, Worst, and Average Case Complexity (Insertion Sort / Linear Search / Binary Search)
* **Frequency:** **5/5 papers** (Model Q12b, Jun 2022 Q11a, May 2023 Q12a/b, Jun 2023 Q11b & Q12a, Jan 2024 Q12a — **7–9 marks**)

* **Exam-Ready Answer:**

| Algorithm | Best Case | Average Case | Worst Case |
| :--- | :--- | :--- | :--- |
| **Linear Search** | **$O(1)$** (key at index 0) | **$O(n)$** ($\frac{n+1}{2}$ comparisons) | **$O(n)$** (at last index or absent) |
| **Binary Search** | **$O(1)$** (key at `mid`) | **$O(\log n)$** | **$O(\log n)$** (search space halves each step) |
| **Insertion Sort** | **$\Theta(n)$** (already sorted) | **$\Theta(n^2)$** | **$\Theta(n^2)$** (reverse sorted: $\frac{n(n-1)}{2}$ shifts) |

* **Quick Loop-Complexity Rules** *(May 2023 Q12a, Jun 2023 Q11b)*:
  * `for (i=1; i<=n; i+=c)` → **$O(n)$**; nested `i=1..n, j=1..n` → **$O(n^2)$**.
  * `for (i=1; i<=n; i*=c)` or `i/=c` → **$O(\log_c n)$**.

* **Grader Keywords:** **Sorted / Reverse-Sorted Input**, **Equal Probability ($\frac{1}{n}$)**, **Arithmetic Series ($\frac{n(n-1)}{2}$)**, **Halving Search Space**.

---

### Step 3: Rapid-Fire Check (Module 1)
1. **(3 Marks)** Prove that $f(n) = 5n^2 + 3n + 7$ is $O(n^2)$ by finding valid $c$ and $n_0$.
2. **(3 Marks)** Solve using Master's Theorem: (a) $T(n) = 4T(n/2) + n$ (b) $T(n) = 2T(n/2) + n$.
3. **(4 Marks)** State the **Best**, **Average**, and **Worst** case time complexities of **Insertion Sort** with the input condition for Best and Worst cases.

---

## Step 2: Module 3 — High-Frequency PYQ Answer Bank
*(Divide & Conquer and Greedy Strategy — Target: 17–20 Marks)*

### Q1. Control Abstractions (Divide & Conquer and Greedy) + Strassen's Multiplication
* **Frequency:** **5/5 papers** (Model Q5 & Q6, Jun 2022 Q5 & Q6, May 2023 Q5 & Q16b, Jun 2023 Q5 & Q6, Jan 2024 Q5 & Q15a — **6–10 marks**)

* **Exam-Ready Answer:**
  * **1) Divide & Conquer Control Abstraction:**
```text
Algorithm DandC(P) {
    if Small(P) then return S(P);
    else {
        divide P into smaller subproblems P1, P2, ..., Pk;
        return Combine(DandC(P1), DandC(P2), ..., DandC(Pk));
    }
}
```
  * **2) Greedy Control Abstraction:**
```text
Algorithm Greedy(a, n) {
    solution = empty;
    for i = 1 to n do {
        x = Select(a);                  // pick best local candidate
        if Feasible(solution, x) then
            solution = Union(solution, x);
    }
    return solution;
}
```
  * **3) Strassen's Matrix Multiplication:**
    * Ordinary D&C uses **8** recursive multiplications: $T(n) = 8T(n/2) + \Theta(n^2) = \mathbf{\Theta(n^3)}$.
    * Strassen uses only **7** multiplications ($P_1 \dots P_7$) and **18** additions/subtractions:
      * **Recurrence:** **$T(n) = 7T(n/2) + \Theta(n^2)$** → **Complexity:** **$\Theta(n^{\log_2 7}) \approx \Theta(n^{2.81})$** (faster than $O(n^3)$).
    * *If $n$ is not a power of 2* *(Jan 2024 Q5)*: **Pad rows and columns with zeros** up to the next power of 2 ($2^k \times 2^k$).

* **Grader Keywords:** **`Small(P)` / `Combine()`**, **`Select()` / `Feasible()` / `Union()`**, **7 Multiplications vs 8**, **$T(n) = 7T(n/2) + \Theta(n^2)$**, **$\Theta(n^{2.81})$**, **Zero Padding**.
* **Memory Hook:** D&C = **Divide-Solve-Combine**; Greedy = **Select-Feasible-Union**; Strassen swaps **1 multiply** for extra **adds** ($8 \to 7$).

---

### Q2. Fractional Knapsack Problem (Greedy Algorithm & Numerical)
* **Frequency:** **5/5 papers** (Model Q15, Jun 2022 Q16a, May 2023 Q6 & Q16b, Jun 2023 Q15b, Jan 2024 Q15a & Q16a — **7–14 marks**)

* **Exam-Ready Answer:**
  * **Algorithm (`GreedyKnapsack(m, n)`):**
    1. Compute profit-to-weight ratio **$r_i = p_i / w_i$** for each item.
    2. **Sort items in descending order** of $p_i / w_i$.
    3. Initialize $x[1..n] = 0$, remaining capacity $U = m$.
    4. Loop $i = 1$ to $n$: if $w_i > U$ break; set $x[i] = 1$, $U = U - w_i$.
    5. If $i \le n$, take fraction **$x[i] = U / w_i$**.
  * **Time Complexity:** **$O(n \log n)$** (dominated by sorting).

* **Solved PYQ Example** *(Jun 2022 Q16a)*: $n = 3$, Capacity $M = 20$, $W = (18, 15, 10)$, $P = (25, 24, 15)$.
  1. Compute $P_i/W_i$: Item 1 = $25/18 = 1.39$; **Item 2 = $24/15 = 1.60$**; **Item 3 = $15/10 = 1.50$**.
  2. Sorted order by $P_i/W_i$: **Item 2 → Item 3 → Item 1**.
  3. Load **Item 2**: $x_2 = 1$, weight used = 15, remaining = 5, Profit = 24.
  4. Load **Item 3**: $x_3 = 5/10 = 0.5$, weight used = 5, remaining = 0, Profit = $0.5 \times 15 = 7.5$.
  5. **Optimal Solution:** $X = (0, 1, 0.5)$, **Total Profit = $24 + 7.5 = 31.5$**.

* **Grader Keywords:** **Profit-to-Weight Ratio ($p_i/w_i$)**, **Descending Order**, **Fractional Inclusion ($U / w_i$)**, **$O(n \log n)$**.
* **Memory Hook:** Always buy the **highest value per kg ($p/w$)** first!

---

### Q3. 2-Way Merge Sort (Algorithm, Complexity & Trace)
* **Frequency:** **5/5 papers** (Model Q16a, Jun 2022 Q15a, May 2023 Q15a, Jun 2023 Q15a, Jan 2024 Q15b — **7 marks**)

* **Exam-Ready Answer:**
  * **Algorithm:**
    1. `MergeSort(A, low, high)`: If `low < high`, find `mid = (low + high)/2`; recursively call `MergeSort(A, low, mid)` and `MergeSort(A, mid+1, high)`; call `Merge(A, low, mid, high)`.
    2. `Merge`: Uses a temporary array to compare elements from both sorted halves and copy the smaller one back in sorted order.
  * **Recurrence & Complexity:** **$T(n) = 2T(n/2) + cn$** → Best, Average, Worst = **$\Theta(n \log n)$**; Space = **$O(n)$**.

* **Repeated Trace Example `[15, 12, 14, 17, 11, 13, 12, 16]`** *(Jun 2022 Q15a, Jan 2024 Q15b, MEC Series 2)*:
```text
Divide:      [15, 12, 14, 17, 11, 13, 12, 16]
                /                        \
        [15, 12, 14, 17]          [11, 13, 12, 16]
          /          \              /          \
     [15, 12]     [14, 17]     [11, 13]     [12, 16]
      /    \       /    \       /    \       /    \
    [15]  [12]   [14]  [17]   [11]  [13]   [12]  [16]
Merge: \    /       \    /       \    /       \    /
     [12, 15]     [14, 17]     [11, 13]     [12, 16]
          \          /              \          /
        [12, 14, 15, 17]          [11, 12, 13, 16]
                \                        /
             [11, 12, 12, 13, 14, 15, 16, 17]
```

* **Grader Keywords:** **Divide at `mid`**, **Two-Pointer `Merge()`**, **$T(n) = 2T(n/2) + cn$**, **$\Theta(n \log n)$**, **Auxiliary Space $O(n)$**.

---

### Q4. Kruskal's MST & Dijkstra's Shortest Path
* **Frequency:** **5/5 papers** (Model Q16b, Jun 2022 Q15b & Q16b, May 2023 Q15b & Q16a, Jun 2023 Q16a/b, Jan 2024 Q16b — **7–14 marks**)

* **Exam-Ready Answer — Kruskal's Algorithm (Minimum Cost Spanning Tree):**
  * **Steps:**
    1. Initialize each vertex as a single-element set via `MakeSet(v)`.
    2. **Sort all edges $E$ in non-decreasing order** of weight.
    3. For each edge $(u, v)$ in sorted order: if `FindSet(u) != FindSet(v)` (no cycle), add $(u, v)$ to MST and call `Union(u, v)`.
    4. Stop when MST has **$V - 1$ edges**.
  * **Time Complexity:** **$O(E \log E)$** (or $O(E \log V)$) due to edge sorting.

* **Exam-Ready Answer — Dijkstra's Algorithm (Single-Source Shortest Path, non-negative weights):**
  * **Steps:**
    1. Set `dist[source] = 0`, `dist[v] = ∞` for all other vertices; mark all unvisited (put in Min-Priority Queue `Q`).
    2. While `Q` is not empty: extract vertex `u` with **minimum `dist[u]`**.
    3. **Relaxation:** For each neighbor `v` of `u`, if `dist[u] + w(u, v) < dist[v]`, update `dist[v] = dist[u] + w(u, v)`.
  * **Time Complexity:**
    * Using **Binary Min-Heap:** **$O((V + E) \log V)$** (or $O(E \log V)$ for connected graphs).
    * Using **Array / Adjacency Matrix:** **$O(V^2)$**.

* **Grader Keywords:** **`MakeSet` / `FindSet` / `Union`**, **Cycle Avoidance**, **$V-1$ Edges**, **$O(E \log E)$**, **Edge Relaxation (`d[u] + w(u,v) < d[v]`)**, **Non-Negative Weights**, **$O((V+E) \log V)$**.
* **Memory Hook:** **Kruskal** = Sort **edges** + skip cycles; **Dijkstra** = Pick **closest** unvisited node + **relax** neighbors.

---

### Step 3: Rapid-Fire Check (Module 3)
1. **(3 Marks)** Write the **recurrence relation** and **time complexity** of Strassen's matrix multiplication. Why is it faster than normal D&C?
2. **(4 Marks)** Solve Fractional Knapsack for $M = 10$, $W = (4, 6, 5)$, $P = (12, 12, 10)$. Give optimal fraction vector and max profit.
3. **(3 Marks)** State the time complexity of **Kruskal's** algorithm and **Dijkstra's** algorithm (with binary heap). Which key condition must edge weights satisfy for Dijkstra?

---

## Step 2: Module 5 — High-Frequency PYQ Answer Bank
*(Introduction to Complexity Theory — Target: 17–20 Marks)*

### Q1. Complexity Classes (`P`, `NP`, `NP-Complete`, `NP-Hard`) & Tractability
* **Frequency:** **5/5 papers** (Model Q9, Jun 2022 Q9, Jun 2023 Q9, Jan 2024 Q9 — **3 marks**)

* **Diagram to Draw:**
```text
    +---------------------------------+
    |           NP-Hard               |
    |     +---------------------+     |
    |     |    NP-Complete      |     |
+---+-----+---------------------+-----+---+
|   |  P  |                     |     |   |
|   +-----+         NP          |     |   |
+-----------------------------------------+
```

* **Exam-Ready Answer:**
  * **Tractable vs Intractable:** Tractable problems can be solved in **polynomial time** ($O(n^k)$, e.g., Sorting); intractable problems require **super-polynomial/exponential time** (e.g., TSP, Clique).
  * **P:** Decision problems **solvable** in **polynomial time** by a deterministic Turing machine (e.g., Shortest Path, MST).
  * **NP:** Decision problems whose solution (certificate) can be **verified** in **polynomial time** (note: $P \subseteq NP$).
  * **NP-Hard:** Problems at least as hard as every problem in NP (every $L \in NP$ reduces to it in polynomial time: $L \le_p H$); need not be in NP.
  * **NP-Complete (NPC):** Problems that are **both in NP and NP-Hard** (e.g., SAT, Clique, Vertex Cover).

* **Grader Keywords:** **Polynomial Time Solvable (P)**, **Polynomial Time Verifiable (NP)**, **Polynomial Reduction ($\le_p$)**, **NP $\cap$ NP-Hard = NP-Complete**.

---

### Q2. NP-Completeness Proofs: CLIQUE & VERTEX COVER
* **Frequency:** **5/5 papers** (Model Q19b, Jun 2022 Q19a, May 2023 Q20b, Jun 2023 Q19b, Jan 2024 Q20b — **7 marks**)

* **Exam-Ready Answer — A) Prove CLIQUE is NP-Complete** *(Model, Jun 2022, Jun 2023)*:
  1. **CLIQUE $\in$ NP (Polynomial Verifier):** Given $G=(V, E)$, $k$, and certificate $V' \subseteq V$ of size $k$, verify in $O(k^2)$ time that every pair $(u, v) \in V'$ has an edge $(u, v) \in E$.
  2. **CLIQUE is NP-Hard (`3-CNF-SAT <=p CLIQUE`):**
     * Given a 3-CNF formula $\Phi = C_1 \land C_2 \land \dots \land C_k$ with $k$ clauses, each having 3 literals $(l_{r1} \lor l_{r2} \lor l_{r3})$:
     * Create 3 vertices $v_{r1}, v_{r2}, v_{r3}$ for each clause $C_r$.
     * Add an edge between $v_{ri}$ and $v_{sj}$ iff:
       1. They belong to **different clauses** ($r \ne s$), AND
       2. Their literals are **consistent** ($l_{ri} \ne \neg l_{sj}$).
     * Construction takes polynomial time; $\Phi$ is satisfiable **iff** $G$ has a **$k$-clique**.
  3. **Conclusion:** CLIQUE is in NP and NP-Hard ⇒ **NP-Complete**.

* **Exam-Ready Answer — B) Prove VERTEX COVER is NP-Complete** *(May 2023, Jan 2024)*:
  1. **VERTEX COVER $\in$ NP:** Given $G=(V, E)$, $k$, and certificate $V' \subseteq V$ of size $k$, check in $O(|V| + |E|)$ time that every edge $(u, v) \in E$ has $u \in V'$ or $v \in V'$.
  2. **VERTEX COVER is NP-Hard (`CLIQUE <=p VERTEX COVER`):**
     * Given instance $\langle G=(V, E), k \rangle$ of CLIQUE, construct the **complement graph** $\overline{G} = (V, \overline{E})$ in polynomial time (where $(u,v) \in \overline{E} \iff (u,v) \notin E$).
     * **$G$ has a clique of size $k$ $\iff$ $\overline{G}$ has a vertex cover of size $|V| - k$** (because $V - V'$ has no missing edges inside $V'$).
  3. **Conclusion:** VERTEX COVER is in NP and NP-Hard ⇒ **NP-Complete**.

* **Grader Keywords:** **Certificate**, **Polynomial-Time Verifier**, **Polynomial Reduction ($\le_p$)**, **3-CNF-SAT $\le_p$ CLIQUE**, **Complement Graph $\overline{G}$**, **Size $|V| - k$**.
* **Memory Hook:** **Clique** = **3-SAT** (connect different non-conflicting clauses); **Vertex Cover** = **Complement $\overline{G}$** of Clique ($|V|-k$).

---

### Q3. Randomized Algorithms (Las Vegas vs Monte Carlo) & Randomized Quicksort
* **Frequency:** **5/5 papers** (Model Q20a/b, Jun 2022 Q10, Q19b & Q20b, May 2023 Q19a & Q20a, Jun 2023 Q20a/b, Jan 2024 Q19a/b — **14–17 marks**)

* **Exam-Ready Answer — Advantages & Types:**
  * **Advantage over Deterministic:** Eliminates **worst-case adversarial inputs** (e.g., sorted array in Quicksort), simpler logic, and better **expected running time**.

| Feature | Las Vegas Algorithm | Monte Carlo Algorithm |
| :--- | :--- | :--- |
| **Output Correctness** | **Always 100% correct**. | **May be incorrect** with small bounded probability. |
| **Running Time** | **Random / Unbounded** (fast on average). | **Deterministic / Fixed** (bounded steps). |
| **Example** | **Randomized Quicksort** | Karger's Min-Cut / Primality Testing |

* **Randomized Quicksort & Expected Time Analysis:**
  * **Algorithm (`RandomizedQuickSort(A, low, high)`):**
    1. If `low < high`:
    2. Pick a **random index `r` uniformly** from `[low .. high]` and swap `A[r]` with `A[high]`.
    3. Call standard `Partition(A, low, high)` to get pivot index `q`.
    4. Recursively sort `A[low .. q-1]` and `A[q+1 .. high]`.
  * **Expected Running Time Analysis:**
    * *Central-Pivot Intuition (KTU Notes):* A pivot is "good/central" if both partitions have size $\ge n/4$ (happens with probability **$1/2$**, so expected **2 random picks** give a central pivot in $O(n)$ time).
    * Recurrence for central split: $T(n) \le T(n/4) + T(3n/4) + cn$ → solves to **$O(n \log n)$** expected time (worst-case remains $O(n^2)$, but independent of input order!).

* **Grader Keywords:** **Worst-Case Input Avoidance**, **Las Vegas (Always Correct, Random Time)**, **Monte Carlo (Bounded Time, Probabilistic Answer)**, **Uniform Random Pivot**, **Expected Time $O(n \log n)$**.
* **Memory Hook:** **Las Vegas** = You never leave with a wrong answer (you just gamble on **how long** it takes); **Monte Carlo** = Fixed time limit, gamble on **correctness**.

---

### Q4. Approximation Algorithms: Bin Packing & Graph Coloring
* **Frequency:** **5/5 papers** (Model Q10 & Q19a, Jun 2022 Q20a, May 2023 Q9, Q10 & Q19b, Jun 2023 Q10 & Q19a, Jan 2024 Q10 & Q20a — **7–10 marks**)

* **Exam-Ready Answer:**
  * **Approximation Algorithm:** Used for **NP-Hard optimization problems** to find a **near-optimal** solution in **polynomial time** with a guaranteed bound (**approximation ratio $\rho$**).
  * **Bin Packing Problem:** Given $n$ items of sizes $s_1, \dots, s_n \in (0, 1]$ (or capacity $C$), pack all items into the **minimum number of unit-capacity bins**.
    * **First Fit (FF):** Place each item in the **first (lowest-indexed) bin** that has enough remaining space; open a new bin only if none fits.
    * **First Fit Decreasing (FFD):** **Sort items in decreasing order** of size, then apply **First Fit**.
    * **Time Complexity:** $O(n^2)$ (or $O(n \log n)$ using a segment tree).
    * **Approximation Ratio:**
      * **First Fit:** Uses at most **$2 \cdot OPT$** bins (**Approximation Ratio = $2$**).
      * **First Fit Decreasing:** Uses at most **$\frac{11}{9} OPT + \frac{6}{9}$** bins.
  * **Graph Coloring Problem** *(May 2023 Q10, Jun 2023 Q10, Jan 2024 Q10 — 3m)*:
    * Assign colors to vertices of $G=(V, E)$ such that **no two adjacent vertices share the same color**, using the **minimum number of colors** (called the **chromatic number $\chi(G)$**).

* **Grader Keywords:** **Near-Optimal in Polynomial Time**, **First Fit (FF)**, **First Fit Decreasing (FFD)**, **Approximation Ratio = 2** (for FF), **Chromatic Number $\chi(G)$**.

---

### Step 3: Rapid-Fire Check (Module 5)
1. **(3 Marks)** Differentiate **Las Vegas** and **Monte Carlo** algorithms with one example each.
2. **(4 Marks)** Outline the **2 steps** to prove **Vertex Cover** is **NP-Complete** (name the problem reduced from and the graph transformation).
3. **(3 Marks)** Apply **First Fit Decreasing** to pack items `{5, 7, 5, 2, 4, 2, 5, 1, 6}` into bins of **capacity 10**. How many bins are needed?

---

## Step 2: Module 2 — High-Frequency PYQ Answer Bank
*(Advanced Data Structures & Graph Algorithms — Target: 14–17 Marks)*

### Q1. AVL Trees (Definition, Advantage & 4 Rotations)
* **Frequency:** **5/5 papers** (Model Q14, Jun 2022 Q13b, May 2023 Q13b & Q14b, Jun 2023 Q3 & Q13a, Jan 2024 Q4 — **7–14 marks**)

* **Exam-Ready Answer:**
  * **Definition:** A **self-balancing Binary Search Tree (BST)** where every node has a **Balance Factor ($BF = \text{height}(\text{left}) - \text{height}(\text{right})$)** in **$\{-1, 0, +1\}$**.
  * **Advantage over BST:** Standard BST can skew to **$O(n)$** height; AVL guarantees height **$O(\log n)$**, so search, insert, and delete always run in **$O(\log n)$**.
  * **4 Rotations (Applied at the lowest unbalanced node $Z$ with $|BF| = 2$):**
    1. **LL Rotation (Right Rotate):** Inserted in **Left** subtree of **Left** child → single **Right** rotation.
    2. **RR Rotation (Left Rotate):** Inserted in **Right** subtree of **Right** child → single **Left** rotation.
    3. **LR Rotation (Double):** Inserted in **Right** subtree of **Left** child → **Left rotate child**, then **Right rotate $Z$**.
    4. **RL Rotation (Double):** Inserted in **Left** subtree of **Right** child → **Right rotate child**, then **Left rotate $Z$**.
```text
LL (Right Rotate):      RR (Left Rotate):       LR (L then R):         RL (R then L):
    Z(+2)                   Z(-2)                  Z(+2)                  Z(-2)
   /                       / \                    /                      / \
  Y(+1)    -->   Y        T1  Y(-1)  -->   Y     Y(-1)   -->   X        T1  Y(+1)  -->   X
 /              / \            \          / \     \           / \          /            / \
X              X   Z            X        Z   X     X         Y   Z        X            Z   Y
```

* **Grader Keywords:** **Balance Factor $\{-1, 0, +1\}$**, **Height $O(\log n)$**, **Single Rotations (LL, RR)**, **Double Rotations (LR, RL)**.
* **Memory Hook:** Look at the **2-step path** from unbalanced node $Z$ toward the inserted node: `L-L` = pull Right; `R-R` = pull Left; `L-R` / `R-L` = straighten first, then pull!

---

### Q2. Disjoint Set Operations (`MAKE-SET`, `UNION`, `FIND-SET` + Heuristics)
* **Frequency:** **5/5 papers** (Model Q4, Jun 2022 Q3, May 2023 Q3 & Q13a, Jun 2023 Q13b, Jan 2024 Q13a — **3–10 marks**)

* **Exam-Ready Answer:**
  * **3 Operations:**
    1. **`MAKE-SET(x)`:** Creates a new set `{x}` with `x` as representative (`parent[x] = x, rank[x] = 0`).
    2. **`FIND-SET(x)`:** Returns the representative (root) of the set containing `x`.
    3. **`UNION(x, y)`:** Merges the sets containing `x` and `y` into one set and deletes the old two sets.
  * **2 Optimization Heuristics** *(Jun 2022 Q3)*:
    1. **Union by Rank:** Always attach the tree with **smaller rank (height)** under the root of the tree with **larger rank**.
    2. **Path Compression:** During `FIND-SET(x)`, make every node on the path from `x` to the root point **directly to the root**.
    * **Combined Complexity:** $m$ operations take **$O(m \alpha(n)) \approx O(m)$** (near-constant per op).
  * **Linked-List UNION:** Maintain `head`, `tail`, and `length` pointers; append the **shorter list** onto the tail of the **longer list** (weighted-union heuristic) and update `representative` pointers.

* **Grader Keywords:** **`MAKE-SET` / `UNION` / `FIND-SET`**, **Union by Rank**, **Path Compression**, **$O(m \alpha(n))$**, **Connected Components**.

---

### Q3. BFS, DFS (with Edge Classification), Topological Sort & SCC
* **Frequency:** **5/5 papers** (Model Q3 & Q13, Jun 2022 Q4, Q13a & Q14, May 2023 Q4 & Q14a, Jun 2023 Q4 & Q14, Jan 2024 Q3, Q13b & Q14 — **10–17 marks**)

* **Exam-Ready Answer:**
  * **BFS vs DFS:**

| Feature | BFS (Breadth-First Search) | DFS (Depth-First Search) |
| :--- | :--- | :--- |
| **Data Structure** | **Queue (FIFO)** | **Stack / Recursion (LIFO)** |
| **Time Complexity** | **$O(V + E)$** (adj list) | **$O(V + E)$** (adj list) |
| **Key Uses** | Shortest path (unweighted) | **Cycle detection**, **Topological Sort**, **SCC** |

  * **DFS Edge Classification** *(Model Q13a, Jun 2022 Q14b, Jan 2024 Q14b)*:
    1. **Tree Edge:** Discovers a new **unvisited (WHITE)** vertex.
    2. **Back Edge:** Connects vertex $u$ to an **ancestor (GRAY)** vertex → **indicates a cycle!** *(Jan 2024 Q3)*.
    3. **Forward Edge:** Non-tree edge connecting $u$ to a **descendant (BLACK)** vertex.
    4. **Cross Edge:** Connects vertices in **different branches/trees (BLACK)** with no ancestor-descendant relation.
  * **Topological Sorting (for DAGs):** Linear ordering of vertices such that for every directed edge $u \to v$, $u$ comes **before** $v$. Computed via **DFS** (output vertices in **decreasing order of finish time $f[u]$**) or Kahn's in-degree-0 queue.
  * **Strongly Connected Components (Kosaraju's Algorithm — 2 DFS Passes):**
    1. Run **DFS(G)** to compute finish times $f[u]$.
    2. Compute the **transpose graph $G^T$** (reverse all edges).
    3. Run **DFS($G^T$)** processing vertices in **decreasing order of $f[u]$** → each DFS tree is one **SCC**.

* **Grader Keywords:** **Queue ($O(V+E)$)**, **Stack / Recursion ($O(V+E)$)**, **Tree / Back / Forward / Cross Edges**, **Back Edge = Cycle**, **DAG Topological Sort (Decreasing Finish Time)**, **Transpose Graph $G^T$ (Kosaraju's SCC)**.

---

### Step 3: Rapid-Fire Check (Module 2)
1. **(4 Marks)** Insert `30, 20, 10, 25, 28` into an empty AVL tree and name each rotation performed.
2. **(3 Marks)** How does **DFS** detect a **cycle** in a graph? Name all 4 DFS edge types.
3. **(3 Marks)** State the **3 steps** of **Kosaraju's algorithm** for finding Strongly Connected Components (SCC).

---

## Step 2: Module 4 — High-Frequency PYQ Answer Bank
*(Dynamic Programming, Backtracking, Branch & Bound — Target: 11–14 Marks)*

### Q1. Floyd-Warshall Algorithm (All-Pairs Shortest Path)
* **Frequency:** **5/5 papers** (Model Q8 & Q17a, Jun 2022 Q17a, May 2023 Q17a, Jun 2023 Q18b, Jan 2024 Q18b — **5–8 marks**)

* **Exam-Ready Answer:**
  * **Optimal Substructure Recurrence:**
    $$D^{(k)}[i, j] = \min\Big(D^{(k-1)}[i, j], \; D^{(k-1)}[i, k] + D^{(k-1)}[k, j]\Big)$$
  * **Algorithm (`FloydWarshall(W, n)`):**
```text
D = W                               // copy weight matrix (D^0)
for k = 1 to n do                   // intermediate vertex k
    for i = 1 to n do               // source i
        for j = 1 to n do           // destination j
            D[i][j] = min(D[i][j], D[i][k] + D[k][j])
return D
```
  * **Time Complexity:** 3 nested loops of size $n$ → **$\Theta(n^3)$**; **Space Complexity:** **$\Theta(n^2)$**.

* **Grader Keywords:** **All-Pairs Shortest Path**, **$D[i,j] = \min(D[i,j], D[i,k] + D[k,j])$**, **Intermediate Vertex $k$**, **$\Theta(n^3)$**.
* **Memory Hook:** **Loop order is always `k` (outer) → `i` → `j`** ("**K**ing **i**s **j**ust"): try routing `i -> j` through intermediate `k`.

---

### Q2. Backtracking & 4-Queens Problem (State Space Tree)
* **Frequency:** **5/5 papers** (Model Q18a, Jun 2022 Q17b, May 2023 Q18b, Jun 2023 Q17b, Jan 2024 Q18a — **6–7 marks**)

* **Exam-Ready Answer:**
  * **Backtracking:** Systematic **DFS** over a **state space tree** that abandons (**prunes**) a partial candidate as soon as a **bounding constraint** is violated.
  * **4-Queens Problem:** Place 4 queens on a $4 \times 4$ board so no two share the same **row, column, or diagonal** (`|row_i - row_j| != |col_i - col_j|`).
  * **Two Valid Solutions (Mirror Images):** **`(2, 4, 1, 3)`** and **`(3, 1, 4, 2)`**.
  * **State Space Tree (First Solution Branch `x1=2 -> x2=4 -> x3=1 -> x4=3`):**
```text
                        Root (Row 1)
             /           |           \          \
          x1=1         x1=2         x1=3        x1=4
         / | \         / | \        (mirror)
       x2=3 x2=4    x2=4  (1,2,3 killed)
       /     |        |
    (dead) x3=2     x3=1
             |        |
           (dead)   x4=3  ==> SOLUTION (2, 4, 1, 3)
```
*(In exam: show root branching `x1 = 1, 2, 3, 4`, show `x1=1` hitting dead ends, and trace `x1=2 -> x2=4 -> x3=1 -> x4=3` to completion!)*

* **Grader Keywords:** **State Space Tree**, **Depth-First Search (DFS)**, **Bounding Function / Pruning**, **No Same Row/Col/Diagonal**, **Solutions `(2,4,1,3)` & `(3,1,4,2)`**.

---

### Q3. Matrix Chain Multiplication (DP Elements & Table Method)
* **Frequency:** **5/5 papers** (Model Q7 & Q17b, Jun 2022 Q7 & Q18a, May 2023 Q7 & Q18a, Jun 2023 Q8 & Q17a, Jan 2024 Q7 & Q17a — **8–12 marks**)

* **Exam-Ready Answer:**
  * **Elements of Dynamic Programming:**
    1. **Optimal Substructure (Principle of Optimality):** Optimal solution contains optimal solutions to subproblems.
    2. **Overlapping Subproblems:** Same subproblems are solved repeatedly and stored in a **DP table** (memoization/tabulation).
  * **MCM Recurrence** (Matrix $A_i$ has dimensions $p_{i-1} \times p_i$):
    $$m[i, j] = \begin{cases} 0 & \text{if } i = j \\ \min_{i \le k < j} \big(m[i, k] + m[k+1, j] + p_{i-1} p_k p_j\big) & \text{if } i < j \end{cases}$$
    * **Complexity:** **$O(n^3)$** time, **$O(n^2)$** space.

* **Solved PYQ Example — `A1(4x5), A2(5x3), A3(3x2), A4(2x7)`** *(May 2023 Q18a; $p = [4, 5, 3, 2, 7]$)*:
  * **Chain Length 1:** $m[1,1]=m[2,2]=m[3,3]=m[4,4]=0$.
  * **Chain Length 2:**
    * $m[1,2] = 4 \cdot 5 \cdot 3 = \mathbf{60}$ ($k=1$)
    * $m[2,3] = 5 \cdot 3 \cdot 2 = \mathbf{30}$ ($k=2$)
    * $m[3,4] = 3 \cdot 2 \cdot 7 = \mathbf{42}$ ($k=3$)
  * **Chain Length 3:**
    * $m[1,3] = \min(0+30+4\cdot5\cdot2,\; 60+0+4\cdot3\cdot2) = \min(70, 84) = \mathbf{70}$ ($s[1,3]=1$)
    * $m[2,4] = \min(0+42+5\cdot3\cdot7,\; 30+0+5\cdot2\cdot7) = \min(147, 100) = \mathbf{100}$ ($s[2,4]=3$)
  * **Chain Length 4:**
    * $m[1,4] = \min\begin{cases} k=1: & 0 + 100 + 4\cdot5\cdot7 = 240 \\ k=2: & 60 + 42 + 4\cdot3\cdot7 = 186 \\ k=3: & 70 + 0 + 4\cdot2\cdot7 = \mathbf{126} \end{cases}$ ⇒ **$m[1,4] = 126, \; s[1,4] = 3$**.
  * **Optimal Parenthesization:** **`((A1 (A2 A3)) A4)`**, Minimum Scalar Multiplications = **`126`**.

* **Grader Keywords:** **Principle of Optimality**, **Overlapping Subproblems**, **$m[i,k] + m[k+1,j] + p_{i-1} p_k p_j$**, **$s$-table**, **$O(n^3)$**.

---

### Q4. Backtracking vs Branch & Bound (+ TSP Definition)
* **Frequency:** **5/5 papers** (Model Q18b, Jun 2022 Q8 & Q18b, May 2023 Q8 & Q17b, Jun 2023 Q7 & Q18a, Jan 2024 Q8 & Q17b — **3–9 marks**)

* **Exam-Ready Answer:**

| Feature | Backtracking | Branch and Bound (B&B) |
| :--- | :--- | :--- |
| **Traversal Strategy** | **Depth-First Search (DFS)** only. | **BFS**, **Least-Cost (LC)**, or DFS. |
| **Problem Type** | **Decision / Feasibility** (find valid/all solutions). | **Optimization** (minimize/maximize objective). |
| **Pruning Mechanism** | Kills node if **constraint fails**. | Kills node if **lower bound $\ge$ current best upper bound**. |
| **Example** | **N-Queens**, Subset Sum | **Travelling Salesman Problem (TSP)**, 0/1 Knapsack |

* **TSP Definition:** Given $n$ cities and pairwise distances, find the **minimum-cost Hamiltonian cycle** that visits every city **exactly once** and returns to the start city.

* **Grader Keywords:** **DFS vs BFS/Least-Cost**, **Feasibility vs Optimization**, **Lower/Upper Bound Pruning**, **Minimum-Cost Hamiltonian Cycle**.

---

### Step 3: Rapid-Fire Check (Module 4)
1. **(3 Marks)** Write the **Floyd-Warshall** recurrence and state its time and space complexities.
2. **(3 Marks)** Compare **Backtracking** and **Branch & Bound** on any **3 points**.
3. **(4 Marks)** Given 3 matrices with dimensions $p = [10, 20, 5, 15]$, compute the minimum scalar multiplications **$m[1, 3]$** and optimal parenthesization.
