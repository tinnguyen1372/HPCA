# CS 6290 Midterm Open Book

Use this file on your phone during the exam. Search a word (`Tomasulo`, `Amdahl`, `2-bit`, `ROB`, `TLB`) and follow the procedure, not a memorized number.

Ask in this chat the way you would ask a TA: paste the problem. Say which step you are on if you are stuck. Quizzes, sample-exam problems, and “check my trace” are all in scope.

## Scope

Watch every lecture through **VLIW** (Lesson 11).

| Lesson | Topic | On the exam |
| --- | --- | --- |
| 1 | Architecture, Moore, power, cost, memory wall | formulas and tradeoffs |
| 2 | Latency, throughput, benchmarks, Iron Law, Amdahl | calculation problems |
| 3 | 5-stage pipeline, stalls, hazards | short reasoning |
| 4 | Branch predictors, BTB, BHT, gshare/pshare, RAS | trace a predictor |
| 5 | Predication | when to use it |
| 6 | ILP, renaming, RAT | compute ILP |
| 7 | Tomasulo | cycle table |
| 7b | Reorder buffer, exceptions, superscalar | commit + flush |
| 8 | Load/store queue, memory ordering | when a store hits memory |
| 10 | Compiler ILP, unroll, inline, if-conversion | benefits and limits |
| 11 | VLIW vs superscalar | compare, not a cycle trace |

Textbook: **Chapter 1, Chapter 3, Appendix C**.

There is no Lesson 9 file in `Course_Notes_export` (the numbers jump from 8 to 10).

The 2023 sample exam also has a 25-point cache/TLB problem. That material is Chapter 2 / the memory appendix, which the reading list does not name. Practice it anyway. Past exams are the closest picture of the question style, and that problem is a large fraction of that exam. RAID, MTTF, and many-core formulas in `Equations.pdf` are outside this midterm.

## What to prepare, in the professor’s order

Do these in order. Stop adding new sources once you can finish a full sample exam cleanly.

1. **Redo every in-lecture quiz** until you can produce each step with the lecture closed. The exam is those quizzes with new numbers.
2. **Take the Example Test on Canvas** once, early. It is practice for the online format (no drawings, typed answers, the timer).
3. **Work the sample exams in Canvas Files**, then the 2023 sample worked in section 4 below. Past problems are the best predictor of this semester. Online questions will not ask you to draw a pipeline; they ask for a cycle, a register name, a hit/miss, or a short reason.
4. **Build a personal trace format and use it every time.** The format in section 3 is the one that matches the posted “Example Exam, Q4” style: a state column per step, then read the answer off the last row. If you swap two bits under pressure, the format is the bug to fix, not the formula.
5. **Rewatch any lecture whose quiz you missed.** Second pass is where fuzzy timing rules become solid. Highest-value rewatches: Lesson 4 (predictors), Lesson 7 (Tomasulo), Lesson 7b (ROB).
6. **Problem-set problems are extra**, after 1–5. They were not written by the professor, so the wording and the emphasis differ.
7. **Start the exam with more than 24 hours left.** The last day is for a power outage or a lockout, not for starting. If the outage happens before you have started, the course can still let you take it. If it happens after you waited until the last few hours, the score is zero.

Timed practice: pick one sample problem, write only the final blank and one sentence of reason, and check it. Speed with a correct reason is the skill. A correct idea with the wrong cycle is how these exams lose points. Problem 5A on the sample is all-or-nothing: every commit cycle must be right.

## One-page card

**Speedup** (bigger than 1 means the new machine is faster)

```
Speedup = Time_old / Time_new
        = Throughput_new / Throughput_old
        = Latency_old / Latency_new
```

**Iron Law**

```
CPU time = Instructions × CPI × clock cycle time
clock cycle time = 1 / frequency

CPU time = (Σ instructions_of_type_i × CPI_i) × cycle time
```

**Amdahl**, when several disjoint pieces of the *original time* are sped up

```
Speedup = 1 / Σ (fraction_i / speedup_i)
```

`fraction_i` is a fraction of original execution time. It is not a fraction of instructions.

