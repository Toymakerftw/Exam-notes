# MAT206: Graph Theory — 80/20 KTU Exam Prep Guide

- **Target:** Pass **40/100** | Safety Buffer **55–65/100** (ESE: 100 marks, 3 hours | CIE: 50 marks)
- **Source Documents Analyzed:**
  - [Course Syllabus & Model Question Paper (`gt.pdf`)](gt.pdf)
  - [PYQ — June 2023 (`02000MAT206052104`)](PYQ/MAT206-GRAPH-THEORY-JUNE-2023.pdf)
  - [PYQ — May 2024 (`0200MAT206122303`)](PYQ/MAT206-GRAPH-THEORY-MAY-2024.pdf)
  - [PYQ — April 2025 (`0200MAT206042503`)](PYQ/MAT206-GRAPH-THEORY-APRIL-2025.pdf)

> **Deduplication Check:** All 3 PYQ PDFs in `PYQ/` are distinct examinations (June 2023, May 2024, April 2025) with unique QP codes and question sets. The Model Question Paper in `gt.pdf` is used as a 4th syllabus-baseline reference.

---

## Step 1: Pass-Mark Strategy & Frequency Analysis

### 1.1 KTU MAT206 Exam Blueprint (100 Marks)
| Section | Structure | Marks per Q | Total Marks | Strategy |
| :--- | :--- | :---: | :---: | :--- |
| **Part A** | 10 compulsory questions (2 per module) | 3 | **30** | Never leave blank; definitions + 2-line formulas capture **18–24/30** easily. |
| **Part B** | 5 pairs (1 full Q of 14 marks chosen per module, max 2 subdivisions) | 14 | **70** | Nail **3 strong modules** (3 × 12 = 36) + partial **10–14** from the remaining 2 modules. |

### 1.2 The 80/20 High-ROI Topic Table (Top ~20% Topics = 60–70% of Marks)
| Rank | Module | High-Frequency Topic | PYQ Frequency | Model QP | Avg Marks/Paper |
| :---: | :---: | :--- | :---: | :---: | :---: |
| 1 | **M3** | **Shortest Path (Dijkstra) & MST (Prim's / Kruskal's)** | **3/3** | Yes | 15–18 |
| 2 | **M3** | **Binary Tree Pendant Vertices $\frac{n+1}{2}$ & Tree Centers** | **3/3** | Yes | 6–10 |
| 3 | **M1** | **Max Edges in $k$-Component Graph $\frac{(n-k)(n-k+1)}{2}$** | **3/3** | Yes | 6–8 |
| 4 | **M1** | **Graph Isomorphism + Handshaking / Odd-Degree Proofs** | **3/3** | Yes | 10–14 |
| 5 | **M2** | **Euler Graph Theorem (Even Degrees iff Eulerian)** | **3/3** | Yes | 8–11 |
| 6 | **M2** | **Digraph Types (Symmetric/Asymmetric/Connectedness) & TSP/Hamiltonian** | **3/3** | Yes | 10–14 |
| 7 | **M5** | **Matrix Representations ($X(G), A(G), B(G)$) + Rank $n-1$** | **3/3** | Yes | 10–14 |
| 8 | **M4** | **Euler's Planar Formula ($f = e - n + 2$) & Geometric Dual** | **3/3** | Yes | 8–14 |
| 9 | **M4** | **Cut-set & Circuit Even-Intersection Theorem + $\kappa, \lambda$** | **3/3** | — | 10–14 |
| 10 | **M5** | **Chromatic Number & 2-Chromatic Graph Theorems** | **3/3** | Yes | 6–11 |

### 1.3 Module Ranking (Easiest / Highest-ROI #1 → Hardest / Skip #5)
| Priority | Module | Verdict | Why? | Target Score |
| :---: | :--- | :--- | :--- | :---: |
| **#1** | **Module 3: Trees & Graph Algorithms** | **MUST MASTER** | Mechanical algorithm traces (Dijkstra, Prim's, Kruskal's) + 4-line $\frac{n+1}{2}$ proof. Zero guesswork. | **16–20 / 20** |
| **#2** | **Module 1: Introduction to Graphs** | **MUST MASTER** | Intuitive definitions, degree-sum arithmetic, isomorphism checks, and 2 standard proofs. | **15–18 / 20** |
| **#3** | **Module 2: Eulerian, Hamiltonian & Digraphs** | **HIGH ROI** | Euler proof + digraph classification + TSP/Hamiltonian definitions appear every single year. | **13–17 / 20** |
| **#4** | **Module 5: Matrices & Vertex Colouring** | **SELECTIVE** | Constructing $A(G), X(G), B(G)$ matrices is pure counting (`3/3`). Skip 5-color/covering proofs if rushed. | **11–14 / 20** |
| **#5** | **Module 4: Connectivity & Planar Graphs** | **HARDEST / SKIP PROOFS** | Dense abstract proofs (cut-set parity, connectivity bounds). Learn Euler's formula + Dual + Part A defs only. | **7–11 / 20** |

### 1.4 Minimum Mastery Plan (Pass + Safety Buffer = 62–75 Marks)
1. **Tier 1 (Guaranteed ~45 marks):** Master all algorithms & short proofs in **Module 3** + **Module 1** + **Module 2 (Euler + Digraphs)**.
2. **Tier 2 (Safety +20 marks):** Master **Module 5** matrix constructions + 2-chromatic theorem, plus **Module 4** Euler's planar formula ($e - n + 2$), geometric duals, and Part A connectivity definitions.
3. **Skip if out of time:** 5-color theorem proof (M5), minimal covering proof (M5), $\frac{n-1}{2}$ edge-disjoint Hamiltonian circuits in $K_n$ (M2), and $\kappa \le \lfloor 2e/n \rfloor$ / cut-set parity proofs (M4).

---

## Step 2: Module 3 — High-Frequency PYQ Answer Bank *(Priority #1)*

### Q3.1 Dijkstra's Shortest Path Algorithm (Algorithm + Worked Trace)
- **Frequency:** **3/3 papers** (June 2023 Q16b [8m], May 2024 Q15b [7m], April 2025 Q16a [10m]) + Model QP Q15b [9m].

**Exam-Ready Answer:**
- **Purpose:** Finds the shortest path from a single source vertex $s$ to all other vertices in a graph with **non-negative** edge weights $w(u,v) \ge 0$.
- **Algorithm:**
  1. Initialize `dist[s] = 0` and `dist[v] = ∞` for all $v \ne s$. Mark all vertices unvisited ($U = V$).
  2. Pick the unvisited vertex $u \in U$ with the minimum `dist[u]` and mark it permanent/visited ($U \leftarrow U \setminus \{u\}$).
  3. **Relax** each unvisited neighbor $v$ of $u$: if `dist[u] + w(u,v) < dist[v]`, update `dist[v] = dist[u] + w(u,v)` and set `parent[v] = u`.
  4. Repeat Steps 2–3 until destination $z$ is visited (or $U = \emptyset$).

