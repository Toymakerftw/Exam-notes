# CST 202: Computer Organization and Architecture — 80/20 KTU Exam Prep

**Target:** Pass **40/100** | Safety Buffer **55–65/100** (KTU 2019 Scheme, S4 CSE)

## Source PDFs & Deduplication Audit

| Document | Course Code & Exam | QP Code | Role in Analysis |
| :--- | :--- | :--- | :--- |
| [Computer Organisation.pdf](./Computer%20Organisation.pdf) | **CST 202** Syllabus & Model QP | — | Official 5-module syllabus & Model QP |
| [cst-COA-JULY-2021.pdf](./PYQ/cst-COA-JULY-2021.pdf) | **CST 202** — July 2021 (S4) | `02000CST202052105` | Core PYQ #1 |
| [COA-JUNE-2022.pdf](./PYQ/COA-JUNE-2022.pdf) | **CST 202** — June 2022 (S4) | `02000CST202052101` | Core PYQ #2 |
| [COA-JUNE-2023.pdf](./PYQ/COA-JUNE-2023.pdf) | **CST 202** — June 2023 (S4/S2 PT) | `02000CST202052102` | Core PYQ #3 |
| [COA-MAY-2024.pdf](./PYQ/COA-MAY-2024.pdf) | **CST 202** — May 2024 (S4/S2 PT) | `0200CST202052401` | Core PYQ #4 |
| [COA-APRIL-2025.pdf](./PYQ/COA-APRIL-2025.pdf) | **CST 202** — April 2025 (S4/S2 PT) | `0200CST202042503` | Core PYQ #5 |
| [COA-JULY-2021.pdf](./PYQ/COA-JULY-2021.pdf) | **ITT 204** — July 2021 (IT Branch) | `02000ITT204052102` | **Distinct IT paper (NOT a duplicate)**; cross-checked for shared Mod 1–3 & Cache/DMA/Interrupt topics |

> **Deduplication Note:** `COA-JULY-2021.pdf` (`ITT204`) and `cst-COA-JULY-2021.pdf` (`CST202`) are **different exams**. All primary frequencies below are counted strictly out of the **5 distinct CST202 papers** (`5/5` = appeared in all 5 CST202 papers), with overlapping `ITT204` appearances noted separately.

---

## Step 1: Pass-Mark Strategy & Frequency Analysis

### Exam Blueprint (100 Marks, 3 Hours)
- **Part A:** 10 compulsory questions $\times$ 3 marks = **30 marks** (2 questions from each module).
- **Part B:** 5 modules $\times$ 14 marks = **70 marks** (attempt 1 out of 2 full questions per module; max 2 sub-divisions each).
- **Pass Threshold:** **40/100** external (with CIE + ESE $\ge 75/150$ overall). Aim for **60/100** to stay immune to strict valuation.

### The 80/20 Table — Top ~20% Topics = ~65–75% of Marks

| Rank | Topic | Module | CST202 Freq | Typical Marks | Exam Appearances |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | **Cache Mapping (Direct, Associative, Set-Associative) + Locality/Dirty Bit** | Mod 5 | **5/5** (+ITT204) | 8–12 | Jul'21 Q10,Q19a; Jun'22 Q20b; Jun'23 Q19b,Q20b; May'24 Q10; Apr'25 Q20b |
| 2 | **DRAM vs SRAM (Cell Structure, Refresh, DRAM Types)** | Mod 5 | **5/5** (+ITT204) | 3–10 | Jul'21 Q20a; Jun'22 Q10; Jun'23 Q9; May'24 Q19a; Apr'25 Q10,Q19b |
| 3 | **Interrupts (Sequence of Actions) & DMA (Cycle Steal vs Burst)** | Mod 5 | **5/5** (+ITT204) | 7–14 | Jul'21 Q19b,Q20b; Jun'22 Q9,Q19a; Jun'23 Q10,Q20a; May'24 Q9,Q19b,Q20b; Apr'25 Q19a,Q20a |
| 4 | **Booth's Multiplication Algorithm (Flowchart + Signed Trace)** | Mod 3 | **5/5** | 6–11 | Jul'21 Q5; Jun'22 Q4,Q16a; Jun'23 Q16a; May'24 Q16a; Apr'25 Q16b |
| 5 | **Pipeline Hazards (RAW/Structural/Control) & Resolution + Metrics** | Mod 3 | **5/5** (+ITT204) | 7–14 | Jul'21 Q6,Q15b,Q16b; Jun'22 Q6,Q15b,Q16b; Jun'23 Q4,Q6,Q15b,Q16b; May'24 Q6,Q15b,Q16b; Apr'25 Q6,Q15b,Q16a |
| 6 | **Array Multiplier (3x2 / 3x3 / 4x3) & Restoring Division** | Mod 3 | **5/5** | 6–10 | Jul'21 Q16a; Jun'22 Q5,Q15a; Jun'23 Q5,Q15a; May'24 Q5,Q15a; Apr'25 Q5,Q15a |
| 7 | **Single-Bus / 3-Bus Organization & Instruction Control Sequence** | Mod 1 | **5/5** (+ITT204) | 8–12 | Jul'21 Q11b; Jun'22 Q2,Q11a,Q12b; Jun'23 Q2,Q11b,Q12a; May'24 Q11b; Apr'25 Q11a,Q11b |
| 8 | **Internal CPU Architecture (PC, IR, MAR, MDR) & Addressing Modes** | Mod 1 | **5/5** (+ITT204) | 6–13 | Jul'21 Q1,Q2,Q11a; Jun'22 Q1,Q12a; Jun'23 Q1,Q11a; May'24 Q1,Q2,Q12a; Apr'25 Q2,Q12a |
| 9 | **8-bit Status Register (C, S, Z, V) & 4-bit Combinational Shifter** | Mod 2 | **5/5** (+ITT204) | 7–14 | Jul'21 Q13b,Q14a; Jun'22 Q14a,Q14b; Jun'23 Q3,Q14a; May'24 Q3,Q13a; Apr'25 Q3,Q13b,Q14b |
| 10 | **Microprogram Sequencer + Horizontal vs Vertical + PLA / 1-FF-per-State** | Mod 4 | **5/5** | 10–14 | Jul'21 Q7,Q8,Q17; Jun'22 Q7,Q8,Q17,Q18b; Jun'23 Q7,Q8,Q17,Q18b; May'24 Q7,Q8,Q17,Q18; Apr'25 Q7,Q8,Q17,Q18 |

### Module Priority Ranking (#1 Easiest/Highest-ROI $\rightarrow$ #5 Hardest/Skip)

| Priority | Module | Difficulty | Why This Rank? | Target Score |
| :---: | :--- | :---: | :--- | :---: |
| **#1** | **Module 5: I/O & Memory** | Easy | Pure diagrams & crisp theory (DRAM/SRAM cells, ROMs, Cache Mapping, DMA, Interrupts). Zero tricky derivations. | **17 / 20** |
| **#2** | **Module 3: Arithmetic & Pipelining** | Easy–Med | Highly mechanical algorithms (Booth's, Restoring Div, 3x2 Array Mult) + guaranteed Pipeline Hazards/Metrics. | **16 / 20** |
| **#3** | **Module 1: Basic Structure & CPU** | Medium | Fixed templates: Single-bus fetch+execute control steps, Addressing Modes, 3/2/1-address code, Endianness. | **14 / 20** |
| **#4** | **Module 2: RTL & Processor Logic** | Med–Hard | Circuit drawings required (MUX shifter, Adder/Subtractor, 1-stage Logic Unit, Status Register, Scratchpad/Accumulator). | **12 / 20** |
| **#5** | **Module 4: Control Logic Design** | Hard (Partial Skip) | Sign-magnitude control unit design (14m) is tedious. Grab 10–14m easily via Sequencer, Horizontal/Vertical, PLA & 1-FF/state. | **10 / 20** |