**Mispredict CPI**

```
CPI = base CPI + (mispredictions / instruction) × (penalty cycles)
```

**Dynamic power**

```
P = ½ × C × V² × frequency × activity
```

Static power (leakage) rises as voltage falls, so voltage has a floor.

**Geometric mean** for a set of speedups. Arithmetic mean for a set of execution times.

```
geomean = (s1 × s2 × … × sn) ^ (1/n)
```

**2-bit saturating counter**

| State | Meaning | Predict |
| --- | --- | --- |
| 00 | strong not-taken | N |
| 01 | weak not-taken | N |
| 10 | weak taken | T |
| 11 | strong taken | T |

Taken increments, stop at 11. Not-taken decrements, stop at 00. Start at 00 unless the problem says otherwise.

**Course timing rules that decide Tomasulo / ROB points**

- Result is captured from the CDB on the Write Result cycle.
- Execution starts the **next** cycle. Same-cycle capture-and-execute does not happen.
- Functional-unit latency = number of cycles the unit is busy. If nothing else wants the CDB, `Write Result = Execute + latency`.
- One CDB, and a broadcast uses the whole cycle. Two results that are ready in the same cycle: the one that actually writes has priority; the other writes the next free cycle.
- Plain Tomasulo: a reservation station is held from Issue until Write Result.
- With a ROB: the reservation station is freed at dispatch (execute start), because the tag is the ROB entry. The ROB entry is held until Commit.
- Commit the oldest instruction only, one per cycle, on the cycle **after** its Write Result and **after** the previous instruction has committed.
- An exception or a mispredict is stored with the result. It is acted on when that instruction would commit. Then flush that instruction and everything younger. Fetch the handler or the correct target on the next cycle.

## Procedures

### Amdahl with three improvements

1. List each piece as a fraction of old time. The fractions must sum to 1.
2. New time, if old time is 1, is `Σ (fraction / speedup)`.
3. Speedup is `1 / new time`.

“Everything else” is its own fraction with its own speedup. Leave it in the sum.

### Iron Law when the ISA changes

1. Start from the old instruction counts.
2. Apply the percent change **to the counts**, per class. A 50% reduction in memory instructions means multiply that count by 0.5. A 10% increase in ALU means multiply by 1.1. Untouched classes stay put.
3. Cycles = `Σ (new count × CPI of that class)`. CPI per class is given; do not invent a new CPI unless the problem changes it.
4. Time = cycles / frequency. Keep frequency in the same units as the counts (2 GHz and “billions of instructions” gives seconds).
5. Speedup = old time / new time.

### One-bit predictor

Predict whatever happened last time. Initial prediction is not-taken if they do not say.

A long run of the same outcome misses twice around a single glitch: once on the glitch, once on the return to the run. An alternating pattern misses every time.

### Two-bit counter

Make a two-column trace: `outcome | state before → state after | hit?`.

Use the state **before** the branch to predict. Then update.

“Second occurrence” means run the whole first copy, keep the ending state, and only count misses on the next copy.

### Local history (1-bit history, two 2-bit counters)

State you must write down every branch:

- history bit (the previous actual outcome; starts at 0)
- counter for history 0
- counter for history 1

Steps, in this order:

1. Select the counter that the **current** history points at.
2. Predict from that counter.
3. Update **that** counter with the actual outcome.
4. Set history to the actual outcome.

An N-bit history has `2^N` counters and learns repeating patterns of length up to N+1.

### BTB, BHT, gshare, pshare, tournament, RAS

- At fetch, the only input is the PC.
- BHT (direction) is indexed by low PC bits. 1-bit BHT: 0 = not taken, 1 = taken.
- BTB (target) is indexed by PC and is read when the direction predictor says taken. A later check compares the predicted target with the real next PC. A mismatch writes the correct target into the BTB.
- Private history + private counters gets expensive: N history bits plus `2 × 2^N` counter bits per entry, and most counters stay unused.
- **PShare**: each branch has its own history; counters are shared. Good for small loops and short patterns.
- **GShare**: one global history, shared counters (history mixed with the PC). Good when different branches are correlated.
- **Tournament**: a meta-counter picks which predictor to trust. Both predictors update on every branch. Meta moves toward a predictor only when that predictor was the only one that was right.
- **Hierarchical**: the stronger predictor updates only when the weaker one was wrong.
- **Return address stack**: calls push the return PC, returns pop it. Conditional and unconditional branches use the BTB. Function returns use the RAS. A full RAS wraps. The return has to be recognized before decode, by a predictor or by predecode.