- **Worked Example (April 2025 Q16a — Shortest path from $a$ to $z$):**
```text
        4         5
   a ------- b ------- f
   |         |         |
 3 |      12 |      16 |
   |   10    |    5    |
   c ------- e ------- z
    \       /
   7 \     / 2
      \   /
        d
```
| Step | Visited ($S$) | Picked $u$ (`dist`) | $b$ | $c$ | $d$ | $e$ | $f$ | $z$ |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Init | $\emptyset$ | — | $\infty$ | $\infty$ | $\infty$ | $\infty$ | $\infty$ | $\infty$ |
| 1 | $\{a\}$ | $a(0)$ | **$4_a$** | **$3_a$** | $\infty$ | $\infty$ | $\infty$ | $\infty$ |
| 2 | $\{a,c\}$ | $c(3)$ | $4_a$ | **$3_a$** | **$10_c$** | $13_c$ | $\infty$ | $\infty$ |
| 3 | $\{a,c,b\}$ | $b(4)$ | **$4_a$** | $3_a$ | $10_c$ | $13_c$ | **$9_b$** | $\infty$ |
| 4 | $\{a,c,b,f\}$ | $f(9)$ | $4_a$ | $3_a$ | $10_c$ | $13_c$ | **$9_b$** | $25_f$ |
| 5 | $\{a,c,b,f,d\}$ | $d(10)$ | $4_a$ | $3_a$ | **$10_c$** | **$12_d$** | $9_b$ | $25_f$ |
| 6 | $\{a,c,b,f,d,e\}$ | $e(12)$ | $4_a$ | $3_a$ | $10_c$ | **$12_d$** | $9_b$ | **$17_e$** |
| 7 | All | $z(17)$ | — | — | — | — | — | **$17_e$** |

- **Result:** Shortest path $a \to c \to d \to e \to z$, total cost $= 3 + 7 + 2 + 5 = \mathbf{17}$.

**Grader Keywords:** **Greedy relaxation**, **non-negative weights**, **permanent label**, `dist[u] + w(u,v) < dist[v]`, **parent pointer**.

**Memory Hook:** *"Always lock the closest unvisited node, then offer cheaper shortcuts to its neighbors."*

---