### Minimum Mastery Plan (Guarantees 55–69 Marks)
1. **Lock Module 5 + Module 3 completely** $\rightarrow$ **~33 marks** (more than 80% of the pass mark from just 2 modules!).
2. **Master the 3 fixed templates of Module 1** (Single-bus sequence, Addressing modes, 3/2/1-address + Endianness) $\rightarrow$ **+14 marks (47 total)**.
3. **Memorize 4 diagrams in Module 2** (Status Register, 4-bit Shifter, Adder/Subtractor, Scratchpad/Accumulator) $\rightarrow$ **+12 marks (59 total)**.
4. **Learn ONLY the 3 fast topics of Module 4** (Microprogram Sequencer, Horizontal vs Vertical, PLA / 1-FF-per-State; skip 14m sign-magnitude control circuit) $\rightarrow$ **+10 marks (69 total)**.

---

## Step 2: Module 5 — High-Frequency PYQ Answer Bank (Priority #1)

### Q5.1 Cache Memory Mapping Functions, Locality of Reference & Write Policies
- **Frequency:** **5/5 CST202** (+ `ITT204` Q7, Q17b, Q18a) — Jul'21 Q10(3m), Q19a(7m); Jun'22 Q20b(9m); Jun'23 Q19b(8m), Q20b(8m); May'24 Q10(3m); Apr'25 Q20b(9m).

**Exam-Ready Answer:**
- **Locality of Reference** (justifies cache existence):
  - **Temporal Locality:** Recently accessed instruction/data is likely to be accessed again soon (e.g., loops).
  - **Spatial Locality:** Addresses near a recently accessed location are likely to be accessed next (e.g., sequential code, arrays).
- **Three Cache Mapping Functions** (assume 16-bit main memory address = $64\text{ KB}$, Cache = $64\text{ lines}$, Block size = $16\text{ bytes} \Rightarrow \text{Offset} = 4\text{ bits}$):

```
1. DIRECT MAPPING:    Block j -> Cache Line (j mod 64)
   Physical Addr (16b): [ Tag (6b) | Line Index (6b) | Word/Byte Offset (4b) ]
   -> Fast lookup (1 comparator), lowest cost, highest conflict miss rate.

2. FULLY ASSOCIATIVE: Any Block -> Any Cache Line
   Physical Addr (16b): [ Tag (12b)                   | Word/Byte Offset (4b) ]
   -> Parallel search across all tags; lowest miss rate, expensive CAM hardware.

3. k-WAY SET-ASSOCIATIVE (e.g., 2-way => 32 sets): Block j -> Set (j mod 32)
   Physical Addr (16b): [ Tag (7b) | Set Index (5b)   | Word/Byte Offset (4b) ]
   -> Compares k=2 tags in parallel per set; best balance of speed, cost & miss rate.
```

| Parameter | Direct Mapping | Associative Mapping | Set-Associative ($k$-way) |
| :--- | :--- | :--- | :--- |
| **Placement** | Fixed line ($j \bmod m$) | Anywhere in cache | Any of $k$ lines in Set ($j \bmod S$) |
| **Comparators** | **1** (fastest check) | $m$ (all lines — slowest/costly) | **$k$** (moderate) |
| **Conflict Misses** | Highest (thrashing) | **Zero** conflict misses | Low |
| **Replacement Algo** | Not needed (fixed) | Needed (LRU/FIFO/Random) | Needed within set |