### Pipeline facts worth a sentence

Five stages: Fetch, Read/Decode, ALU, Memory, Writeback.

A stall holds everything **behind** the stall. A flush turns wrong-path instructions into NOPs and refetches.

Dependencies come from the program. Hazards are dependencies the pipeline would get wrong.

| Name | Also called | Real? |
| --- | --- | --- |
| RAW | flow, true | must keep this order |
| WAR | anti | name dependence, renaming removes it |
| WAW | output | name dependence, renaming removes it |
| RAR | — | not a dependence |

Fixes: flush wrong-path instructions (control), stall until the register is written (data), or forward the value as soon as it is produced (data; forwarding does not cover every case).

More stages: shorter cycle, more hazards, larger mispredict penalty. Balance with the Iron Law. About 30–40 stages if the only goal is performance. About 10–15 if power counts too.

Branches are about 20% of instructions. In the branch lecture, 60% of branches are taken, so always-predict-not-taken is wrong on `0.20 × 0.60 = 12%` of instructions (88% right). If a problem gives different percents, use those.

Deeper or wider pipelines make that 12% expensive, which is why the predictor exists.

### Predication

Use it on a **small if-then-else** that is hard to predict.

Prefer a predictor for loops, calls and returns, and large if-then-else.

Conditional move (`MOVC`) does the compare and the select together. The compiler emits it. It removes the branch, uses more registers, and executes more instructions. Full predication puts a predicate specifier on every instruction.

### ILP

ILP is a property of the program on a perfect machine: perfect branches, infinite issue width, renaming so only true (RAW) dependences remain. `ILP ≥ IPC`.

1. Rename so each write gets a fresh register.
2. Schedule. An instruction starts when its RAW producers have finished. Latency of a producer is given or is 1 if they say “1 cycle instructions.”
3. `ILP = instruction count / cycles on that schedule`.

Structural hazards are ignored for ILP (the machine is perfect). Control dependences are ignored because prediction is perfect.

IPC is the same idea on a real machine. A narrow in-order machine is limited by issue width. A wide in-order machine is limited by being in-order. A machine that issues about 4 or more per cycle needs to be out of order and needs renaming.

### Tomasulo, how to fill the blanks

Columns mean: Fetch, Decode, Issue (into a reservation station, in program order), Execute (first cycle in the functional unit), Write Result (the CDB cycle).

Work in this order. Each answer is evidence for the next.

1. **Latency.** Pick an instruction whose Write Result looks uncontended. `latency = Write Result − Execute`. Check a second instruction of the same type. If it is one cycle later, something else (usually the CDB) slipped it; the latency is the shorter gap.
2. **Pipelined?** Find a later instruction of the same type that does **not** depend on the earlier one. If it waits until the first instruction’s busy window ends, the unit is not pipelined. Busy window is `Execute, Execute+1, …, Execute+latency−1`. The unit is free on the Write Result cycle.
3. **How many reservation stations?** Count how many instructions of that type have been issued and have not yet written a result at the moment a new one of that type is stuck. If the stuck instruction issues on the cycle after one of them writes, the count you just got is the number of stations. One more station would have let it issue on the cycle after decode.
4. **When can it execute?** It needs every source either already in the register file or captured from an earlier CDB broadcast, **and** a free functional unit. Execute starts the cycle after the last source broadcasts. It also starts no earlier than the first cycle the unit is free.
5. **Unknown register.** The execute cycle tells you which broadcast it was waiting for. The producer that writes on the previous cycle, and that writes a register this instruction could legally read, is the missing source. Check the other candidates: a producer that finishes earlier would have let execution start earlier.
6. **CDB priority.** Find a cycle where two instructions are both ready (`Execute + latency`). The one whose Write Result is that cycle has priority. The other takes the next cycle.