### Q3.2 Minimum Spanning Tree: Prim's & Kruskal's Algorithms
- **Frequency:** **3/3 papers** (June 2023 Q15b Prim's [7m], May 2024 Q16b Prim's [7m], April 2025 Q15a Kruskal's [8m]) + Model QP Q16b [9m].

**Exam-Ready Answer:**
- **Spanning Tree:** A connected, acyclic subgraph containing all $n$ vertices of $G$ (has exactly $n - 1$ edges).
- **Prim's Algorithm (Vertex-growing):**
  1. Start with any arbitrary vertex $v_0$ in tree $T$.
  2. At each step, pick the minimum-weight edge $(u,v)$ with $u \in T$ and $v \notin T$.
  3. Add $v$ and $(u,v)$ to $T$. Repeat until $T$ has $n-1$ edges.
- **Kruskal's Algorithm (Edge-sorting):**
  1. Sort all edges of $G$ in non-decreasing order of weight.
  2. Pick the smallest edge; include it in $T$ **iff it does not form a cycle** with already selected edges.
  3. Stop once $T$ has $n - 1$ edges.

- **Worked Example — Kruskal's (April 2025 Q15a):**
  Vertices $\{A,B,C,D,E,F,G\}$ ($n=7 \implies$ need $6$ edges). Edges sorted:
  `(B,D)=5, (A,B)=6, (C,F)=9, (E,F)=10, (B,C)=11, (F,G)=12, (A,G)=15, (C,D)=17, (D,E)=22, (C,G)=25`.
  | Step | Edge | Weight | Forms Cycle? | Action |
  | :---: | :---: | :---: | :---: | :--- |
  | 1 | $(B,D)$ | 5 | No | **Add** |
  | 2 | $(A,B)$ | 6 | No | **Add** |
  | 3 | $(C,F)$ | 9 | No | **Add** |
  | 4 | $(E,F)$ | 10 | No | **Add** |
  | 5 | $(B,C)$ | 11 | No | **Add** (merges $\{A,B,D\}$ & $\{C,E,F\}$) |
  | 6 | $(F,G)$ | 12 | No | **Add** (6 edges reached — **STOP**) |
  - **MST Weight** $= 5 + 6 + 9 + 10 + 11 + 12 = \mathbf{53}$.

- **Worked Example — Prim's (Model QP Q16b, $n=8$):**
  Edges: $ab=2, bc=2, ad=2, ag=2, dg=2, cf=2, ch=1, fh=2, gh=3, fe=2, de=4$.
  Starting at $a$: pick $(a,b)=2 \to (b,c)=2 \to (c,h)=1 \to (h,f)=2 \to (f,e)=2 \to (a,d)=2 \to (a,g)=2$.
  - **MST Weight** $= 2+2+1+2+2+2+2 = \mathbf{13}$ (total $6$ distinct MSTs due to $2$ choices in $\{cf,hf\}$ and $3$ choices in $\{ad,ag,dg\}$).

**Grader Keywords:** **Spanning tree**, **$n - 1$ edges**, **greedy choice**, **cycle detection**, **connected acyclic subgraph**.

**Memory Hook:** *"Prim's grows one tree from a seed vertex; Kruskal's picks the cheapest non-looping edges anywhere."*

---

### Q3.3 Binary Tree Pendant Vertices Theorem ($\frac{n+1}{2}$)
- **Frequency:** **3/3 papers** (June 2023 Q6 [3m], May 2024 Q7 [3m], April 2025 Q15b [6m]) + Model QP Q16a [5m].

**Exam-Ready Answer:**
- **Binary Tree Definition (KTU/Narsingh Deo convention):** A rooted tree in which exactly one vertex (the root) has degree $2$, and every other vertex has degree $1$ (pendant/leaf) or degree $3$ (internal). *(Note: $n$ is always odd.)*
- **Theorem:** A binary tree with $n$ vertices has exactly $p = \frac{n+1}{2}$ pendant vertices.
- **Proof:**
  1. Let $p$ be the number of pendant vertices (degree $1$).
  2. The root has degree $2$ ($1$ vertex), and the remaining $n - p - 1$ internal vertices each have degree $3$.
  3. By the Handshaking Lemma, sum of degrees $= 2e = 2(n-1)$ (since a tree on $n$ vertices has $n-1$ edges):
     $$1\cdot p + 2\cdot 1 + 3(n - p - 1) = 2(n - 1)$$
  4. Simplify:
     $$p + 2 + 3n - 3p - 3 = 2n - 2 \implies n - 2p - 1 = -2 \implies 2p = n + 1 \implies p = \frac{n+1}{2}.$$
  5. *(Also note: number of internal non-pendant vertices $= n - p = \frac{n-1}{2}$.)* $\blacksquare$

**Grader Keywords:** **Root degree $2$**, **internal degree $3$**, **pendant degree $1$**, **Handshaking Lemma**, **$2(n-1)$**.

**Memory Hook:** *"1 root (deg 2), $p$ leaves (deg 1), rest deg 3 — plug into $\sum \deg = 2(n-1)$."*

---

### Q3.4 Distance, Metric, Eccentricity, Radius & Center of a Tree
- **Frequency:** **3/3 papers** (June 2023 Q5 [3m], May 2024 Q6 [3m] & Q16a [7m], April 2025 Q5 [3m], Q6 [3m] & Q16b [4m]).

**Exam-Ready Answer:**
- **Definitions:**
  - **Distance $d(u,v)$:** Length (number of edges) of the shortest path between $u$ and $v$.
  - **Metric Proof (April 2025 Q5):** $d(u,v)$ is a metric because: (1) $d(u,v) \ge 0$ and $d(u,v)=0 \iff u=v$; (2) Symmetry $d(u,v)=d(v,u)$; (3) Triangle inequality $d(u,w) \le d(u,v) + d(v,w)$ (concatenating shortest $u$-$v$ and $v$-$w$ paths gives a walk of length $d(u,v)+d(v,w)$ containing a $u$-$w$ path).
  - **Eccentricity $E(v)$:** $\max_{u \in V} d(v,u)$.
  - **Radius $r(G)$:** $\min_{v \in V} E(v)$. **Diameter:** $\max_{v \in V} E(v)$.
  - **Center:** Set of all vertices with $E(v) = r(G)$.
- **Theorem (Every tree has either 1 or 2 centers):**
  1. In a tree $T$, the vertex farthest from any vertex $v$ must be a pendant vertex (leaf).
  2. Deleting all pendant vertices from $T$ reduces the eccentricity of every remaining vertex by exactly $1$, leaving the **center unchanged**.
  3. Repeat deleting all leaves of the remaining tree step-by-step until only $1$ vertex or $2$ adjacent vertices ($K_2$) remain.
  4. In $K_1$ (1 vertex), that vertex is the unique center; in $K_2$ (2 adjacent vertices), both have eccentricity $1$ and are the **two centers**. $\blacksquare$
- **Worked Example (April 2025 Q6):**
  ```text
       i   j   k
        \  |  /
         \ | /
           m
           |
  a -- b -- c -- d -- e -- f -- g
           |                \
           l                 h
  ```
  - **Leaf-pruning:** Round 1 deletes $\{a,i,j,k,l,g,h\} \to$ leaves $\{b,m,f\}$; Round 2 deletes $\{b,m,f\} \to$ leaves $\{c,e\}$; Round 3 deletes $\{c,e\} \to$ left with **$\{d\}$**.
  - **Center $= \{d\}$**, **Radius $= E(d) = 3$** (since $d(d,a)=d(d,i)=d(d,g)=3$).

**Grader Keywords:** **Eccentricity $E(v)$**, **radius**, **pendant deletion**, **decreases eccentricity by 1**, **unicenter / bicenter**.

**Memory Hook:** *"Peel the tree's leaves layer by layer like an onion — the core is 1 vertex or 1 edge (2 vertices)."*

---

### Q3.5 Fundamental Tree Theorems ($n-1$ Edges, Unique Path, Spanning Tree Existence)
- **Frequency:** **3/3 papers** (June 2023 Q15a [7m], Q16a [6m]; May 2024 Q8 [3m], Q15a [7m]; Model QP Q5 [3m]).

**Exam-Ready Answer:**
1. **A tree $T$ on $n$ vertices has $n-1$ edges (Induction):**
   - Base: $n=1 \implies 0 = 1-1$ edges; $n=2 \implies 1 = 2-1$ edge.
   - Hypothesis: True for all trees with $< n$ vertices.
   - Step: Remove any edge $e=(u,v)$ from $T$. Since $T$ is acyclic, $T-e$ splits into two disjoint trees $T_1$ ($n_1$ vertices) and $T_2$ ($n_2$ vertices) with $n_1+n_2 = n$.
   - Total edges $= (n_1-1) + (n_2-1) + 1 = n - 1$. $\blacksquare$ *(Sum of degrees $= 2(n-1)$.)*
2. **$G$ is a tree $\iff$ unique path between every pair of vertices:**
   - ($\Rightarrow$) $T$ is connected $\implies \ge 1$ path. If two distinct paths existed between $u$ and $v$, their symmetric difference would contain a circuit, contradicting acyclicity.
   - ($\Leftarrow$) Unique path $\implies$ connected. If $G$ had a circuit, any two vertices on it would have $\ge 2$ paths, contradiction. $\blacksquare$
3. **Every connected graph $G$ has at least one spanning tree:**
   - If $G$ has no circuits, $G$ itself is a spanning tree. Otherwise, pick a circuit and delete one edge from it (graph stays connected). Repeat until no circuits remain; the resulting connected acyclic subgraph on all $V(G)$ is a spanning tree. $\blacksquare$

**Grader Keywords:** **Strong induction**, **acyclic**, **connected**, **symmetric difference / two paths form a circuit**, **cycle-breaking**.

**Memory Hook:** *"Connected + No Cycles = Tree; break 1 edge per cycle until none are left to get a spanning tree."*

---

### Step 3: Rapid-Fire Check (Module 3)
1. **Q1 (3m):** Find the number of vertices in a binary tree that has $14$ pendant vertices. *(Ans: $\frac{n+1}{2}=14 \implies n=27$.)*
2. **Q2 (3m):** What is the sum of degrees of all vertices in a tree on $10$ vertices? *(Ans: $2(n-1)=18$.)*
3. **Q3 (3m):** In a weighted graph with $6$ vertices, how many edges does Kruskal's MST contain, and what happens if all edge weights are distinct? *(Ans: $5$ edges; the MST is unique.)*

---

## Step 2: Module 1 — High-Frequency PYQ Answer Bank *(Priority #2)*

### Q1.1 Max Edges in a Simple Graph with $n$ Vertices & $k$ Components
- **Frequency:** **3/3 papers** (June 2023 Q12a [8m], May 2024 Q12b [7m], April 2025 Q12b [6m]) + Model QP Q12b [8m].

**Exam-Ready Answer:**
- **Theorem:** A simple graph $G$ with $n$ vertices and $k$ components can have at most $\frac{(n-k)(n-k+1)}{2}$ edges.
- **Proof:**
  1. Let the $k$ components have $n_1, n_2, \dots, n_k$ vertices ($n_i \ge 1$ and $\sum_{i=1}^k n_i = n$).
  2. Each component $i$ is a simple graph, so it has at most $\frac{n_i(n_i-1)}{2}$ edges (when it is $K_{n_i}$).
  3. Total edges $e \le \sum_{i=1}^k \frac{n_i(n_i-1)}{2} = \frac{1}{2}\sum_{i=1}^k n_i^2 - \frac{n}{2}$.
  4. Since each $n_i \ge 1$, we have $(n_i - 1) \ge 0$. Notice:
     $$\sum_{i=1}^k (n_i - 1) = n - k.$$
  5. For non-negative integers $x_i = n_i - 1$, $\sum x_i^2 \le \left(\sum x_i\right)^2 = (n-k)^2$. Expanding $\sum (n_i - 1)^2 \le (n-k)^2$:
     $$\sum n_i^2 - 2\sum n_i + k \le (n-k)^2 \implies \sum n_i^2 \le (n-k)^2 + 2n - k.$$
  6. Substitute into step 3:
     $$e \le \frac{(n-k)^2 + 2n - k - n}{2} = \frac{(n-k)^2 + (n-k)}{2} = \frac{(n-k)(n-k+1)}{2}.$$
  *(Equality occurs when $k-1$ components are isolated vertices $K_1$ and 1 component is $K_{n-k+1}$.)* $\blacksquare$
- **Corollary (Connectivity threshold):** If a simple graph has $e > \frac{(n-1)(n-2)}{2}$ edges, it cannot have $k \ge 2$ components, so it **must be connected**!

**Grader Keywords:** **Component sizes $n_1, \dots, n_k$**, **complete subgraph $\frac{n_i(n_i-1)}{2}$**, **$\sum(n_i-1)^2 \le (n-k)^2$**, **$k-1$ isolated vertices + $K_{n-k+1}$**.

**Memory Hook:** *"Pack maximum edges by making $k-1$ singletons and throwing everyone else into one giant $K_{n-k+1}$."*

---

### Q1.2 Graph Isomorphism (Definition + Step-by-Step Verification)
- **Frequency:** **3/3 papers** (June 2023 Q11b [7m], May 2024 Q11a [7m], April 2025 Q11a [7m]) + Model QP Q12a [6m].

**Exam-Ready Answer:**
- **Definition:** Two graphs $G_1=(V_1,E_1)$ and $G_2=(V_2,E_2)$ are **isomorphic** ($G_1 \cong G_2$) if there exists a bijection $f: V_1 \to V_2$ that **preserves adjacency**: $(u,v) \in E_1 \iff (f(u), f(v)) \in E_2$.
- **4-Step Exam Checklist:**
  1. Check $|V_1| = |V_2|$ and $|E_1| = |E_2|$.
  2. Compare **degree sequences** (sorted list of degrees must match).
  3. Check **structural invariants** (e.g., number of triangles $C_3$, $C_4$, cut-vertices, degrees of neighbors of each vertex).
  4. If all match, **explicitly write the bijection $f$** and verify the adjacency matrix or every edge!
- **Worked Example (April 2025 Q11a):**
  ```text
       v4                  u4
      /  \                /  \
    v5----v3            u5    u3
     \   /               |    |
      v1 v2             u1----u2
       (G)                 (H)
  ```
  *(In $G$: edges are $v_1 v_4, v_1 v_3, v_4 v_2, v_2 v_5, v_5 v_3$ — verify every vertex in $G$ has degree 2!)*
  - $|V_G| = |V_H| = 5$, $|E_G| = |E_H| = 5$.
  - Degree sequences: both $(2,2,2,2,2)$.
  - Trace cycle in $G$: $v_1 - v_4 - v_2 - v_5 - v_3 - v_1$ (a single $5$-cycle $C_5$).
  - Trace cycle in $H$: $u_1 - u_5 - u_4 - u_3 - u_2 - u_1$ (also $C_5$).
  - **Bijection:** $f(v_1)=u_1,\; f(v_4)=u_5,\; f(v_2)=u_4,\; f(v_5)=u_3,\; f(v_3)=u_2$. All 5 edges match $\implies$ **$G \cong H$**.

**Grader Keywords:** **Bijection $f: V_1 \to V_2$**, **preserves adjacency**, **degree sequence invariant**, **cycle length invariant**.

**Memory Hook:** *"Same $n$, same $e$, same degree list — then map a cycle or unique-degree vertex to prove it."*

---

### Q1.3 Handshaking Lemma, Odd-Degree Vertices & Degree Arithmetic
- **Frequency:** **3/3 papers** (June 2023 Q11a [7m]; May 2024 Q11b [7m], Q12a [7m]; April 2025 Q1 [3m], Q2 [3m]) + Model QP Q1 [3m], Q2 [3m], Q11a [6m].

**Exam-Ready Answer:**
1. **Handshaking Lemma:** $\sum_{v \in V} \deg(v) = 2|E|$ (each edge contributes $1$ to each of its two endpoints, or $2$ if a self-loop).
2. **Proof — Number of odd-degree vertices is always even (June 2023 Q11a, April 2025 Q2):**
   - Partition $V$ into even-degree vertices $V_E$ and odd-degree vertices $V_O$:
     $$\sum_{v \in V_E} \deg(v) + \sum_{v \in V_O} \deg(v) = 2|E|.$$
   - $2|E|$ is even, and $\sum_{v \in V_E} \deg(v)$ is a sum of even numbers (even).
   - Hence $\sum_{v \in V_O} \deg(v) = 2|E| - \sum_{v \in V_E} \deg(v)$ must be **even**.
   - Since each term in $\sum_{v \in V_O} \deg(v)$ is odd, there must be an **even number of terms**, i.e., $|V_O|$ is even. $\blacksquare$
3. **Proof — If $G$ has exactly 2 odd-degree vertices $u, v$, a path joins them (May 2024 Q12a):**
   - Suppose $u$ and $v$ lie in different connected components $C_1$ and $C_2$.
   - Then $C_1$ is itself a graph containing only **one** odd-degree vertex ($u$), contradicting the theorem that every graph has an even number of odd-degree vertices. Thus $u, v$ are in the same component, so a path joins them. $\blacksquare$
4. **Worked Numerical (April 2025 Q1):**
   - $e = 44 \implies \sum \deg = 2(44) = 88$.
   - Let $r$ be the count of degree-$2$ vertices: $4(5) + 5(4) + 2r = 88 \implies 40 + 2r = 88 \implies r = 24$.
   - Total vertices $n = 4 + 5 + 24 = \mathbf{33}$.

**Grader Keywords:** **Handshaking Lemma**, **$\sum \deg(v) = 2e$**, **partition $V_E \cup V_O$**, **component contradiction**.

**Memory Hook:** *"Every edge has 2 ends, so total degree is always even — odd degrees must come in pairs."*

---

### Q1.4 Walks, Paths, Circuits, Subgraphs & Basic Definitions
- **Frequency:** **3/3 papers** (June 2023 Q1 [3m], Q2 [3m], Q12b [6m]; May 2024 Q1 [3m], Q2 [3m]; April 2025 Q11b [7m], Q12a [8m]).

**Exam-Ready Answer:**
| Concept | Vertices Repeated? | Edges Repeated? | Open / Closed | Key Note / Example |
| :--- | :---: | :---: | :---: | :--- |
| **Walk** | Allowed | Allowed | Open or Closed | Alternating sequence $v_0 e_1 v_1 \dots e_k v_k$ |
| **Trail** | Allowed | **No** | Open | Open walk with distinct edges |
| **Path** | **No** | **No** | Open | Open walk with no repeated vertices (length $\le n-1$) |
| **Circuit (Cycle)** | **No** (except $v_0=v_k$) | **No** | **Closed** | Closed walk of length $\ge 1$ with no other repeated vertices |

- **Key Definitions (Part A Staples):**
  - **Connected Graph:** Every pair of distinct vertices has at least one path between them.
  - **Isolated Vertex:** Vertex of degree $0$. **Pendant Vertex (Leaf):** Vertex of degree $1$. **Null Graph:** Graph with $E = \emptyset$.
  - **Regular Graph:** All vertices have the same degree $k$. *(May 2024 Q1: $4$-vertex regular non-complete graph = $C_4$, 2-regular.)*
  - **Subgraph $H$ of $G$:** $V(H) \subseteq V(G)$ and $E(H) \subseteq E(G)$.
  - **Vertex-disjoint subgraphs:** $V(H_1) \cap V(H_2) = \emptyset$ (automatically edge-disjoint).
  - **Edge-disjoint subgraphs:** $E(H_1) \cap E(H_2) = \emptyset$ (may share vertices).
  - **Applications of Graph Theory (April 2025 Q12a):** Computer networks (routing/Dijkstra), Electrical circuits (Kirchhoff's laws via cut-sets/circuits), Compiler register allocation (vertex coloring), Scheduling/Timetabling (bipartite matching/coloring), Project management (PERT/CPM DAGs).

**Grader Keywords:** **Alternating sequence**, **distinct vertices (path)**, **closed walk (circuit)**, **vertex-disjoint vs edge-disjoint**, **$k$-regular**.

**Memory Hook:** *"Walk = free roam; Path = no repeat vertices; Circuit = path that loops home."*

---

### Step 3: Rapid-Fire Check (Module 1)
1. **Q1 (3m):** Is a simple graph on $12$ vertices with two vertices of degree $1$, three of degree $3$, and seven of degree $10$ possible? *(Ans: No, sum of degrees $= 2+9+70 = 81$ is odd, violating Handshaking Lemma.)*
2. **Q2 (3m):** What is the maximum number of edges in a simple disconnected graph with $8$ vertices? *(Ans: $k=2 \implies \frac{(8-2)(8-2+1)}{2} = \frac{6 \times 7}{2} = 21$.)*
3. **Q3 (3m):** Draw a $2$-regular graph on $4$ vertices that is not complete, and state its chromatic number. *(Ans: $C_4$; $\chi(C_4) = 2$.)*

---

## Step 2: Module 2 — High-Frequency PYQ Answer Bank *(Priority #3)*

### Q2.1 Euler Graph: Definition & Necessary and Sufficient Theorem
- **Frequency:** **3/3 papers** (June 2023 Q3 [3m], Q13a [8m]; May 2024 Q14a [7m]; April 2025 Q4 [3m], Q13b [5m]).

**Exam-Ready Answer:**
- **Euler Line (Trail):** A closed walk containing every **edge** of $G$ exactly once. A connected graph containing an Euler line is an **Euler graph**.
- **Theorem:** A connected graph $G$ is an Euler graph **if and only if** every vertex of $G$ has **even degree**.
- **Proof:**
  - **($\Rightarrow$ Necessity):** Suppose $G$ has an Euler line $W$. Start and end at $v_0$. Every time $W$ passes through an intermediate vertex $v$, it uses 1 edge to enter and 1 edge to leave (contributing $2$ to $\deg(v)$). For the start/end vertex $v_0$, the first edge leaves and the last edge enters (also contributing $2$). Since every edge appears once in $W$, every vertex has **even degree**.
  - **($\Leftarrow$ Sufficiency):** Suppose all vertices of connected $G$ have even degree. Start at any vertex $v_0$ and trace a maximal trail $W$ without repeating edges. Since every vertex has even degree, whenever we enter a vertex $v \ne v_0$, at least one unused edge leaves $v$ — so the trail can only get stuck back at $v_0$, forming a closed walk $W$.
    - If $W$ uses all edges of $G$, done.
    - Otherwise, delete $E(W)$ from $G$ to get $G'$. Every vertex in $G'$ still has even degree, and since $G$ is connected, some component of $G'$ shares a vertex $v_i$ with $W$. Trace a closed walk $W'$ in $G'$ from $v_i$ and splice it into $W$ at $v_i$. Repeat until all edges are covered. $\blacksquare$
- **April 2025 Q4 Quick Check:** A $4$-cycle with diagonals intersecting at center $e$ (no left/right edges): outer vertices have degree $2$, center $e$ has degree $4$ $\implies$ **Eulerian**. Adding left/right vertical edges makes outer degrees $3$ (odd) $\implies$ **Not Eulerian**.

**Grader Keywords:** **Closed walk covering every edge**, **enter + leave = 2**, **maximal trail**, **splice closed walk $W'$**, **all degrees even**.

**Memory Hook:** *"To visit every bridge once and return home, every island needs an even number of bridges."*

---

### Q2.2 Hamiltonian Path/Circuit & Travelling Salesman Problem (TSP)
- **Frequency:** **3/3 papers** (June 2023 Q14a [7m], Q14b [7m]; May 2024 Q13a [7m]; April 2025 Q14a [6m], Q14b [8m]).

**Exam-Ready Answer:**
- **Hamiltonian Circuit:** A closed walk (cycle) that visits every **vertex** of $G$ exactly once (except start $=$ end).
- **Hamiltonian Path:** A path that visits every **vertex** of $G$ exactly once.
- **Graph with Hamiltonian Path but NO Hamiltonian Circuit (April 2025 Q14b):** Any path graph $P_n$ ($n \ge 2$), e.g., $v_1 - v_2 - v_3$ (or a cycle with a pendant vertex attached).
- **Travelling Salesman Problem (TSP):** Given $n$ cities (vertices) and distances/weights $w(u,v)$ on edges of a weighted complete graph $K_n$, find a **Hamiltonian circuit of minimum total weight** (visiting every city once and returning to start).
- **Worked TSP Example (April 2025 Q14a):**
  Vertices $A,B,C,D,E$ with edges: $AB=10, BC=40, CD=20, DE=14, EA=12, AC=22, AD=?\text{ No}, BE=12, BD=15, CE=30$.
  - Tour $A \to B \to D \to C \to E \to A$: $10 + 15 + 20 + 30 + 12 = 87$.
  - Tour $A \to E \to B \to D \to C \to A$: $12 + 12 + 15 + 20 + 22 = \mathbf{81}$.
  - Tour $A \to C \to D \to B \to E \to A$: $22 + 20 + 15 + 12 + 12 = \mathbf{81}$.
  - Check remaining tours (using $BC=40$ costs $>90$): minimum cost $= \mathbf{81}$ (e.g., $A-E-B-D-C-A$).
- **Note on Petersen Graph (May 2024 Q13a):** $10$ vertices, $3$-regular $\implies$ **Not Eulerian** (odd degrees) and **Not Hamiltonian** (known theorem; has a Hamiltonian path though).
- **Edge-Disjoint Hamiltonian Circuits in $K_n$ ($n \ge 3$ odd — June 2023 Q14b):** Every vertex in $K_n$ has degree $n-1$; each Hamiltonian circuit uses $2$ edges per vertex, giving $\frac{n-1}{2}$ edge-disjoint circuits (constructed by fixing vertex $n$ at center and rotating a zigzag path on $\{1,\dots,n-1\}$).

**Grader Keywords:** **Every vertex exactly once**, **minimum-weight Hamiltonian circuit**, **NP-hard**, **$\frac{n-1}{2}$ edge-disjoint circuits**.

**Memory Hook:** *"Euler = Every Edge; Hamiltonian = Every Head (vertex); TSP = Cheapest Hamiltonian cycle."*

---

### Q2.3 Directed Graphs: Types, Connectedness & Relation Matrix
- **Frequency:** **3/3 papers** (June 2023 Q4 [3m], Q13b [6m]; May 2024 Q4 [3m], Q5 [3m], Q13b [7m], Q14b [7m]; April 2025 Q3 [3m]).

**Exam-Ready Answer:**
- **Digraph Classification:**
  | Type | Definition | Example |
  | :--- | :--- | :--- |
  | **Simple Digraph** | No self-loops and no parallel (same-direction) arcs. | $a \to b \to c$ |
  | **Symmetric Digraph** | For every arc $(u,v)$, reverse arc $(v,u)$ also exists. | $a \leftrightarrow b$ |
  | **Asymmetric (Antisymmetric)** | At most one arc between any pair $\{u,v\}$; if $(u,v) \in E$, $(v,u) \notin E$. | Tournament / $a \to b$ |
  | **Balanced Digraph** | For every vertex $v$, $\text{in-deg}(v) = \text{out-deg}(v)$ (Eulerian digraph). *(Regular iff $\text{in-deg}(v) = \text{out-deg}(v) = k$ constant for all $v$.)* | Directed cycle $C_n$ |
  | **Equivalence Digraph** | Represents an equivalence relation (reflexive = self-loops at all $v$, symmetric = paired arcs, transitive). | Disjoint union of complete symmetric digraphs with self-loops |
- **Connectedness in Digraphs (April 2025 Q3, May 2024 Q13b):**
  - **Strongly Connected:** For every ordered pair $(u,v)$, there is a directed path from $u$ to $v$ **and** from $v$ to $u$ (e.g., directed cycle $a \to b \to c \to a$).
  - **Weakly Connected:** Underlying undirected graph (ignoring arc directions) is connected, even if not strongly connected (e.g., $a \to b \to c$).
- **Relation Matrix (May 2024 Q5):** $R = \text{"is greater than"}$ on $\{2,5,7,9\}$ ($M_{ij} = 1$ if $a_i > a_j$, else $0$):
  $$M_R = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 \\ 1 & 1 & 1 & 0 \end{pmatrix}.$$

**Grader Keywords:** **In-degree / out-degree**, **strongly vs weakly connected**, **underlying undirected graph**, **reflexive/symmetric/transitive**, **symmetric vs asymmetric**.

**Memory Hook:** *"Strong = two-way directed road everywhere; Weak = connected only if you ignore one-way signs."*

---

### Q2.4 Graph Operations: Union, Intersection, Ring Sum & Decomposition
- **Frequency:** **2/3 papers** (May 2024 Q3 [3m], April 2025 Q13a [9m]).

**Exam-Ready Answer:**
For $G_1 = (V_1, E_1)$ and $G_2 = (V_2, E_2)$:
1. **Union ($G_1 \cup G_2$):** $V = V_1 \cup V_2$, $E = E_1 \cup E_2$.
2. **Intersection ($G_1 \cap G_2$):** $V = V_1 \cap V_2$, $E = E_1 \cap E_2$ (only shared vertices and shared edges).
3. **Ring Sum ($G_1 \oplus G_2$):** $V = V_1 \cup V_2$, $E = (E_1 \cup E_2) \setminus (E_1 \cap E_2)$ (edges in $G_1$ OR $G_2$, **not both** — symmetric difference).
4. **Decomposition:** $G$ is decomposed into $G_1, G_2$ if $G_1 \cup G_2 = G$ and $E_1 \cap E_2 = \emptyset$ (edge-disjoint subgraphs covering all edges of $G$).
- **Worked Example (April 2025 Q13a):**
  - $G_1$: $V_1=\{1,2,3,4\}$, $E_1=\{x(1,2), y(1,3), z(2,3), w(3,4)\}$.
  - $G_2$: $V_2=\{1,2,3,5\}$, $E_2=\{x(1,2), y(1,3), a(1,5), b(3,5), c(2,3)\}$.
  - **Union ($G_1 \cup G_2$):** $V=\{1,2,3,4,5\}$, $E=\{x,y,z,w,a,b,c\}$ (note $z,c$ are parallel between $2,3$ if distinct edge labels, or shared if unlabeled — here distinct labels $z,c$).
  - **Intersection ($G_1 \cap G_2$):** $V=\{1,2,3\}$, $E=\{x,y\}$.
  - **Ring Sum ($G_1 \oplus G_2$):** $V=\{1,2,3,4,5\}$, $E=\{z,w,a,b,c\}$ ($x, y$ cancel out).

**Grader Keywords:** **Symmetric difference**, **$(E_1 \cup E_2) \setminus (E_1 \cap E_2)$**, **edge-disjoint decomposition**.

**Memory Hook:** *"Ring Sum = XOR on edges (keep edges that appear in exactly one graph)."*

---

### Step 3: Rapid-Fire Check (Module 2)
1. **Q1 (3m):** Give an example of a graph that is Eulerian but **not** Hamiltonian. *(Ans: Two triangles sharing one vertex — bowtie graph: degrees $2,2,4,2,2$ are all even so Eulerian, but shared vertex is a cut-vertex so not Hamiltonian.)*
2. **Q2 (3m):** When is a balanced digraph also a regular digraph? *(Ans: When $\text{in-deg}(v) = \text{out-deg}(v) = k$ for the same constant $k$ at every vertex $v$.)*
3. **Q3 (3m):** Find $G_1 \oplus G_2$ if $G_1 = K_3$ on $\{1,2,3\}$ with edges $\{e_1,e_2,e_3\}$ and $G_2$ has edges $\{e_2,e_3,e_4\}$. *(Ans: Edge set $\{e_1, e_4\}$ on the union of vertices.)*

---

## Step 2: Module 5 — High-Frequency PYQ Answer Bank *(Priority #4)*

### Q5.1 Matrix Representations: Adjacency, Incidence & Circuit Matrices + Rank
- **Frequency:** **3/3 papers** (June 2023 Q9 [3m], Q19a [5m], Q20a [6m]; May 2024 Q19a [7m], Q19b [7m], Q20a [7m]; April 2025 Q19a [7m], Q20a [7m]) + Model QP Q9 [3m], Q19a [7m], Q20a [4m].

**Exam-Ready Answer:**
For a graph $G$ with $n$ vertices and $e$ edges (no self-loops for $A(G)$):
1. **Adjacency Matrix $X(G)$ ($n \times n$):** $x_{ij} = 1$ (or weight $w_{ij}$) if $(v_i, v_j) \in E$, else $0$.
   - *Properties (April 2025 Q19a):* (i) Symmetric for undirected graphs ($X = X^T$); (ii) Row/column sum of $0/1$-matrix $= \deg(v_i)$; (iii) Diagonal entries are $0$ (if simple); (iv) $(i,j)$-entry of $X^k$ counts walks of length $k$ between $v_i$ and $v_j$.
2. **Incidence Matrix $A(G)$ ($n \times e$ over $\text{GF}(2)$):** $a_{ij} = 1$ if edge $e_j$ is incident on vertex $v_i$, else $0$.
   - *Property:* Every column has exactly two $1$'s $\implies$ sum of all $n$ rows $\equiv \mathbf{0} \pmod 2$.
3. **Circuit Matrix $B(G)$ ($q \times e$ over $\text{GF}(2)$):** One row per circuit $C_i$; $b_{ij} = 1$ if edge $e_j \in C_i$, else $0$.
   - *Orthogonality (Model QP Q9):* $A \cdot B^T \equiv \mathbf{0} \pmod 2$ (because any vertex $v_i$ has either $0$ or $2$ edges in common with any circuit $C_j$, so dot product is $0$ or $2 \equiv 0 \pmod 2$).

- **Theorem — Rank of $A(G)$ for a connected graph $G$ is $n - 1$ (May 2024 Q19b):**
  1. Since every column of $A(G)$ has two $1$'s, adding all $n$ rows mod $2$ gives the zero vector $\implies$ rows are linearly dependent $\implies \text{rank}(A) \le n - 1$.
  2. Suppose a proper subset of $k < n$ rows sums to $\mathbf{0} \pmod 2$. Let $V_1$ be those $k$ vertices and $V_2 = V \setminus V_1$ ($V_2 \ne \emptyset$).
  3. Since $G$ is connected, at least one edge $e_j$ connects $V_1$ to $V_2$. Its column has only **one** $1$ in the rows of $V_1$, so the sum in column $j$ is $1 \ne 0$, contradiction!
  4. Thus any $n-1$ rows are linearly independent $\implies \mathbf{\text{rank}(A) = n - 1}$. *(Deleting any 1 row gives the reduced incidence matrix $A_f$.)* $\blacksquare$

- **Worked Example (Unified $K_4 - e$ on $4$ vertices, $5$ edges):**
  ```text
     v1 ---e1--- v2
      |  \        |
     e4   e5     e2
      |      \    |
     v4 ---e3--- v3
  ```
  - **Adjacency $X$ ($4 \times 4$):**
    $$X = \begin{pmatrix} 0&1&1&1 \\ 1&0&1&0 \\ 1&1&0&1 \\ 1&0&1&0 \end{pmatrix}$$
  - **Incidence $A$ ($4 \times 5$, cols $e_1..e_5$):**
    $$A = \begin{pmatrix} 1&0&0&1&1 \\ 1&1&0&0&0 \\ 0&1&1&0&1 \\ 0&0&1&1&0 \end{pmatrix}$$
  - **Circuit Matrix $B$ ($3 \times 5$, circuits $C_1=\{e_1,e_2,e_5\},\; C_2=\{e_3,e_4,e_5\},\; C_3=\{e_1,e_2,e_3,e_4\}$):**
    $$B = \begin{pmatrix} 1&1&0&0&1 \\ 0&0&1&1&1 \\ 1&1&1&1&0 \end{pmatrix} \quad (\text{rank}(B) = e - n + 1 = 5 - 4 + 1 = 2).$$

**Grader Keywords:** **Mod-$2$ arithmetic**, **two $1$'s per column**, **connectedness contradiction**, **$A \cdot B^T \equiv 0 \pmod 2$**, **$\text{rank}(A)=n-1$**, **$\text{rank}(B)=e-n+1$**.

**Memory Hook:** *"Incidence = vertices $\times$ edges (rank $n-1$); Circuit = cycles $\times$ edges (rank $e-n+1$); and $AB^T = 0$."*

---

### Q5.2 Chromatic Number & 2-Chromatic Graph Theorems
- **Frequency:** **3/3 papers** (June 2023 Q10 [3m], Q20b [8m]; May 2024 Q10 [3m]; April 2025 Q10 [3m], Q19b [7m]).

**Exam-Ready Answer:**
- **Proper Coloring:** Assigning colors to vertices so no two adjacent vertices share the same color.
- **Chromatic Number $\chi(G)$:** Minimum number of colors needed for a proper coloring. A graph is **$k$-chromatic** if $\chi(G) = k$.
  - Examples: $\chi(K_n)=n$; $\chi(C_{2m})=2$; $\chi(C_{2m+1})=3$; $\chi(\text{Tree with } n\ge 2)=2$.
- **Theorem 1 (April 2025 Q19b): Every tree $T$ with $n \ge 2$ vertices is $2$-chromatic.**
  - *Proof:* Pick any vertex $r$ as root and color it Color $1$. For every other vertex $v$, there is a unique path from $r$ to $v$: color $v$ with **Color $1$ if $d(r,v)$ is even**, and **Color $2$ if $d(r,v)$ is odd**. Any edge $(u,v)$ connects vertices at distances differing by $1$ (opposite parities), so $u$ and $v$ get different colors. Since $n \ge 2$, at least one edge exists, so $\chi(T) \ge 2 \implies \chi(T) = 2$. $\blacksquare$
- **Theorem 2 (June 2023 Q20b): A graph $G$ ($\ge 1$ edge) is $2$-chromatic (bipartite) $\iff$ it has NO circuits of odd length.**
  - ($\Rightarrow$) Along any circuit of length $k$, colors must alternate $1,2,1,2,\dots$ back to start, forcing $k$ to be **even**. Thus no odd circuit can exist.
  - ($\Leftarrow$) Suppose $G$ has no odd circuits (assume connected; otherwise color each component). Pick $r$, color $v$ with Color $1$ if shortest distance $d(r,v)$ is even, Color $2$ if odd. Suppose two adjacent vertices $u, v$ received the same color (same parity of $d(r,u)$ and $d(r,v)$). Let $w$ be the last common vertex on the shortest paths $r \to u$ and $r \to v$. Then $d(w,u)$ and $d(w,v)$ have the same parity, so $d(w,u) + d(w,v) + 1$ (with edge $uv$) forms an **odd circuit**, contradiction! $\blacksquare$

**Grader Keywords:** **Chromatic number $\chi(G)$**, **bipartite**, **distance parity coloring**, **odd-length circuit contradiction**.

**Memory Hook:** *"Color by distance parity (even=1, odd=2) — an edge between same-parity nodes creates an odd cycle."*

---

### Q5.3 Chromatic Polynomial $P_G(\lambda)$ & Matchings / Coverings (Overview)
- **Frequency:** **2/3 papers** (April 2025 Q9 [3m], Q20b [7m]; May 2024 Q20b [7m]) + Model QP Q19b, Q20b.

**Exam-Ready Answer:**
- **Chromatic Polynomial $P_G(\lambda)$:** Number of ways to properly color $G$ using at most $\lambda$ colors.
  - **Key Formulas:** $P_{\overline{K_n}}(\lambda) = \lambda^n$; $P_{K_n}(\lambda) = \lambda(\lambda-1)\cdots(\lambda-n+1)$; $P_{\text{Tree}_n}(\lambda) = \lambda(\lambda-1)^{n-1}$.
  - **Deletion-Contraction Rule:** For any edge $e \in E(G)$, $P_G(\lambda) = P_{G-e}(\lambda) - P_{G/e}(\lambda)$.
  - **Worked Example (Diamond $K_4 - e$, CO6 Q3 / April 2025 Q20b):**
    Let $e$ be the diagonal of a $4$-cycle. Then $G-e = C_4$ and $G/e = P_3$ (path on $3$ vertices):
    $$P_G(\lambda) = \lambda(\lambda-1)(\lambda^2-3\lambda+3) - \lambda(\lambda-1)^2 = \mathbf{\lambda(\lambda-1)(\lambda-2)^2}.$$
- **Matching (April 2025 Q9):** A subset of edges $M \subseteq E$ such that no two edges in $M$ share a vertex (e.g., in $C_4$ with vertices $1$-$2$-$3$-$4$-$1$, $M=\{(1,2),(3,4)\}$ is a maximum/perfect matching).
- **Covering:** A subset of edges $g \subseteq E$ such that every vertex of $G$ is incident to at least one edge in $g$ (requires no isolated vertices). *(Theorem — May 2024 Q20b: $g$ is minimal iff $g$ contains no path of length $\ge 3$, because the middle edge of a $3$-edge path can be removed without uncovering any vertex.)*

**Grader Keywords:** **$P_G(\lambda)$**, **deletion-contraction $P_{G-e} - P_{G/e}$**, **independent edge set (matching)**, **edge covering**, **no path of length $\ge 3$**.

**Memory Hook:** *"Matching = edges don't touch; Covering = every vertex gets touched; Polynomial = count colorings by $\lambda$."*

---

### Step 3: Rapid-Fire Check (Module 5)
1. **Q1 (3m):** If $G$ is a connected graph with $7$ vertices and $12$ edges, what are the ranks of its incidence matrix $A(G)$ and circuit matrix $B(G)$? *(Ans: $\text{rank}(A) = 7-1 = 6$; $\text{rank}(B) = 12-7+1 = 6$.)*
2. **Q2 (3m):** Draw a $2$-chromatic graph on $3$ vertices and write its chromatic polynomial. *(Ans: Path $P_3$; $P_{P_3}(\lambda) = \lambda(\lambda-1)^2$.)*
3. **Q3 (3m):** A graph has chromatic polynomial $P_G(\lambda) = \lambda^4 - 4\lambda^3 + 5\lambda^2 - 2\lambda$. How many vertices and edges does it have? *(Ans: Degree $= 4 \implies n=4$; coefficient of $-\lambda^{n-1}$ gives $e = 4$.)*

---

## Step 2: Module 4 — High-Frequency PYQ Answer Bank *(Priority #5)*

### Q4.1 Euler's Formula for Planar Graphs ($f = e - n + 2$) & Consequences
- **Frequency:** **3/3 papers** (June 2023 Q17a [8m], May 2024 Q18a [8m], April 2025 Q18a [8m]) + Model QP Q7 [3m], Q17a [9m].

**Exam-Ready Answer:**
- **Planar Graph:** A graph that can be drawn on a plane without any two edges crossing (except at vertices). Such a drawing is a **plane graph**, dividing the plane into $f$ **faces (regions)** including the infinite exterior face.
- **Euler's Formula:** For any connected plane graph with $n$ vertices, $e$ edges, and $f$ faces:
  $$n - e + f = 2 \quad \Longleftrightarrow \quad f = e - n + 2.$$
- **Proof (Induction on $e$):**
  1. **Base case:** If $G$ is a tree ($e = n - 1$), $G$ has no circuits, so there is only $f = 1$ (exterior) face. Check: $n - (n-1) + 1 = 2$. Holds!
  2. **Inductive step:** Assume true for all connected plane graphs with $< e$ edges. If $G$ is not a tree, it contains at least one circuit. Pick an edge $e_0$ lying on a circuit (separating two distinct faces).
  3. Deleting $e_0$ merges those two faces into one ($f' = f - 1$), leaves $n' = n$ unchanged, and reduces edges to $e' = e - 1$, while $G - e_0$ remains connected.
  4. By inductive hypothesis: $n' - e' + f' = 2 \implies n - (e - 1) + (f - 1) = 2 \implies n - e + f = 2$. $\blacksquare$
- **Two Golden Non-Planarity Inequalities (Simple Connected Planar Graph, $n \ge 3$):**
  - Since every face has boundary length $\ge 3$ and each edge borders at most $2$ faces: $3f \le 2e \implies e \le 3n - 6$. *(Check $K_5$: $n=5, e=10 > 3(5)-6=9 \implies$ **Non-planar**!)*
  - If **triangle-free** (no $C_3$), every face has length $\ge 4$: $4f \le 2e \implies e \le 2n - 4$. *(Check $K_{3,3}$: $n=6, e=9 > 2(6)-4=8 \implies$ **Non-planar**!)*

**Grader Keywords:** **Plane embedding**, **infinite exterior region**, **induction on edges**, **merging 2 faces**, **$e \le 3n - 6$**, **$e \le 2n - 4$**.

**Memory Hook:** *"V - E + F = 2; cut a cycle edge to drop E by 1 and merge 2 faces (F drops by 1), keeping V - E + F constant."*

---

### Q4.2 Geometric Dual ($G^*$) & Kuratowski's Graphs
- **Frequency:** **3/3 papers** (June 2023 Q8 [3m], May 2024 Q18b [6m], April 2025 Q8 [3m] & Q17b [6m]) + Model QP Q8 [3m], Q18a [9m].

**Exam-Ready Answer:**
- **How to Draw the Geometric Dual $G^*$ (3 Steps):**
  1. Place one vertex $f_i^*$ inside **each face** $f_i$ of the plane graph $G$ (including the exterior face).
  2. For every edge $e$ of $G$ separating faces $f_i$ and $f_j$, draw a dual edge $e^*$ connecting $f_i^*$ and $f_j^*$ crossing $e$ once.
  3. **Special cases:** If $e$ has the *same* face $f_i$ on both sides (a pendant/cut-edge), $e^*$ is a **self-loop** at $f_i^*$. Parallel faces share **parallel** dual edges.
  - *Sanity Check:* $n^* = f$, $e^* = e$, $f^* = n$.
- **Worked Example (April 2025 Q17b):**
  Square with 1 diagonal + 1 self-loop at top-left + 1 parallel curved edge on right ($n=4, e=7 \implies f=5$ faces: $f_1$ inside loop, $f_2$ upper-left triangle, $f_3$ lower-right triangle, $f_4$ right lens, $f_5$ exterior).
  - Dual $G^*$ has $5$ vertices and $7$ edges: $(f_1^*, f_5^*)$, two parallel edges $(f_2^*, f_5^*)$, $(f_2^*, f_3^*)$, $(f_3^*, f_5^*)$, $(f_3^*, f_4^*)$, $(f_4^*, f_5^*)$.
- **Kuratowski's Theorem (April 2025 Q8, June 2023 Q8):**
  - A graph is **planar iff** it contains no subgraph homeomorphic (subdivision) to **$K_5$** (Kuratowski's first graph: $5$ vertices, $10$ edges, $4$-regular) or **$K_{3,3}$** (Kuratowski's second graph: $6$ vertices, $9$ edges, $3$-regular bipartite). Both are **non-planar**.

**Grader Keywords:** **Faces $\leftrightarrow$ vertices**, **cut-edge $\leftrightarrow$ self-loop**, **$n^* = f, e^* = e$**, **Kuratowski's $K_5$ and $K_{3,3}$**, **homeomorphic**.

**Memory Hook:** *"Put a dot in every room, and build a doorway across every wall to get $G^*$."*

---

### Q4.3 Cut-sets, Connectivity ($\kappa, \lambda$) & Circuit–Cut-set Intersection Theorem
- **Frequency:** **3/3 papers** (June 2023 Q7 [3m], Q17b [6m], Q18a [7m], Q18b [7m]; May 2024 Q9 [3m], Q17a [7m], Q17b [7m]; April 2025 Q7 [3m], Q17a [8m], Q18b [6m]).

**Exam-Ready Answer:**
- **Cut-set:** A **minimal** set of edges in a connected graph $G$ whose removal disconnects $G$ (leaves $2$ components), while removing any proper subset does not.
- **Edge Connectivity $\lambda(G)$:** Minimum number of edges whose removal disconnects $G$ (= size of the smallest cut-set).
- **Vertex Connectivity $\kappa(G)$:** Minimum number of vertices whose removal disconnects $G$ (or reduces it to $K_1$).
- **Fundamental Inequality:** $\kappa(G) \le \lambda(G) \le \delta(G) \le \lfloor \frac{2e}{n} \rfloor$ (where $\delta(G)$ is minimum vertex degree).
- **Worked Numerical (April 2025 Q7):** A square and a triangle-diamond joined at a **single shared vertex** $v$:
  - Removing $v$ alone disconnects them $\implies \mathbf{\kappa(G) = 1}$.
  - No bridge exists, and $v$'s incident edges on the square side form a 2-edge cut-set $\implies \mathbf{\lambda(G) = 2}$.
- **Theorem (April 2025 Q17a, May 2024 Q17a, June 2023 Q18b): Every circuit has an even number of edges in common with any cut-set.**
  - *Proof:* Let cut-set $S$ partition $V(G)$ into two disjoint vertex subsets $V_1$ and $V_2$ (every edge in $S$ has one end in $V_1$ and one in $V_2$). Consider any circuit $C$. Start at a vertex of $C$ in $V_1$ and traverse $C$ completely back to start. Every time $C$ crosses from $V_1$ to $V_2$ along an edge of $S$, it must eventually cross back from $V_2$ to $V_1$ along another edge of $S$ to return to $V_1$. Therefore, $C$ crosses between $V_1$ and $V_2$ an **even** number of times, so $|E(C) \cap S|$ is even ($0, 2, 4, \dots$). $\blacksquare$
- **Fundamental Circuit & Fundamental Cut-set (April 2025 Q18b):** Given a spanning tree $T$ of $G$:
  - Adding **one chord** (non-tree edge) to $T$ creates a unique circuit = **Fundamental Circuit**.
  - Removing **one branch** (tree edge) splits $T$ into $V_1, V_2$; all edges of $G$ connecting $V_1$ and $V_2$ form a **Fundamental Cut-set**.

**Grader Keywords:** **Minimal disconnecting edge set**, **$\kappa(G) \le \lambda(G) \le \delta(G)$**, **bipartition $V_1 \cup V_2$**, **even crossings**, **chord vs branch**.

**Memory Hook:** *"If you walk around a closed loop across a river ($V_1 | V_2$), you must cross the river an even number of times."*

---

### Step 3: Rapid-Fire Check (Module 4)
1. **Q1 (3m):** A connected planar graph has $6$ vertices, each of degree $4$. How many faces does it have? *(Ans: $2e = 6 \times 4 = 24 \implies e = 12 \implies f = 12 - 6 + 2 = 8$.)*
2. **Q2 (3m):** State the relationship between vertex connectivity $\kappa$, edge connectivity $\lambda$, and minimum degree $\delta$. *(Ans: $\kappa(G) \le \lambda(G) \le \delta(G)$.)*
3. **Q3 (3m):** Can a circuit and a cut-set share exactly $3$ edges? Justify. *(Ans: No; by the circuit–cut-set theorem, their intersection always has an even number of edges.)*