- **Numeric Formula (`ITT204` Jul'21 Q7):** Main Memory $= 32\text{ GB} = 2^{35}\text{ B}$ (35-bit addr), Cache $= 32\text{ KB}$, Block $= 1\text{ KB} = 2^{10}\text{ B}$:
  - $\text{Offset} = \log_2(1\text{ KB}) = \mathbf{10\text{ bits}}$
  - $\text{Lines} = 32\text{ KB}/1\text{ KB} = 32 = 2^5 \Rightarrow \text{Line Index} = \mathbf{5\text{ bits}}$
  - $\text{Tag} = 35 - 5 - 10 = \mathbf{20\text{ bits}}$
- **Read/Write Hit & Miss + Dirty Bit (`Jun'23` Q19b):**
  - **Read Hit:** Supply word from cache directly. **Read Miss:** Fetch block from main memory into cache (evict victim if full), forward word to CPU.
  - **Write Hit:**
    - *Write-Through:* Update both cache and main memory simultaneously (simple, slower).
    - *Write-Back:* Update **only cache** and set **Dirty Bit (Modified Bit) = 1**. Main memory is updated only when that block is evicted/replaced (reduces memory traffic).
  - **Write Miss:** *Write-Allocate* (load block to cache then write) or *No-Write-Allocate* (write directly to main memory).

- **Grader Keywords:** **Temporal/Spatial locality**, **Tag / Index / Offset**, **Comparator**, **Thrashing / Conflict miss**, **Write-Through vs Write-Back**, **Dirty bit**.
- **Memory Hook:** *Direct = assigned seat; Associative = sit anywhere; Set-Associative = assigned row, any seat.*

---

### Q5.2 Semiconductor RAMs (SRAM vs DRAM Cells, Refreshing & DRAM Types)
- **Frequency:** **5/5 CST202** (+ `ITT204` Q8, Q17a) — Jul'21 Q20a(7m); Jun'22 Q10(3m); Jun'23 Q9(3m); May'24 Q19a(7m); Apr'25 Q10(3m), Q19b(7m).

**Exam-Ready Answer:**
- **SRAM Cell (6-Transistor / Cross-Coupled Inverters):**
  - Uses a **bistable flip-flop** (cross-coupled inverters $T_1$–$T_4$ + pass transistors $T_5, T_6$).
  - **Why no refresh?** Current flows continuously from $V_{DD}$ to maintain the latched state as long as power is ON (`Jun'22` Q10).
- **DRAM Cell (1 Transistor + 1 Capacitor):**

```
      Word Line (WL)
          |
       +--+--+  (MOSFET Pass Transistor T)
Bit ---|     |---+
Line   +-----+   |
(BL)            ===  Storage Capacitor (C)
                 |
                GND
```
  - **Why constant refreshing?** The tiny storage capacitor **leaks charge** over milliseconds through the transistor/substrate, causing stored `1` to decay to `0`. A refresh cycle reads and rewrites each row periodically (every ~2–64 ms).
- **Two Main Types of DRAM (`Jul'21` Q20a, `Apr'25` Q19b):**

| Feature | Asynchronous DRAM (e.g., FPM, EDO) | Synchronous DRAM (SDRAM / DDR) |
| :--- | :--- | :--- |
| **Clocking** | No system clock; controlled by $\overline{RAS}/\overline{CAS}$ edges | Synchronized to **CPU system clock** |
| **Speed / Wait States** | Slower; CPU waits for memory handshake | Faster; supports **burst mode & pipelining** |
| **Usage** | Older systems | Modern main memory (DDR SDRAM transfers on both rising & falling clock edges) |

- **Grader Keywords:** **Cross-coupled inverters (bistable latch)**, **1T-1C cell**, **Charge leakage**, **$\overline{RAS}$/$\overline{CAS}$**, **Synchronous clock & Burst mode**.
- **Memory Hook:** *SRAM = Latch (remembers while powered); DRAM = Leaky Bucket (needs constant refilling/refresh).*

---

### Q5.3 Interrupts (Processor Reaction Sequence & Priority Schemes) + I/O Accessing
- **Frequency:** **5/5 CST202** (+ `ITT204` Q9, Q19a) — Jul'21 Q19b(7m); Jun'22 Q9(3m), Q19a(9m); Jun'23 Q10(3m); May'24 Q19b(7m); Apr'25 Q19a(7m).

**Exam-Ready Answer:**
- **Interrupt:** A hardware/software signal from an I/O device requesting immediate CPU service, suspending the current program cleanly.
- **Sequence of Actions When an Interrupt Occurs:**
  1. Device asserts `INTR` (Interrupt Request) line.
  2. CPU completes execution of the **current instruction**.
  3. CPU checks Interrupt Enable (`IE`) flag; if enabled, sends `INTA` (Interrupt Acknowledge).
  4. CPU **saves current context** (`PC` return address and Status Register/PSW) onto the **Stack**.
  5. CPU disables further interrupts (or masks lower priority) and loads `PC` with the starting address of the **ISR (Interrupt Service Routine)** using interrupt vector.
  6. **ISR executes** to service the I/O device.
  7. `RTI` / `IRET` instruction restores saved PSW and `PC` from stack $\rightarrow$ resumes original program.
- **Multiple Devices Priority (`ITT204` Q19a, Model QP Q19a):** **Daisy Chaining** (`INTA` passes serially from highest-priority device 1 $\rightarrow$ 2 $\rightarrow$ N), **Software Polling**, and **Vectored Interrupts** (device sends unique vector code).
- **Memory-Mapped I/O vs I/O-Mapped (Isolated) I/O (`Jun'23` Q10):**

| Feature | Memory-Mapped I/O | I/O-Mapped (Isolated) I/O |
| :--- | :--- | :--- |
| **Address Space** | Shared with Main Memory | Separate I/O address space |
| **Instructions** | Standard `LOAD`, `STORE`, `ADD` | Dedicated `IN`, `OUT` instructions |
| **Control Signals** | Common `MEMR`, `MEMW` | Separate `IOR`, `IOW` |

- **Grader Keywords:** **INTR / INTA**, **Finish current instruction**, **Push PC & PSW to Stack**, **ISR (Interrupt Service Routine)**, **Daisy chaining**, **Vectored interrupt**.
- **Memory Hook:** *Finish sentence $\rightarrow$ Bookmark page (Stack PC/PSW) $\rightarrow$ Answer door (ISR) $\rightarrow$ Resume reading.*

---

### Q5.4 Direct Memory Access (DMA): Cycle Stealing vs Burst Mode & Bus Arbitration
- **Frequency:** **4/5 CST202** (+ `ITT204` Q10, Q20b) — Jul'21 Q20b(7m); Jun'23 Q20a(6m); May'24 Q9(3m), Q20b(7m); Apr'25 Q20a(5m).

**Exam-Ready Answer:**
- **Why DMA increases CPU efficiency (`May'24` Q9):** Allows high-speed peripherals to transfer large data blocks **directly between I/O and Main Memory** without CPU intervention for every byte; CPU only initializes DMA registers (Starting Address, Word Count, R/W) and gets an interrupt upon completion.

```
+-----+   Address / Data / R/W    +--------+
| CPU |<=========================>| Memory |
+-----+         ^                 +--------+
   | BR (Hold)  | Bus Grant (BG)       ^
   v            |                      |
+-------------------+   Data/Ctrl  +--------+
|  DMA Controller   |<============>| I/O    |
| (AR, WC, Control) |              | Device |
+-------------------+              +--------+
```

- **Cycle Stealing DMA vs Burst (Block) Mode DMA:**

| Feature | Cycle Stealing DMA | Burst (Block) Mode DMA |
| :--- | :--- | :--- |
| **Bus Ownership** | Steals **1 memory cycle** per word when CPU doesn't need bus (or pauses CPU 1 cycle) | Holds bus continuously until **entire block** ($WC = 0$) is transferred |
| **CPU Impact** | CPU runs concurrently (minimal slowdown) | CPU is **halted/blocked** during transfer |
| **Advantage** | Good for real-time CPU responsiveness | **Fastest** bulk data transfer throughput |
| **Disadvantage** | Slower total block transfer | Starves CPU of memory access during burst |

- **Bus Arbitration (`Jun'23` Q20a):**
  - **Centralized:** Single Bus Arbiter decides grant via **Daisy Chaining**, Polling, or Independent Request (`BR`/`BG`). Simple, single point of failure.
  - **Distributed:** All devices participate equally via self-selection lines (no central arbiter; higher reliability, more control lines).

- **Grader Keywords:** **DMA Controller (Address Reg, Word Count)**, **Bus Request (`BR`) / Bus Grant (`BG`)**, **Cycle Stealing**, **Burst Mode**, **Centralized vs Distributed Arbitration**.
- **Memory Hook:** *Cycle Stealing = borrow car for 1 errand; Burst Mode = rent car for the whole week.*

---

### Q5.5 ROM Types & Memory Module Organization (2Mx8 using 512Kx8)
- **Frequency:** ROMs **4/5 CST202** (Jul'21 Q9, Jun'22 Q19b, May'24 Q20a, Apr'25 Q9); Memory Org **2/5 CST202** (Jun'22 Q20a, Jun'23 Q19a).

**Exam-Ready Answer:**
- **Types of ROM (Non-volatile memory for firmware/BIOS/bootloaders):**
  - **Masked ROM:** Programmed permanently at factory during fabrication.
  - **PROM:** One-time user-programmable by blowing fusible links.
  - **EPROM:** Erased by **UV light** through quartz window (entire chip erased at once), then reprogrammed.
  - **EEPROM:** Erased **electrically** byte-by-byte in-circuit (slower writes, limited endurance).
  - **Flash Memory:** Electrically erased in **blocks/sectors** (fast, used in SSDs/USB).
- **2M $\times$ 8 Memory Module using 512K $\times$ 8 Chips (`Jun'23` Q19a):**
  - Chips needed $= \frac{2\text{M} \times 8}{512\text{K} \times 8} = \mathbf{4\text{ chips}}$.
  - Module needs 21 address lines ($2^{21} = 2\text{M}$: $A_{20}\dots A_0$). Each chip uses 19 lines ($2^{19} = 512\text{K}$: $A_{18}\dots A_0$).
  - High-order bits $A_{20}, A_{19}$ feed a **2-to-4 Decoder** to select one chip's $\overline{CS}$ (`00` $\rightarrow$ Chip 0 ... `11` $\rightarrow$ Chip 3).

```
A20, A19 ---> [ 2-to-4 Decoder ] ---> CS0, CS1, CS2, CS3
A18..A0  ---------------------------> Connected in parallel to all 4 (512Kx8) chips
D7..D0   <==========================> Common 8-bit Bidirectional Data Bus
```

- **Grader Keywords:** **Non-volatile**, **Fusible links (PROM)**, **UV-erasable (EPROM)**, **Byte-erasable (EEPROM)**, **2-to-4 Decoder**, **Chip Select ($\overline{CS}$)**.
- **Memory Hook:** *PROM = ink pen; EPROM = sunlight eraser; EEPROM = electric spot-eraser.*

---

### Step 3: Rapid-Fire Check (Module 5)
1. *(3 marks)* A computer has 64 GB byte-addressable memory and a 4-way set-associative cache of 64 KB with 256-byte blocks. Calculate Tag, Set, and Offset bit widths. *(Hint: 64 GB = $2^{36}$, Sets = $\frac{64\text{ KB}}{4 \times 256\text{ B}} = 64 = 2^6$.)*
2. *(3 marks)* Why does an SRAM cell retain data without refreshing while a DRAM cell needs periodic refresh?
3. *(3 marks)* Differentiate between Cycle Stealing DMA and Burst Mode DMA on CPU blocking and transfer speed.

---

## Step 2: Module 3 — High-Frequency PYQ Answer Bank (Priority #2)

### Q3.1 Booth's Multiplication Algorithm (Flowchart + Signed Trace)
- **Frequency:** **5/5 CST202** — Jul'21 Q5(3m); Jun'22 Q4(3m), Q16a(8m); Jun'23 Q16a(6m); May'24 Q16a(7m); Apr'25 Q16b(7m).

**Exam-Ready Answer:**
- **Core Logic:** Handles signed **2's complement** numbers directly without sign conversion and **skips consecutive `0`s and `1`s** (reducing additions/subtractions by replacing a string of $k$ `1`s with one subtraction at the start `10` and one addition at the end `01`).
- **Rule on $(Q_0, Q_{-1})$:**
  - `00` or `11`: Do nothing $\rightarrow$ **Arithmetic Shift Right (ASR)** `(A, Q, Q_{-1})`.
  - `10`: $A \leftarrow A - M$ (end of 1s / start from LSB) $\rightarrow$ **ASR**.
  - `01`: $A \leftarrow A + M$ (end of 0s / end of 1s block) $\rightarrow$ **ASR**.

```
       [Start: A=0, Q-1=0, Count=n, M=Multiplicand, Q=Multiplier]
                                |
                                v
                     < Check (Q0, Q-1) >
             +------------------+------------------+
             | 10               | 01               | 00 or 11
             v                  v                  |
        [A <- A - M]       [A <- A + M]            |
             |                  |                  |
             +------------------+------------------+
                                |
                                v
                 [Arithmetic Shift Right (A, Q, Q-1)]
                 [Count <- Count - 1]
                                |
                          < Count == 0? > --No--> (Loop back)
                                | Yes
                                v
                       [Result in (A, Q)]
```

- **Verified Worked Trace 1 (`Jun'22` Q16a): Multiply $-5 \times -4$ (4-bit 2's complement)**
  - $M = -5 = \mathbf{1011}$, $-M = +5 = \mathbf{0101}$, $Q = -4 = \mathbf{1100}$, $n = 4$.

| Step | Action | $A$ | $Q$ | $Q_{-1}$ |
| :---: | :--- | :---: | :---: | :---: |
| Init | Initialize ($M=1011, -M=0101$) | `0000` | `1100` | `0` |
| 1 | $Q_0Q_{-1}=00 \rightarrow$ No op $\rightarrow$ ASR | `0000` | `0110` | `0` |
| 2 | $Q_0Q_{-1}=00 \rightarrow$ No op $\rightarrow$ ASR | `0000` | `0011` | `0` |
| 3 | $Q_0Q_{-1}=10 \rightarrow A \leftarrow A - M = 0101 \rightarrow$ ASR | `0010` | `1001` | `1` |
| 4 | $Q_0Q_{-1}=11 \rightarrow$ No op $\rightarrow$ ASR | `0001` | `0100` | `1` |

  - **Final Answer:** $AQ = 0001\,0100_2 = \mathbf{+20}$.

- **Verified Worked Trace 2 (`Jun'23` Q16a): Multiply $-7 \times -3$ (4-bit: $M=1001, -M=0111, Q=1101$)**
  - Init: `A=0000, Q=1101, Q-1=0`
  - Step 1 (`10`): $A \leftarrow 0111 \rightarrow$ ASR: `A=0011, Q=1110, Q-1=1`
  - Step 2 (`01`): $A \leftarrow 0011+1001 = 1100 \rightarrow$ ASR: `A=1110, Q=0111, Q-1=0`
  - Step 3 (`10`): $A \leftarrow 1110+0111 = 0101 \rightarrow$ ASR: `A=0010, Q=1011, Q-1=1`
  - Step 4 (`11`): No op $\rightarrow$ ASR: `A=0001, Q=0101, Q-1=1`
  - **Final Answer:** $AQ = 0001\,0101_2 = \mathbf{+21}$.

- **Grader Keywords:** **2's complement**, **Arithmetic Shift Right (sign-extending $A$)**, **Bit-pair scanning $(Q_0, Q_{-1})$**, **Recoding skips strings of 1s/0s**.
- **Memory Hook:** *`10` = Minus $M$ (1 becomes 0, go down); `01` = Plus $M$ (0 becomes 1, go up); Same bits = just Shift.*

---

### Q3.2 Restoring Division Algorithm & Divide Overflow
- **Frequency:** **4/5 CST202** — Jun'22 Q15a(6m); Jun'23 Q5(3m); May'24 Q5(3m); Apr'25 Q15a(10m).

**Exam-Ready Answer:**
- **Registers (unsigned $n$-bit division):** $A$ ($n+1$ bits, init $0$), $Q$ ($n$ bits, Dividend), $M$ ($n+1$ bits, Divisor), Count $= n$.
- **Algorithm Steps per Cycle:**
  1. **Shift Left** `(A, Q)` by 1 bit.
  2. **Subtract:** $A \leftarrow A - M$.
  3. **Test Sign of $A$:**
     - If $A < 0$ (MSB $= 1$): Set $Q_0 \leftarrow 0$ and **Restore** $A \leftarrow A + M$.
     - If $A \ge 0$ (MSB $= 0$): Set $Q_0 \leftarrow 1$ (keep $A$).
  4. Decrement Count; repeat until Count $= 0$. Final **Quotient in $Q$**, **Remainder in $A$**.

```
   [Start: A=0, Q=Dividend, M=Divisor, Count=n]
                        |
                        v
            [Shift Left (A, Q) by 1 bit]
                        |
                        v
                  [A <- A - M]
                        |
                   < Is A < 0? >
              +---------+---------+
              | Yes               | No
              v                   v
      [Q0 <- 0]               [Q0 <- 1]
      [A <- A + M (Restore)]      |
              +---------+---------+
                        |
                        v
               [Count <- Count - 1]
                        |
                 < Count == 0? > --No--> (Loop)
                        | Yes
                        v
            [Quotient = Q, Remainder = A]
```

- **Verified Worked Trace (`Jun'23` Q5): Divide $(1000)_2$ by $(11)_2$ ($8 \div 3$, $n=4$, $M=00011$)**

| Step | Operation | $A$ (5-bit) | $Q$ (4-bit) |
| :---: | :--- | :---: | :---: |
| Init | $M = 00011$ | `00000` | `1000` |
| 1 | Shift Left $(A,Q)$ | `00001` | `000_` |
|   | $A - M < 0 \Rightarrow Q_0=0$, Restore $A$ | `00001` | `0000` |
| 2 | Shift Left $(A,Q)$ | `00010` | `000_` |
|   | $A - M < 0 \Rightarrow Q_0=0$, Restore $A$ | `00010` | `0000` |
| 3 | Shift Left $(A,Q)$ | `00100` | `000_` |
|   | $A - M = 00001 \ge 0 \Rightarrow Q_0=1$ | `00001` | `0001` |
| 4 | Shift Left $(A,Q)$ | `00010` | `001_` |
|   | $A - M < 0 \Rightarrow Q_0=0$, Restore $A$ | `00010` | `0010` |

  - **Result:** Quotient $Q = \mathbf{0010_2 (2)}$, Remainder $A = \mathbf{00010_2 (2)}$.

- **Divide Overflow (`May'24` Q5, Model QP Q7):** Occurs when the quotient cannot fit in the $n$-bit $Q$ register (specifically when the high-order half of dividend $A \ge M$, or Divisor $M = 0$). Example (4-bit register): dividing `15` (`1111`) by `0` (`0000`) or dividing an 8-bit dividend `0011_0000` (`48`) by 4-bit divisor `0010` (`2`) gives quotient `24`, which overflows 4-bit $Q$ ($\max 15$). Hardware checks $A - M \ge 0$ *before* shifting and sets overflow flip-flop `DVF = 1`.

- **Grader Keywords:** **Shift Left `(A,Q)`**, **Trial subtraction $A \leftarrow A - M$**, **Restore $A \leftarrow A + M$ when $A<0$**, **Divide overflow (`DVF`)**.
- **Memory Hook:** *Shift, Subtract, Sign-check: Negative? Put 0 and Undo (Restore)!*

---

### Q3.3 Array Multiplier (3x2 / 3x3 / 4x3)
- **Frequency:** **5/5 CST202** — Jul'21 Q16a(8m); Jun'22 Q5(3m); Jun'23 Q15a(7m); May'24 Q15a(7m); Apr'25 Q5(3m).

**Exam-Ready Answer:**
- **Advantage:** Purely **combinational** (no clock/shift cycles); computes product in a single propagation delay.
- **Disadvantage (`Jun'23` Q15a):** High hardware cost ($m \times n$ AND gates + $(m-1)n$ adders) for large bit widths.
- **3 $\times$ 2 Array Multiplier (`Jun'22` Q5, `May'24` Q15a, `Apr'25` Q5):** Multiplicand $A = a_2 a_1 a_0$, Multiplier $B = b_1 b_0$ $\rightarrow$ 5-bit Product $P_4 P_3 P_2 P_1 P_0$ using **6 AND gates, 2 Half Adders (HA), 1 Full Adder (FA)**.

```
   a2b1      a1b1      a0b1       a2b0      a1b0      a0b0
    |         |         |          |         |         |
    |         |         +----+-----+---------+         |
    |         |              |     |                   v
    |         |           [ HA1 ]--c1                  P0
    |         |              |     |
    |         +--------+     |     v
    |                  |     |     P1
    |   a2b0 ----------+--+  |
    |                  v  v  v
    |                 [  FA1  ]--c2
    |                     |
    +--------------+      |
                   v      v
                 [  HA2  ]---> P3
                     |
                     +-------> P4 (Carry out), FA1 Sum -> P2
```
*(Column weights: $P_0 = a_0b_0$; $P_1, c_1 = \text{HA1}(a_1b_0, a_0b_1)$; $P_2, c_2 = \text{FA1}(a_2b_0, a_1b_1, c_1)$; $P_3, P_4 = \text{HA2}(a_2b_1, c_2)$.)*
- For **3 $\times$ 3** (`Jun'23` Q15a): 9 AND gates, 3 HAs, 3 FAs $\rightarrow$ 6-bit product $P_5\dots P_0$.
- For **4 $\times$ 3** (`Jul'21` Q16a): 12 AND gates, 4 HAs, 4 FAs (two 4-bit adder rows) $\rightarrow$ 7-bit product $P_6\dots P_0$.

- **Grader Keywords:** **Combinational multiplier**, **Partial products (AND gates)**, **Half Adder / Full Adder array**.
- **Memory Hook:** *$m \times n$ grid of AND gates = $m \times n$ bits; add diagonally down with HA/FA.*

---

### Q3.4 Pipelining: Classification, Performance Metrics & Hazards Resolution
- **Frequency:** **5/5 CST202** (+ `ITT204` Q6, Q15, Q16) — Jul'21 Q6,Q15b,Q16b; Jun'22 Q6,Q15b,Q16b; Jun'23 Q4,Q6,Q15b,Q16b; May'24 Q6,Q15b,Q16b; Apr'25 Q6,Q15b,Q16a.

**Exam-Ready Answer:**
- **Classification (`Jun'23` Q4, `May'24` Q6):**
  - **Unifunction vs Multifunction:** Unifunction executes one fixed operation (e.g., FP adder); Multifunction executes multiple operations via different stage interconnections.
  - **Static vs Dynamic:** Static allows only one configuration at a time (must drain before reconfiguring); Dynamic allows multiple configurations concurrently. *(Statement check `Jun'23` Q4: (i) **True** — every unifunctional pipeline has 1 fixed configuration so it is static, whereas a static pipeline can be multifunctional if drained between modes; (ii) **True** — dynamic pipelines must support $>1$ function so all dynamic are multifunctional, while a multifunctional pipeline can be static.)*
- **Instruction vs Arithmetic Pipeline (`Apr'25` Q15b):**
  - **Instruction Pipeline:** Overlaps stages of *different instructions* (`IF -> ID -> OF -> EX -> WB`).
  - **Arithmetic Pipeline:** Segments a *single complex arithmetic unit* (e.g., IEEE-754 FP addition: exponent compare $\rightarrow$ align mantissa $\rightarrow$ add $\rightarrow$ normalize).
- **Performance Metrics (`May'24` Q15b, `Apr'25` Q6) for $n$ instructions, $k$ stages, clock period $\tau$:**
  - **Clock Period ($\tau$):** $\tau = \max(\tau_i) + d_{\text{latch}}$ (slowest stage + latch delay).
  - **Non-pipelined time:** $T_1 = n \cdot k \cdot \tau$. **Pipelined time:** $T_k = (k + n - 1)\tau$.
  - **Speedup ($S_k$):** $S_k = \frac{n k}{k + n - 1}$ ($\to k$ as $n \to \infty$).
  - **Efficiency ($E_k$):** $E_k = \frac{S_k}{k} = \frac{n}{k + n - 1}$ ($\to 1$ as $n \to \infty$).
  - **Throughput ($H_k$):** $H_k = \frac{n}{(k + n - 1)\tau}$ instructions/sec ($\to 1/\tau$ as $n \to \infty$).

- **Three Pipeline Hazards & Resolutions (`Apr'25` Q16a, `Jun'22` Q15b/Q16b):**

| Hazard Type | Cause | Example | Resolution Techniques |
| :--- | :--- | :--- | :--- |
| **Structural** | Hardware resource conflict | Single memory port used by `IF` & `MEM` | Separate I-cache & D-cache (Harvard), duplicate ALU |
| **Data Hazard** | Instruction depends on result of prior in-flight instruction | **RAW** (True): `ADD R1,R2,R3` then `SUB R4,R1,R5` (also WAR, WAW) | **Operand Forwarding (Bypassing)**, **Stalling (Bubble/NOP)**, Compiler scheduling |
| **Control (Branch)** | Branch/Call changes `PC` after next instructions were fetched | `CALL 5000` followed by `MOV R2,R3` (`Jun'22` Q16b) | **Branch Prediction**, **Delayed Branching**, **Flush pipeline** |

```
Operand Forwarding (Eliminates RAW Stall):
  ADD R1, R2, R3 : [ IF ][ ID ][ EX ]--Result--+
  SUB R4, R1, R5 :       [ IF ][ ID ]<---------+--[ EX ][ WB ]
```

- **Grader Keywords:** **$S_k = \frac{nk}{k+n-1}$**, **RAW / WAR / WAW**, **Operand Forwarding / Bypassing**, **Pipeline Bubble (Stall)**, **Branch Prediction / Delayed Branch**, **Harvard split caches**.
- **Memory Hook:** *Structural = 1 bathroom for 2 people; Data = waiting for sibling's math answer; Control = wrong turn at fork.*

---

### Step 3: Rapid-Fire Check (Module 3)
1. *(3 marks)* Multiply `-6` and `+3` using 4-bit Booth's multiplication algorithm. Show `(A, Q, Q_{-1})` at each step.
2. *(3 marks)* A 5-stage pipeline has clock period $2\text{ ns}$ and executes 100 instructions. Find Speedup and Efficiency over an equivalent non-pipelined processor.
3. *(3 marks)* Identify the data and control hazards in: `ADD R1, R2, R3` $\rightarrow$ `SUB R4, R1, R5` $\rightarrow$ `BEQ R4, R0, LOOP` $\rightarrow$ `MUL R6, R7, R8`.

---

## Step 2: Module 1 — High-Frequency PYQ Answer Bank (Priority #3)

### Q1.1 Single-Bus & Three-Bus CPU Organization + Control Sequences
- **Frequency:** **5/5 CST202** (+ `ITT204` Q1, Q2, Q12a) — Jul'21 Q11b(10m); Jun'22 Q2(3m), Q11a(4m), Q12b(8m); Jun'23 Q2(3m), Q11b(4m), Q12a(9m); May'24 Q11b(7m); Apr'25 Q11a(9m), Q11b(5m).

**Exam-Ready Answer:**
- **Registers connected to BOTH Internal & External Bus (`Jun'22` Q2):** **MAR** (`MAR_in`, `MAR_outE`) and **MDR** (`MDR_in`, `MDR_out`, `MDR_inE`, `MDR_outE`).

```
   External Memory Bus (Address + Data + Control: Read/Write/MFC)
         ^                    ^
         |                    |
      [ MAR ]              [ MDR ]
         ^                    ^
=========|====================|================================== Internal CPU Bus
   |          |         |          |           |         |
[ PC ]     [ IR ]    [ R0..Rn ]  [ Y ]      [ Mux ]   [ Z ]
                                   |           ^         ^
                                   +---->[   ALU   ]-----+
                                   (Select4/SelectY, Add/Sub/Carry-in)
```

- **Control Sequence 1 — `ADD [R2], R3` on Single Bus (`Jun'22` Q12b, assuming `R3 <- Mem[R2] + R3`):**
  1. `PC_out, MAR_in, Read, Select4, Add, Z_in` *(Fetch addr, PC+4)*
  2. `Z_out, PC_in, Y_in, WMFC` *(Update PC, wait for instruction)*
  3. `MDR_out, IR_in` *(Load instruction into IR)*
  4. `R2_out, MAR_in, Read` *(Send effective address `[R2]` to memory)*
  5. `R3_out, Y_in, WMFC` *(Latch `R3` into `Y` while waiting for `Mem[R2]`)*
  6. `MDR_out, SelectY, Add, Z_in` *(Compute `Mem[R2] + R3`)*
  7. `Z_out, R3_in, End` *(Store result in `R3`)*

- **Control Sequence 2 — `LOAD 10(R2), R1` on Single Bus (`Apr'25` Q11b, `R1 <- Mem[10 + R2]`):**
  - Steps 1–3: *Standard Instruction Fetch (above)*.
  - Step 4: `Offset-field-of-IR_out, Y_in` *(Put offset `10` into `Y`)*
  - Step 5: `R2_out, SelectY, Add, Z_in` *(Compute EA = `10 + R2`)*
  - Step 6: `Z_out, MAR_in, Read`
  - Step 7: `WMFC`
  - Step 8: `MDR_out, R1_in, End`

- **Single-Bus vs Three-Bus Organization (`Jun'22` Q11a, `Jun'23` Q12a):**
  - **Single-Bus:** Cheap, needs temporary latches `Y` and `Z` because only 1 transfer per clock; `PC+4` takes 2 steps.
  - **Three-Bus (Bus A, Bus B $\to$ ALU $\to$ Bus C):** Eliminates `Y` and `Z`; two operands + `ALU` result move in **1 clock cycle** (e.g., `R1_outA, R2_outB, Add, R3_inC`), and dedicated `Incrementer` updates `PC` in Step 1!

- **Grader Keywords:** **`MAR` / `MDR`**, **`Y` & `Z` latches**, **`WMFC` (Wait for Memory Function Completed)**, **`Select4 / SelectY`**, **`End` signal**, **3-Bus parallel transfer**.
- **Memory Hook:** *Fetch = `PC->MAR, PC+4, WMFC, MDR->IR`; Execute = `Address->MAR, WMFC, Y + MDR -> Z -> Dest`.*

---

### Q1.2 Internal CPU Registers, Instruction Cycle & Condition Codes
- **Frequency:** **5/5 CST202** — Jul'21 Q2(3m); Jun'22 Q12a(6m); Jun'23 Q1(3m), Q12b(5m); May'24 Q1(3m); Apr'25 Q2(3m), Q12a(8m), Q12b(6m).

**Exam-Ready Answer:**
- **Special Purpose Registers (`May'24` Q1, `Apr'25` Q2):**
  - **PC (Program Counter):** Holds memory address of the **next instruction** to be fetched.
  - **MAR (Memory Address Register):** Holds address of memory location being read/written.
  - **MDR (Memory Data Register):** Two-way buffer holding data/instruction transferred to/from memory.
  - **IR (Instruction Register):** Holds the **currently executing instruction** for decoding.
- **Instruction Execution Cycle:** **Fetch** (`PC -> MAR -> Memory -> MDR -> IR`, `PC <- PC+4`) $\rightarrow$ **Decode** (Control Unit decodes opcode) $\rightarrow$ **Operand Fetch** $\rightarrow$ **Execute** (ALU) $\rightarrow$ **Write Back** (store result & update flags).
- **Condition Codes (Status Flags) (`Jun'23` Q12b, `Apr'25` Q12b):** Stored in PSW/Status Register to guide conditional branches (`BEQ`, `BGT`, `JC`):
  - **N / S (Negative/Sign):** `1` if MSB of result is `1`.
  - **Z (Zero):** `1` if result is `0`.
  - **V (Overflow):** `1` if signed arithmetic overflows.
  - **C (Carry):** `1` if unsigned carry-out / borrow occurs.

- **Grader Keywords:** **PC, MAR, MDR, IR**, **Fetch–Decode–Execute cycle**, **Condition codes (N/S, Z, V, C)**, **Conditional branching**.
- **Memory Hook:** *PC points, MAR knocks, MDR carries, IR reads the recipe.*

---

### Q1.3 Addressing Modes & HLL Construct Mapping
- **Frequency:** **4/5 CST202 directly** (+ implied in `Apr'25` Q11b, + `ITT204` Q11a) — Jul'21 Q1(3m), Q11a(4m); Jun'22 Q1(3m); Jun'23 Q11a(10m); May'24 Q2(3m), Q12a(7m).

**Exam-Ready Answer:**

| Mode | Syntax & EA Formula | Example | HLL Construct (`Jul'21` Q11a) |
| :--- | :--- | :--- | :--- |
| **Immediate** | Operand in instruction | `MOVE #25, R0` ($R0 \leftarrow 25$) | **Constants** (`const int x = 25`) |
| **Direct (Absolute)** | $EA = \text{Addr}$ | `MOVE LOC, R0` ($R0 \leftarrow M[\text{LOC}]$) | **Variables** (`a = b`) |
| **Register** | $EA = R_i$ | `ADD R1, R2` ($R2 \leftarrow R1 + R2$) | Local register vars |
| **Register Indirect** | $EA = [R_i]$ | `MOVE (R1), R0` ($R0 \leftarrow M[R_1]$) | **Pointers** (`*ptr`) |
| **Indexed** | $EA = X + [R_i]$ | `LOAD 20(R1), R0` ($R0 \leftarrow M[20+R_1]$) | **Arrays** (`arr[i]`) |
| **Auto-Increment** | Use $[R_i]$, then $R_i \leftarrow R_i + d$ | `MOVE (R1)+, R0` | Loops / Stack **POP** |
| **Auto-Decrement** | $R_i \leftarrow R_i - d$, then use $[R_i]$ | `MOVE -(R1), R0` | Stack **PUSH** |

- **Grader Keywords:** **Effective Address (EA)**, **Immediate vs Direct vs Indirect**, **Indexed (`X(Ri)`)**, **Auto-increment / Auto-decrement (`d` = operand size)**.
- **Memory Hook:** *Immediate = number in hand; Direct = house address; Indirect = note pointing to house; Indexed = street + house #.*

---

### Q1.4 Instruction Formats (3/2/1-Address) & Byte Ordering (Big vs Little Endian)
- **Frequency:** Formats **3/5 CST202** (Jun'22 Q11b, May'24 Q12b, Apr'25 Q1); Endianness **2/5 CST202** (Jul'21 Q12b, May'24 Q11a).

**Exam-Ready Answer:**
- **Evaluate $X = (A + B) * (C + D)$ (`Jun'22` Q11b, `Apr'25` Q1):**
  - **3-Address:** `ADD R1, A, B` ; `ADD R2, C, D` ; `MUL X, R1, R2` *(shortest code, longest instruction)*.
  - **2-Address:** `MOV R1, A` ; `ADD R1, B` ; `MOV R2, C` ; `ADD R2, D` ; `MUL R1, R2` ; `MOV X, R1`.
  - **1-Address (Accumulator `AC`):** `LOAD A` ; `ADD B` ; `STORE T` ; `LOAD C` ; `ADD D` ; `MUL T` ; `STORE X`.
- **Big Endian vs Little Endian (`Jul'21` Q12b `"Johnson"` at `1000` & `1004`):**
  - `"Johnson"` ASCII hex: `4A, 6F, 68, 6E, 73, 6F, 6E` (+ unused `XX`).
  - **Big Endian** (MSB at lowest byte address `1000`):
    - Word `1000`: `[1000]=4A | [1001]=6F | [1002]=68 | [1003]=6E` $\rightarrow$ **`4A 6F 68 6E`**
    - Word `1004`: `[1004]=73 | [1005]=6F | [1006]=6E | [1007]=XX` $\rightarrow$ **`73 6F 6E XX`**
  - **Little Endian** (LSB at lowest byte address `1000`; word shown MSB$\to$LSB `[1003][1002][1001][1000]`):
    - Word `1000` (MSB$\to$LSB): **`6E 68 6F 4A`** (`[1000]=4A, [1001]=6F, [1002]=68, [1003]=6E`)
    - Word `1004` (MSB$\to$LSB): **`XX 6E 6F 73`** (`[1004]=73, [1005]=6F, [1006]=6E, [1007]=XX`)

- **Grader Keywords:** **Accumulator (`AC`)**, **MSB at lowest address (Big Endian)**, **LSB at lowest address (Little Endian)**.
- **Memory Hook:** *Big Endian = Big end (MSB) sits first at address 0; Little Endian = Little end (LSB) sits first.*

---

### Step 3: Rapid-Fire Check (Module 1)
1. *(3 marks)* Write the single-bus control sequence for the unconditional branch instruction `BR LABEL` (where `LABEL` is an offset in `IR`).
2. *(3 marks)* Convert `C <- [A] + [B]` into 3-address, 2-address, and 1-address instruction sequences.
3. *(3 marks)* Store the 32-bit hex word `0x12345678` at byte address `2000` in Big Endian and Little Endian formats.

---

## Step 2: Module 2 — High-Frequency PYQ Answer Bank (Priority #4)

### Q2.1 8-Bit ALU Status Register (C, S, Z, V Flags)
- **Frequency:** **5/5 CST202** — Jul'21 Q13b(7m); Jun'22 Q14a(8m); Jun'23 Q14a(6m); May'24 Q13a(7m); Apr'25 Q13b(8m).

**Exam-Ready Answer:**

```
  F7 F6 F5 F4 F3 F2 F1 F0   (8-bit ALU Output)     C7 (Carry-in to MSB), C8 (Carry-out)
   |  |  |  |  |  |  |  |                           |                      |
   |  +--+--+--+--+--+--+-->[ 8-input NOR ]--> Z    +------->( XOR )<------+
   |                                                            |
   +----------------------------------------------> S           v
                                                                V      C (= C8)
```

- **Four Status Flags & Examples (`Apr'25` Q13b):**
  1. **Carry (`C = C8`):** Set when unsigned addition produces carry-out (e.g., `11111111 + 00000001 = (1)00000000` $\Rightarrow C=1$).
  2. **Zero (`Z = NOR(F7..F0)`):** Set when all 8 ALU output bits are `0` (e.g., `01010101 XOR 01010101 = 00000000` $\Rightarrow Z=1$).
  3. **Sign (`S = F7`):** Set when MSB of result is `1` (negative in 2's complement, e.g., `00000010 - 00000101 = 11111101` $\Rightarrow S=1$).
  4. **Overflow (`V = C7 XOR C8`):** Set when signed addition of two same-sign numbers produces opposite sign (e.g., `01111111 (+127) + 00000001 (+1) = 10000000 (-128)`; here $C_7=1, C_8=0 \Rightarrow V=1$).

- **Grader Keywords:** **8-input NOR gate (`Z`)**, **$V = C_7 \oplus C_8$**, **Signed overflow**, **MSB $F_7$ (`S`)**.
- **Memory Hook:** *Zero = big NOR; Sign = $F_7$; Carry = $C_8$; Overflow = $C_7 \oplus C_8$.*

---

### Q2.2 4-Bit Combinational Logic Shifter & Shift Micro-Operations
- **Frequency:** **5/5 CST202** (+ `ITT204` Q14a) — Jul'21 Q14a(10m); Jun'22 Q14b(6m); Jun'23 Q3(3m); May'24 Q3(3m); Apr'25 Q3(3m), Q14b(6m).

**Exam-Ready Answer:**
- **4-Bit Combinational Shifter (`Jul'21` Q14a & `Model QP` Q14a):** Built using **four 4-to-1 MUXes** driven by selection lines `H1, H0`:

| `H1` | `H0` | Operation (`Jul'21` Q14a) | `S3` | `S2` | `S1` | `S0` |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| `0` | `0` | `S <- 0` (Clear) | `0` | `0` | `0` | `0` |
| `0` | `1` | `S <- shl F` (Shift Left) | `F2` | `F1` | `F0` | `IR` (`0`) |
| `1` | `0` | `S <- shr F` (Shift Right) | `IL` (`0`) | `F3` | `F2` | `F1` |
| `1` | `1` | `S <- F` (No Shift) | `F3` | `F2` | `F1` | `F0` |

```
   0   F2  IL  F3       0   F1  F3  F2       0   F0  F2  F1       0   IR  F1  F0
   |   |   |   |        |   |   |   |        |   |   |   |        |   |   |   |
  [0   1   2   3]      [0   1   2   3]      [0   1   2   3]      [0   1   2   3]
  |  4x1 MUX 3  |<-H1H0|  4x1 MUX 2  |<-H1H0|  4x1 MUX 1  |<-H1H0|  4x1 MUX 0  |
  +------+------+      +------+------+      +------+------+      +------+------+
         v                    v                    v                    v
         S3                   S2                   S1                   S0
```
*(For `Jun'22` Q14b `Shrl`, `clear`, `Load all 1s`: map `00->0`, `01->shr`, `10->1`, `11->F` on the 4 MUX inputs.)*

- **Shift Micro-Operation Types (`Apr'25` Q3 on `11100111`):**
  - **Logical Right Shift (`shr`):** Shifts bits right, inserts `0` at MSB $\rightarrow$ `01110011`.
  - **Circular Right Shift (`cil`/`cir`):** LSB wraps around to MSB $\rightarrow$ `11110011`.
  - **Arithmetic Right Shift (`ashr`):** Preserves sign bit (MSB stays `1`) $\rightarrow$ `11110011`.

- **Grader Keywords:** **4-to-1 Multiplexer**, **Select lines `H1, H0`**, **Logical vs Circular vs Arithmetic shift**, **Serial inputs $I_L, I_R$**.
- **Memory Hook:** *Logical fills `0`; Circular wraps LSB$\leftrightarrow$MSB; Arithmetic guards the Sign bit.*

---

### Q2.3 Processor Organizations (Scratchpad, Two-Port, Common Bus, Accumulator)
- **Frequency:** **5/5 CST202** (+ `ITT204` Q13b) — Jul'21 Q3(3m), Q13a(7m); Jun'22 Q13a(10m); Jun'23 Q13b(5m); May'24 Q4(3m), Q13b(7m), Q14b(7m); Apr'25 Q13a(6m).

**Exam-Ready Answer:**
- **Three Processor Organizations (`Jun'22` Q13a):**
  1. **Scratchpad Memory:** Fast internal register file ($R_0\dots R_n$) using a **single-port** read/write; requires **two clock cycles** (or two temporary latches A & B) to feed two operands to ALU (`Jul'21` Q3).
  2. **Two-Port Memory:** Register file has **two independent read ports (A & B)** and one write port; **fetches two operands simultaneously in 1 cycle** (faster than scratchpad).
  3. **Accumulator (`AC`) Organization:** Single dedicated register `AC` holds one ALU operand and receives the result (`AC <- AC op DR`). Simplifies instructions (1-address) and reduces register-select bits (`May'24` Q14b).

```
(i) Two-Port Organization:                 (ii) Accumulator Organization:
  +-----------------------+                      [ Bus / Memory ] ---> [ DR ]
  |  Two-Port Reg File    |                                               |
  |  Port A       Port B  |                       +--------+              |
  +----+------------+-----+                       v        |              v
       |            |                          [ AC ]----->(    ALU    )<--+
       v            v                                           |
     [      ALU      ] ---> Shifter ---> Back to RegFile        +---> Back to AC
```

- **Control Word (`May'24` Q13b):** Binary word specifying `SELA | SELB | SELD | OPR | H` to execute one micro-operation in 1 clock cycle (e.g., `R2 <- R3 + R4`: `SELA=011(R3), SELB=100(R4), SELD=010(R2), OPR=ADD, H=No-Shift`).

- **Grader Keywords:** **Scratchpad vs Two-port**, **Simultaneous dual-operand read**, **Accumulator (`AC`)**, **Control Word (`SELA, SELB, SELD, OPR`)**.
- **Memory Hook:** *Scratchpad = 1 door (2 trips); Two-port = 2 doors (1 trip); Accumulator = always keeps one hand on `AC`.*

---

### Q2.4 Arithmetic Adder/Subtractor Circuit & 1-Stage Logic Unit
- **Frequency:** **4/5 CST202** (+ `ITT204` Q4, Q14b) — Jun'22 Q13b(4m); Jun'23 Q13a(9m), Q14b(8m); May'24 Q14a(7m); Apr'25 Q4(3m), Q14a(8m).

**Exam-Ready Answer:**
- **Adder/Subtractor with Selection $S$ (`Jun'23` Q13a, `Apr'25` Q14a):**
  - Uses $n$-bit Parallel Adder + XOR gates on $B_i$ (**True/Complement circuit**, `Jun'22` Q13b), with $C_{\text{in}} = S$:
    - $S = 0$: $B_i \oplus 0 = B_i$, $C_{\text{in}} = 0 \Rightarrow Y = \mathbf{A + B}$.
    - $S = 1$: $B_i \oplus 1 = B_i'$, $C_{\text{in}} = 1 \Rightarrow Y = \mathbf{A + B' + 1 = A - B}$.

```
   A_i      B_i ----+
    |               v
    |         ( XOR Gate ) <--- S (Control: 0=Add, 1=Sub)
    |               |           |
    v               v           v (Cin = S)
  [   Full Adder (FA_i)   ] <--- Carry_in
              |
              v
             Y_i
```

- **1-Stage Logic Unit (`May'24` Q14a) & Using Binary Adder for Logic (`Jun'23` Q14b):**
  - **Logic Unit:** 4-to-1 MUX driven by $(S_1, S_0)$ selecting `00 -> AND (Ai.Bi)`, `01 -> OR (Ai+Bi)`, `10 -> XOR (Ai⊕Bi)`, `11 -> NOT (Ai')`.
  - **Using Binary Adder for Logic (`Jun'23` Q14b):** Set $C_{\text{in}} = 0$ and force carry propagation off, or use MUX on $B_i$ + $C_{\text{in}}=0$ with Half-Adder outputs: Sum $= A \oplus B$, Carry $= A \cdot B$, etc.

- **Grader Keywords:** **True/Complement XOR gate**, **$C_{\text{in}} = S$**, **2's complement subtraction ($A + B' + 1$)**, **4-to-1 MUX logic stage**.
- **Memory Hook:** *`XOR` with `S=1` flips `B`, and `Cin=1` adds the `+1` for 2's complement.*

---

### Step 3: Rapid-Fire Check (Module 2)
1. *(3 marks)* Given 8-bit $A = 0110\,0100$ (`+100`) and $B = 0101\,0000$ (`+80`), find `A + B` and determine the 4 status flags `(C, S, Z, V)`.
2. *(3 marks)* Design the hardware circuit to implement the RTL statements: `T1: C <- A` and `T5: C <- B` (`Jul'21` Q4).
3. *(3 marks)* Give the truth table of a 1-stage Logic Unit implementing `AND, OR, XOR, NOT` using a 4-to-1 MUX.

---

## Step 2: Module 4 — High-Frequency PYQ Answer Bank (Priority #5 — Smart Partial Coverage)

> **80/20 Strategy:** Focus on **Q4.1–Q4.3** (10–14 easy marks every exam). **Skip** the tedious 14-mark Sign-Magnitude Add/Sub Control Circuit (`Jul'21` Q18 / `Jun'23` Q18a) unless targeting 90+.

### Q4.1 Microprogram Sequencer & Microprogrammed Control Unit
- **Frequency:** **5/5 CST202** — Jul'21 Q17(14m); Jun'22 Q7(3m), Q17a(10m), Q18a(8m); Jun'23 Q17b(6m); May'24 Q8(3m), Q17b(7m); Apr'25 Q7(3m), Q17a(10m), Q18b(4m).

**Exam-Ready Answer:**
- **Key Terminology (`Apr'25` Q18b):**
  - **Control Word:** Binary string of 1s and 0s representing all control signals active in 1 clock cycle.
  - **Microinstruction:** Control word + next-address info stored at one location in Control Memory (ROM).
  - **Microroutine:** Sequence of microinstructions implementing **one machine instruction** (e.g., `ADD`).
  - **Microprogram:** Complete collection of all microroutines in Control Memory.
- **Microprogram Sequencer (Next Address Generator) (`Jul'21` Q17a, `Jun'22` Q17a, `Apr'25` Q17a):**

```
  External/IR Opcode ---> [ Mapping Logic ] --+
  Branch Addr (from CM) --------------------+ |
  Subroutine Register (SBR) ----------------+ |
  CAR + 1  <--- [ Incrementer ] <---+       | |
                     ^              |       v v
                     |          [  4-to-1 MUX1  ] <--- Select (from Branch Logic / Status)
                     |                  |
                     +---- [ CAR (Control Addr Reg) ]
                                        |
                                        v
                           [ Control Memory (ROM) ] ---> [ CDR / MIR ] ---> Control Signals
```

- **4 Next-Address Sources selected by `MUX1`:**
  1. `CAR + 1` (sequential execution).
  2. Branch address from microinstruction (conditional/unconditional jump).
  3. External opcode mapping (starting address of new instruction's microroutine).
  4. Subroutine Register `SBR` (return from micro-subroutine).
- **Why Flexible? (`Apr'25` Q7, `May'24` Q17a):** Modifying/adding instructions only requires updating Control Memory contents (firmware), unlike rewiring gates in Hardwired Control.

- **Grader Keywords:** **Control Address Register (`CAR`)**, **Control Memory (ROM)**, **Mapping Logic**, **Subroutine Register (`SBR`)**, **Control Word / Microroutine**.
- **Memory Hook:** *`CAR` drives the ROM; `MUX1` chooses: Next step (`CAR+1`), Jump, New Opcode, or Return (`SBR`).*

---

### Q4.2 Horizontal vs Vertical Microinstructions
- **Frequency:** **4/5 CST202** — Jul'21 Q8(3m); Jun'22 Q17b(4m); Jun'23 Q7(3m); Apr'25 Q17b(4m).

**Exam-Ready Answer:**

| Parameter | Horizontal Microinstruction | Vertical Microinstruction |
| :--- | :--- | :--- |
| **Format / Encoding** | **Unencoded** (1 bit per control signal) | **Encoded** ($n$ bits represent $2^n$ mutually exclusive signals) |
| **Word Length & Memory** | **Long** word $\rightarrow$ **Large** Control Memory | **Short** word $\rightarrow$ **Small** Control Memory |
| **Hardware & Speed** | **No decoders** needed $\rightarrow$ **Faster** | Requires **decoders** $\rightarrow$ **Slower** |
| **Parallelism** | **High** (many micro-ops simultaneously) | **Low** (1 micro-op per field) |

- **Grader Keywords:** **Unencoded vs Encoded**, **Decoder delay**, **Parallelism**, **Control memory size**.
- **Memory Hook:** *Horizontal = Wide, Direct, Fast, Parallel; Vertical = Compact, Decoded, Slower.*

---

### Q4.3 Hardwired Control: PLA Control & One Flip-Flop per State
- **Frequency:** **5/5 CST202** — Jul'21 Q7(3m); Jun'22 Q8(3m), Q18b(6m); Jun'23 Q8(3m), Q17a(8m), Q18b(4m); May'24 Q7(3m), Q17a(7m), Q18(14m); Apr'25 Q8(3m), Q18a(10m).

**Exam-Ready Answer:**
- **Three Hardwired Control Implementation Methods (`Jun'23` Q18b, `May'24` Q18, `Apr'25` Q18a):**
  1. **Sequence Register & Decoder:** Binary counter/register ($m$ bits for $2^m$ states) + $m$-to-$2^m$ Decoder + combinational logic gates. Compact states, needs decoder.
  2. **One Flip-Flop per State (Ring Counter / One-Hot) (`Jun'22` Q18b, `May'24` Q18, `Apr'25` Q8):**
     - Uses **$N$ D-Flip-Flops for $N$ states**; exactly **one FF is `1`** at any time (`T0, T1, ...`).
     - *Advantage:* No decoder needed; state output directly drives control lines; very fast and easy to design directly from ASM/state diagram ($D_i = \sum (\text{incoming state} \cdot \text{condition})$).
  3. **PLA-Based Control (`Jul'21` Q7, `Jun'23` Q8, `May'24` Q7):**

```
  IR Opcode + Status + Clock ---> [ Sequence Register ]
                                           |
                                           v
                                  [  PLA (AND-OR)  ] ---> Control Signals (C0..Ck)
                                           |
                                           +---> Next State Feedback
```
     - Replaces random combinational gates with a programmable **AND-OR array (PLA)**; cheaper and easier to modify than discrete gate hardwired logic, faster than microprogrammed ROM.

- **Grader Keywords:** **One-hot (One FF per state)**, **No decoder required**, **Sequence register & decoder**, **PLA (Programmable AND-OR array)**.
- **Memory Hook:** *1-FF/state = 1 VIP badge per state (no decoder); PLA = tidy AND-OR grid replacing messy gates.*

---

### Step 3: Rapid-Fire Check (Module 4)
1. *(3 marks)* Compare Horizontal and Vertical microinstructions on word length, decoder requirement, parallelism, and speed.
2. *(3 marks)* Draw the block diagram of a PLA-based control unit and state one advantage over discrete hardwired control.
3. *(3 marks)* Explain how a Microprogram Sequencer selects the next control memory address using its 4-to-1 MUX.

---

## Verification & Completeness Checklist
- All 5 distinct CST202 PYQs + Syllabus Model QP + overlapping `ITT204` analyzed and cited with exact QP codes.
- Every numerical trace (Booth `-5 x -4`, `-7 x -3`, Restoring Division `1000 / 11`, Cache bits `32GB/32KB/1KB`, Shifts on `11100111`, `"Johnson"` Endianness, 3x2 Array Multiplier, 2Mx8 Memory Module) verified bit-by-bit.