Stale result: if a later instruction has already renamed the same architectural register, the old result still broadcasts to reservation stations that captured the old tag. It does **not** update the RAT. The RAT only tracks the latest producer.

Issue needs a free reservation station of the right kind. No free station means the instruction waits, even if it has been decoded.

Loads and stores in plain Tomasulo stay in order. Memory RAW / WAR / WAW are not renamed away in this algorithm. Modern machines do that with the load/store queue (next section).

### ROB

Same execute and write timing as Tomasulo, plus a Commit column.

On issue, in addition to a reservation station, take the ROB entry at the issue pointer. Point the RAT at the **ROB entry**, not at the reservation station.

On execute start, free the reservation station.

On write, put the value in the ROB. Do not write the architectural register yet.

On commit of the oldest entry, if it finished at least one cycle ago:

1. Copy the ROB value into the register.
2. If the RAT still points at this ROB entry, point it back at the register. If a younger instruction already renamed that register, leave the RAT alone.
3. Free the ROB entry.

**Commit cycles on a single-issue machine** (this is the sample’s rule):

```
commit(i) = max(WriteResult(i) + 1, commit(i−1) + 1)
```

The head can commit the cycle after it writes. Everyone else also waits for the instruction in front of it. One commit per cycle.

**ROB size.** Give the machine unlimited reservation stations and see when the blocked instruction would issue. Count how many instructions have issued and not yet committed at that cycle. That count is the ROB size when the instruction issues in the same cycle a commit frees an entry. One extra ROB entry would have let it issue a cycle sooner.

**Exception or branch mispredict.**

- Younger instructions keep executing. Their results sit in the ROB.
- Nothing is squashed at the execute cycle.
- On the cycle the faulting or mispredicted instruction would commit, it does not commit. Flush it and every younger instruction (empty the ROB by putting the issue pointer on the commit pointer, clear reservation stations, repair the RAT).
- The next cycle fetches the handler, or the correct branch target.
- An instruction that already committed stays committed.
- A “phantom” exception on the wrong path of a mispredicted branch dies in that flush, because those instructions never commit.

Superscalar means fetch, decode, issue, dispatch, broadcast, and commit can each do more than one instruction in a cycle. The slowest of those widths is the machine’s width.

Fetch, decode, and issue are in order. Execute and write are out of order. Commit is in order.

### Memory ordering

Stores write the cache or memory at **commit**, so a flush can still throw the store away.

The load/store queue is in program order. Fields: load or store, address, store data, completed.

A load compares its address with older stores in the queue. A match forwards the store data. No cache access.

If an older store does not have an address yet, three choices:

1. Wait for that store. Slow.
2. Wait until every older store has an address, then forward or go to memory.
3. Go to memory now, and recover if an older store later turns out to match. This is what modern processors do, because it is fastest when the speculation is right.

Issuing a load or store needs a free ROB entry and a free LSQ entry. Issuing an ALU op needs a free ROB entry and a free reservation station.

### Compiler ILP

- **Tree-height reduction:** regroup an associative expression so the dependence chain is shorter. Addition and multiplication of independent terms can be balanced. This does not apply to an operation that is not associative.
- **Scheduling:** move an independent instruction into a stall. You may have to fix a displacement (the instruction moved across an address calculation) or a destination register (the move made a write happen too soon).
- **If-conversion:** predicate both sides. Fewer branches, and the scheduler can move instructions more freely. A loop is not if-converted; it is unrolled.
- **Loop unrolling:** one iteration does the work of N, so there are fewer branches and more independent instructions to schedule. Overhead instructions drop, so the dynamic instruction count drops, and CPI drops because the schedule is freer. Costs: code size, unknown trip count, trip count not a multiple of N. This course does not ask you to fix those three.
- **Inlining:** replace a small call with the body. Removes the call and the return and exposes instructions to the scheduler. Costs code size. Inline small functions.

Software pipelining and trace scheduling are named and then skipped. Know the names only.

### VLIW

Three ways to get more than one instruction per cycle:

| Machine | Who finds independent instructions | Hardware cost |
| --- | --- | --- |
| Out-of-order superscalar | hardware, over a large window | highest (many reservation stations) |
| In-order superscalar | hardware, over a small window | medium; wants compiler help |
| VLIW | compiler, before the program runs | lowest; the hardware just executes the next wide instruction |

Superscalar: fetch several instructions, hardware checks dependences, send the ready ones to units.

VLIW: the compiler already placed dependent operations in different bundles. One bundle executes per cycle. Empty slots can be stop-bits instead of NOPs, which cuts code size.

Good: the compile cost is paid once, the hardware is simpler and can be energy-efficient, regular code (loops, arrays) schedules well.

Bad: a cache miss or other latency is not the latency the compiler assumed, irregular code does not fill the bundle, code grows.

VLIW ISA extras you should be able to name: normal opcodes, predication, lots of registers, branch hints, bundle stops for compaction.

Examples: Itanium (complicated, weak on irregular code), DSP processors (strong performance and energy on regular code).

### Caches and TLBs (on the 2023 sample; practice it)

Given: cache bytes `C`, block bytes `B`, associativity `A` (direct-mapped means `A = 1`), address bits `N`, page bytes `P`.

```
offset bits = log2(B)
sets        = C / (B × A)
index bits  = log2(sets)
tag bits    = N − index bits − offset bits
page offset bits = log2(P)
page number bits = N − page offset bits
```

Bit fields, from bit N−1 down to bit 0: tag, then index, then offset.

TLB, fully associative: no index. The tag is the page number. The other field is the page offset.

**Can the TLB and the cache start in the same cycle?**

A physically indexed, physically tagged cache needs the physical address before the index, so the TLB comes first. The sample answer is **no**.

If every index bit sits inside the page offset, the index is identical in the virtual and physical address, and a virtually indexed design could overlap the two. The sample’s note says this cache could have been built that way. The question as written still answers no, because the cache is specified as physically indexed.

**Hit trace**

1. Split the address.
2. TLB hit if that page number is already in the TLB. A miss inserts it. Fully associative LRU only matters after the TLB is full; 8 entries and two pages means no replacement.
3. Cache hit if that set already holds that tag. A miss replaces the block in a direct-mapped set. Write-allocate means a store miss also installs the block. The block’s identity is tag + index. The offset only picks the byte inside the block.

Keep a one-line map of `set → tag` and update it on every miss. That map is the whole problem.

## Worked sample (23 Sep 2023)

These are the posted answers. Use them to check your trace. On a new exam the numbers will change and the steps will not.

### 1. Speedup — answer 5

Fractions of old time: graphics 0.50 at 10×, physics 0.30 at 6×, the rest 0.20 at 2×.

```
new/old = 0.50/10 + 0.30/6 + 0.20/2 = 0.05 + 0.05 + 0.10 = 0.20
speedup = 1 / 0.20 = 5
```

### 2. Performance — 80 s, 50 s, speedup 1.6

Techium 4, 2 GHz. Counts in billions: ALU 50 × CPI 1, memory 10 × CPI 3, other 40 × CPI 2.

```
cycles = 50 + 30 + 80 = 160 billion
time   = 160e9 / 2e9 = 80 s
```

Techium 5, 3 GHz. Memory count × 0.5 → 5. ALU count × 1.1 → 55. Other stays 40.

```
cycles = 55×1 + 5×3 + 40×2 = 55 + 15 + 80 = 150 billion
time   = 150e9 / 3e9 = 50 s
speedup = 80/50 = 1.6
```

### 3. Branch prediction — pattern N T N T T N T T

**A. One-bit, second copy: 6 mispredictions.**

After the first copy the predictor is predicting T (the last outcome was T). Second copy, prediction then actual:

```
predict T N T N T T T T
actual  N T N T T N T T
        M M M M H M H H
```

**B. Two-bit, second copy: 3/8.**

Start at 00. After the first copy the counter is 11 (strong taken). Second copy, from 11:

```
actual  N  T  N  T  T  N  T  T
before  11 10 11 10 11 11 10 11
predict T  T  T  T  T  T  T  T
        M  H  M  H  H  M  H  H
after   10 11 10 11 11 10 11 11
```

**C. 1-bit local history, two counters, second copy: 2/8.**

Start history 0, both counters 00. After the first eight branches: history = 1, counter0 = 11, counter1 = 01. Second copy (only the misses matter):

```
actual N: hist 1, c1=01 predicts N, hit,  c1→00, hist→0
actual T: hist 0, c0=11 predicts T, hit,  c0→11, hist→1
actual N: hist 1, c1=00 predicts N, hit,  c1→00, hist→0
actual T: hist 0, c0=11 predicts T, hit,  c0→11, hist→1
actual T: hist 1, c1=00 predicts N, MISS, c1→01, hist→1
actual N: hist 1, c1=01 predicts N, hit,  c1→00, hist→0
actual T: hist 0, c0=11 predicts T, hit,  c0→11, hist→1
actual T: hist 1, c1=00 predicts N, MISS, c1→01, hist→1
```

### 4. Tomasulo

| | Instruction | F | D | Issue | Ex | WR |
| --- | --- | --- | --- | --- | --- | --- |
| I1 | MUL R1, R2, R2 | 1 | 2 | 3 | 4 | 8 |
| I2 | ADD R1, R1, R2 | 2 | 3 | 4 | 9 | 10 |
| I3 | MUL R2, R2, R3 | 3 | 4 | 5 | 8 | 13 |
| I4 | ADD R3, R1, R1 | 4 | 5 | 6 | 11 | 12 |
| I5 | MUL R1, R1, R1 | 5 | 6 | 7 | 12 | 16 |
| I6 | ADD R2, R3, R4 | 6 | 7 | 11 | ?? | ?? |
| I7 | ADD R1, R5, ?? | 7 | 8 | 13 | 17 | 18 |

- **Multiplier latency = 4.** I1 executes in 4 and broadcasts in 8, so it occupies the multiplier in 4, 5, 6, 7.
- **Not pipelined.** I3 reads R2 and R3. Nothing earlier writes those, so it is ready when it issues in cycle 5. It still waits until cycle 8, which is the first cycle the multiplier is free.
- **2 adder reservation stations.** I2 (issued 4, writes 10) and I4 (issued 6) are both sitting in adder stations. I6 is decoded in cycle 7, so it wants to issue in cycle 8, and it cannot. It issues in cycle 11, the cycle after I2’s write frees a station. A third station would have removed that wait.
- **I6 executes in cycle 13.** It reads R3, which I4 broadcasts in cycle 12. The adder is free (I4’s one-cycle execute was cycle 11). Capture in 12, execute in 13.
- **`??` is R1.** I7 issues in 13 and does not execute until 17. I5 broadcasts R1 in cycle 16. No other register in this window is produced that late. R5 is never written here.
- **CDB priority goes to ADD.** I3 is ready to broadcast in cycle 12 (execute 8, latency 4). I4 is also ready in cycle 12 (execute 11, adder latency 1). I4 writes in 12. I3 is pushed to 13.

Adder latency is 1, from I2 (execute 9, write 10) and I4 (execute 11, write 12).

### 5. ROB — same timing, plus commit

- **Commit cycles I1–I5: 9, 11, 14, 15, 17.** All five must be right.

```
I1 writes 8  → commit 9
I2 writes 10 → commit 11
I3 writes 13 → commit 14
I4 writes 12 → commit 15   (result was early; wait for I3)
I5 writes 16 → commit 17
```

- **ROB has 5 entries.** With 8 adder stations and 8 multiplier stations, I6 would issue in cycle 9, not in cycle 8. The only resource left to wait for is a ROB entry. In that cycle I1–I5 occupy five entries, and I1’s commit frees one, which I6 takes.
- **I4 overflows during execute in cycle 11.**

| Cycle | What happens |
| --- | --- |
| 12 | I4 writes a result whose payload is “overflow,” not a value. No flush yet. |
| 13 | Same schedule as the no-exception case: I6 starts execute and takes that overflow tag as R3. |
| 14 | Same schedule as the no-exception case. |
| 15 | I4 is the oldest instruction and would commit. The exception is taken. I4 does not commit. I4, I5, I6, and I7 are flushed. |
| 16 | Fetch the first instruction of the overflow handler. Reservation stations and the ROB are empty. |

### 6. Cache and TLB

4 KB direct-mapped write-back write-allocate L1, physically indexed, physically tagged, 256-byte blocks. TLB: 8 entries, fully associative, LRU. 32-bit addresses. 4 KB pages.

- **Overlap: no.** The cache is physically indexed, so the index wants the physical address from the TLB. Index bits 11–8 do sit inside the 12-bit page offset, so the same cache could have been virtually indexed and then overlapped. That is a remark, not the answer.
- **Cache fields:** tag bits 31–12, index bits 11–8, block offset bits 7–0.
- **TLB fields:** page number bits 31–12, page offset bits 11–0.

Why those widths: 256-byte block → 8 offset bits. 4 KB / 256 B = 16 sets → 4 index bits. 4 KB page → 12 offset bits.

Trace. Cache columns are tag, index, offset. TLB columns are page number, page offset. Set contents start empty.

| Access | Tag | Idx | Off | Cache | Page | Page off | TLB | Set after this access |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LD ABFD | 0000A | B | FD | miss | 0000A | BFD | miss | B ← A |
| ST ABFC | 0000A | B | FC | hit | 0000A | BFC | hit | B ← A |
| ST AB7C | 0000A | B | 7C | hit | 0000A | B7C | hit | B ← A |
| LD BBEC | 0000B | B | EC | miss | 0000B | BEC | miss | B ← B |
| LD BCEC | 0000B | C | EC | miss | 0000B | CEC | hit | C ← B |
| LD ACEC | 0000A | C | EC | miss | 0000A | CEC | hit | C ← A |
| ST BCEC | 0000B | C | EC | miss | 0000B | CEC | hit | C ← B |
| LD ACEC | 0000A | C | EC | miss | 0000A | CEC | hit | C ← A |
| ST BCEC | 0000B | C | EC | miss | 0000B | CEC | hit | C ← B |

The posted handwritten key marks the first `ST BCEC` as a cache hit, with a note that tag B is still in set C. That skips the replacement: the `LD ACEC` just before it is a miss to the same set with tag A, and a direct-mapped set holds one block. After that miss the block in set C is tag A, so `ST BCEC` misses and write-allocates tag B. The two repeated accesses at the bottom of the question keep missing for the same reason: they trade the single block in set C.

## Traps that cost points

- Amdahl fractions are execution-time fractions. A class that is 10% of instructions and has CPI 3 is more than 10% of time.
- Speedup is old/new for time. Latency in the numerator is the old latency.
- Average the times. Take the geometric mean of the speedups.
- A 2-bit counter’s prediction is the high bit **before** the update.
- On a history predictor, update the counter first, then shift the new outcome into the history.
- “Second occurrence” excludes the cold-start misses of the first copy. You still have to simulate the first copy to get the starting state.
- Execute begins the cycle after the CDB broadcast, not during it.
- A slipped Write Result is a CDB collision or a busy unit. It is not a longer latency, once you have seen a shorter gap on the same unit.
- With a ROB, commit order follows program order even when write order does not. An early writer waits behind an older instruction.
- The exception cycle in the table is when it is detected. The flush cycle is when that instruction would commit.
- A store becomes visible to memory at commit.
- Direct-mapped: one block per index. A miss overwrites it. Two addresses with the same index and different tags cannot both be resident.
- VLIW hardware does not schedule. If the question asks who checks dependences, the answer is the compiler.

## Blank trace templates

**Predictor**

```
#  actual  state before  predict  hit?  state after
```

**Local history**

```
#  actual  hist  counter used  predict  hit?  counter after  hist after
```

**Tomasulo / ROB**

```
instr  deps (who writes each source)  issue  exec  write  commit  why it waited
```

**Cache**

```
addr  tag  index  offset  set held  cache hit?  page  tlb hit?  set now holds
```
