# CS 6290 Open Book

Use this file on your phone during the midterm or the final. Search a word (`Tomasulo`, `Amdahl`, `2-bit`, `ROB`, `TLB`, `AMAT`, `VIPT`, `MESI`, `RAID`, `MTTF`, `barrier`) and follow the procedure, not a memorized number.

Ask in this chat the way you would ask a TA: paste the problem. Say which step you are on if you are stuck. Quizzes, sample-exam problems, and “check my trace” are all in scope.

## Scope

The midterm is every lecture through **VLIW**, plus **Cache Review** and **Virtual Memory**. The final retests the midterm and adds the later lessons.

| Lesson | Topic | Notes | On the exam |
| --- | --- | --- | --- |
| 1 | Architecture, Moore, power, cost, memory wall | `Lesson1Notes-1_Introduction.pdf` | formulas and tradeoffs |
| 2 | Latency, throughput, benchmarks, Iron Law, Amdahl | `Lesson2Notes_Metricsand Evaluation.pdf` | calculation problems |
| 3 | 5-stage pipeline, stalls, hazards | `Lesson3Notes_Pipelining.pdf` | short reasoning |
| 4 | Branch predictors, BTB, BHT, gshare/pshare, RAS | `Lesson4Notes_Branches.pdf` | trace a predictor |
| 5 | Predication | `Lesson5Notes_Predication.pdf` | when to use it |
| 6 | ILP, renaming, RAT | `Lesson6Notes_ILP.pdf` | compute ILP |
| 7 | Tomasulo | `Lesson7Notes_Instruction_Scheduling.pdf` | cycle table |
| 7b | Reorder buffer, exceptions, superscalar | `Lesson7bNotes_ReorderBuffer.pdf` | commit + flush |
| 8 | Load/store queue, memory ordering | `Lesson8MemoryOrdering-1.pdf` | when a store hits memory |
| 10 | Compiler ILP, unroll, inline, if-conversion | `Lesson10Notes_CompilerILP.pdf` | benefits and limits |
| 11 | VLIW vs superscalar | `Lesson11Notes_VLIW.pdf` | compare on midterm; unrolled schedule on final |
| Cache Review | Locality, AMAT, mapping, LRU, write policy | `LessonCacheReview.pdf` | hit/miss trace, AMAT |
| Virtual Memory | Pages, page tables, TLB | `LessonVirtualMemory.pdf` | translate, then the cache |

All of those files are in `Course_Notes_export`. There is no Lesson 9 file (the numbers jump from 8 to 10).

Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*: **Chapter 1, Chapter 3, Appendix C** for the pipeline and ILP half. Caches and virtual memory are **Chapter 2** and **Appendix B**.

The 2023 sample’s 25-point cache/TLB problem is this cache-review material. The worked trace is in the worked sample below.

### Final, after the midterm

| Lesson | Notes | On the exam |
| --- | --- | --- |
| Advanced caches | `LessonAdvancedCaches.pdf` | VIPT aliasing, 3Cs, MSHRs, multi-level AMAT |
| Memory | `LessonMemory.pdf` | SRAM vs DRAM, open row, controller |
| Storage | `LessonStorage.pdf` | disk access time, geometry |
| Fault tolerance | `LessonFaultTolerance.pdf` | MTTF, availability, RAID 0–6 |
| Multi-processing | `LessonMulti-processing.pdf` | Flynn, UMA/NUMA, message passing, SMT |
| Cache coherence | `LessonCacheCoherence.pdf` | MSI/MESI/MOESI, snooping, directory, false sharing |
| Synchronization | `LessonSynchronization.pdf` | atomic lock, LL/SC, barrier deadlock |
| Memory consistency | `LessonMemoryConsistency.pdf` | coherence vs consistency, SC, data races |
| Many cores | `LessonManyCores.pdf` | mesh, sliced directory, frequency |

`Equations.pdf` is the formula sheet for AMAT, MTTF, RAID, and the many-core frequency. (Note: eq. 9 in `Equations.pdf` prints `L1 hitRate` as a typo for `L1 hitTime`.) Dependability is also Chapter 1. Advanced caches and memory are Chapter 2. Multiprocessors, coherence, synchronization, and consistency are Chapter 5. Storage and RAID are Appendix D.

## What to prepare, in the professor’s order

Do these in order. Stop adding new sources once you can finish a full sample exam cleanly.

1. **Redo every in-lecture quiz** until you can produce each step with the lecture closed. The exam is those quizzes with new numbers.
2. **Take the Example Test on Canvas** once, early. It is practice for the online format (no drawings, typed answers, the timer).
3. **Work the sample exams in Canvas Files**, then the worked 2023 sample below. Past problems are the best predictor of this semester. Online questions will not ask you to draw a pipeline; they ask for a cycle, a register name, a hit/miss, or a short reason.
4. **Build a personal trace format and use it every time.** The format in section 3 is the one that matches the posted “Example Exam, Q4” style: a state column per step, then read the answer off the last row. If you swap two bits under pressure, the format is the bug to fix, not the formula.
5. **Rewatch any lecture whose quiz you missed.** Second pass is where fuzzy timing rules become solid. Highest-value rewatches: Lesson 4 (predictors), Lesson 7 (Tomasulo), Lesson 7b (ROB), Cache Review, Virtual Memory. For the final, add Advanced Caches, Cache Coherence, Fault Tolerance, Synchronization, and Memory Consistency.
6. **Problem-set problems are extra**, after 1–5. They were not written by the professor, so the wording and the emphasis differ. The sets and the worked answers are in `Problem_Sets/`. Several problem PDFs are titled “Problem Set Solutions” on the cover and still leave the answer blank; the filled answers are the `*_Solutions.pdf` files. There is no Virtual Memory problem PDF in the export, only `Virtual_Memory_Solutions.pdf`.

| Set | Problems | Answers |
| --- | --- | --- |
| Metrics and evaluation | `Metrics_and_Evaluation.pdf` | `Metrics_and_Evaluation_Solutions.pdf` |
| Pipelining | `Pipelining.pdf` | `Pipelining_Solutions.pdf` |
| Branches | `Branches.pdf` | `Branches_Solutions.pdf` |
| ILP | `ILP.pdf` | `ILP_Solutions.pdf` |
| Instruction scheduling | `Instruction_Scheduling.pdf` | `Instruction_Scheduling_Solutions.pdf` |
| Reorder buffer, interrupts | `Reorder_Buffer.pdf`, `Interrupts_and_Exceptions.pdf` | matching `*_Solutions.pdf` |
| Advanced caches | `Advanced_Caches.pdf` | `Advanced_Caches_Solutions.pdf` |
| Memory | `Memory.pdf` | `Memory_Solutions.pdf` |
| Multiprocessing | `Multiprocessing.pdf` | `Multiprocessing_Solutions.pdf` |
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

**AMAT** (one level)

```
AMAT = hit time + miss rate × miss penalty
miss time = hit time + miss penalty
AMAT = hit rate × hit time + miss rate × miss time
```

Next level’s miss rate in the penalty is the **local** miss rate (misses at that level / accesses that reached that level).

```
L1 miss penalty = L2 hit time + L2 local miss rate × L2 miss penalty
global hit rate = 1 − (misses at this level / all memory accesses)
local hit rate  = hits at this level / accesses to this level
```

**Dependability**

```
MTTF of one disk = 1 / f
Availability = MTTF / (MTTF + MTTR)
```

`MTTF` is how long service stays up. Availability is the fraction of time it is up. RAID formulas are in the fault-tolerance procedure. The array’s number is `MTTDL` (time to data loss). A disk’s number is `MTTF`.

**Many-core frequency**, fixed chip power, voltage tracking frequency. Dynamic power above scales as `V² × f`, which is `f³` when voltage tracks frequency. The constant `½` and the activity factor do not change that.

```
f_new = f_old × (N_old / N_new) ^ (1/3)
```

New time is the Amdahl time at that core count, stretched by `f_old / f_new`.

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

### CPI when a percent is attached to a CPI

A CPI is cycles per instruction. The only percent that can be multiplied by a per-class CPI is a fraction of **instructions**.

```
CPI = Σ (frequency_i × CPI_i)
```

If one class changes CPI and its frequency stays the same:

```
CPI_new = CPI_old − frequency × (CPI_old_for_that_class − CPI_new_for_that_class)
```

The metrics problem set says “25% of execution time” and “2% of execution time,” then asks for the CPI. That wording cannot produce a CPI. The graded reading is instruction frequency:

```
old CPI = 4.0 × 0.25 + 1.33 × 0.75 = 2.0
FPSQR, 2% of instructions, CPI 20 → 2:  2.0 − 0.02 × (20 − 2) = 1.64
all FP, still 25% of instructions, CPI 4 → 2:  2 × 0.25 + 1.33 × 0.75 = 1.5
```

The second design is faster. Speedup is old CPI / new CPI when the instruction count and the clock do not change.

If the question really wants a time fraction, it asks for a speedup and you use Amdahl. It does not ask for a CPI.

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

### Caches and TLBs

Lecture: `LessonCacheReview.pdf`, `LessonVirtualMemory.pdf`. The 2023 sample is the worked trace below.

Temporal locality: an address used recently will be used again. Spatial locality: a neighbor of a used address will be used. The cache is small so it can be fast, so some accesses miss and go to memory.

```
AMAT = hit time + miss rate × miss penalty
```

Hit time wants a small, simple cache. Miss rate wants a large or smart one. Miss penalty is tens or hundreds of cycles. A good cache has hit time far below miss time, and a hit rate near 1. The lecture’s L1 ballpark, if the problem gives none: 16–64 KB, hit rate about 90%, hit time 1–3 cycles.

Block size is a power of 2, large enough to catch spatial locality (usually 32–128 bytes, and at least as big as the widest access), and small enough that many blocks fit. A 1-byte block misses spatial locality. A non-power-of-2 size complicates the index. A block so big that only two lines fit throws away most of the cache.

Blocks are aligned and do not overlap, so each byte lives in one block. The address splits into a block offset and a block number. The tag is the high part of the block number, and it always keeps at least one bit of that number. A valid bit of 0 is a miss even when the tag matches.

| Organization | Where a block may go |
| --- | --- |
| Direct-mapped | one line. Same as 1-way. Index = low bits of the block number, and those bits are not stored |
| N-way set associative | any of N lines in one set |
| Fully associative | any line. No index. Same as N-way with one set |

Direct-mapped checks one line, so it is fast, cheap, and energy-efficient. The miss rate suffers when two hot blocks share an index.

Replacement, when the set is full: random, FIFO (oldest), LRU (untouched the longest), NMRU (remember only the most recent line, and evict one of the others at random). LRU adds a rank per line (`0` to `A−1`, needing `log2(A)` bits per line). On a fill, the victim (`0`) becomes `A−1` and every other rank drops by 1.

Per-line metadata bits (write-back, LRU): `1 (valid) + 1 (dirty) + log2(A) (LRU) + tag bits`. Multiply by total lines (`C / B`) for the whole cache.

| Write policy | What it does |
| --- | --- |
| Write allocate | a store miss installs the block |
| No write allocate | a store miss updates memory and leaves the cache alone |
| Write-through | a store updates cache and memory together |
| Write-back | memory is updated when a dirty block is evicted |

Write-allocate is paired with write-back. A dirty bit of 1 means the block must be written back on replacement. Dirty 0 means the copy in memory is still good.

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

**Pages.** The lecture’s mapping uses 4 KB pages and 4 KB frames. The virtual page number is the high bits; the page offset is the low bits and is copied unchanged into the physical address. The page table turns the page number into a frame number.

```
page table bytes = (virtual memory bytes / page bytes) × bytes per entry
```

A flat table has an entry for every virtual page, including the ones nobody uses. A multi-level table splits the page number into an outer index and an inner index, so unused ranges have no inner table.

Larger pages shrink the table and waste space inside a page (internal fragmentation). Smaller pages grow the table. The compromise in the lecture is a few KB to a few MB.

Translation does three things: form the page-table entry’s address, read that entry, form the physical address. The middle step can cost more than the data access itself. The TLB is a small cache of page-table entries so the common translation skips that read. It is fully associative or highly associative, typically 64–512 entries; past that, use a second-level TLB. A miss is filled by the OS (software) or by the processor (hardware). A page that is not in memory is on disk.

### Advanced caches

Lecture: `LessonAdvancedCaches.pdf`. Formulas: `Equations.pdf`.

Three levers from `AMAT = hit time + miss rate × miss penalty`:

**1. Reduce hit time**

- **Pipelined caches:** overlap one hit with the next across stages (index/set → tag check & start data read → finish data read). `hit time = actual hit + wait time`.
- **VIPT (Virtually Indexed, Physically Tagged):** index comes from the virtual address while the TLB translates the page number in parallel; tag check uses the physical tag; offset selects the byte. No context-switch flush and **no aliasing** if every index bit sits inside the page offset:

```
cache size ≤ associativity × page size
```

- **VIVT (Virtually Indexed, Virtually Tagged):** no TLB on a hit, but virtual addresses are process-specific (flush on context switch) and aliasing requires checking every write.
- **Way prediction:** guess which way in the set holds the hit; fast on a right guess, normal set-associative lookup on a wrong guess. Helps set-associative and fully associative caches; useless for direct-mapped.
- **Faster replacement state:** Random (fast, poor miss rate), NMRU (track only MRU, evict another at random), PLRU (1 bit per line; set to 1 on access, evict a 0; when all bits become 1, reset the others to 0).

**2. Reduce miss rate — the 3 Cs (plus Coherence)**

| Miss type | Cause | What reduces it |
| --- | --- | --- |
| Compulsory (cold) | first-ever access to a block | larger blocks, prefetching |
| Capacity | working set exceeds cache size | larger cache |
| Conflict | set overflows due to associativity | higher associativity |
| Coherence (4th C) | invalidation from another core | true vs. false sharing (see Cache coherence) |

- **Larger blocks:** help with spatial locality, hurt without it (fewer blocks fit, higher miss penalty).
- **Prefetching:** compiler or hardware (stream buffer = next block, stride = distance `d`, correlating = if A then B). Good guesses cut misses; bad guesses cause cache pollution.
- **Loop interchange:** compiler swaps inner and outer loops so matrix accesses are sequential.

**3. Reduce miss penalty**

- **Non-blocking cache (memory-level parallelism):** supports **hit-under-miss** and **miss-under-miss** using **MSHRs** (Miss Status Handling Registers, typically 16–32). A **true miss** allocates a new MSHR; a **half-miss** (same block already in flight) attaches to the existing MSHR.
- **Multi-level hierarchy:** L1 is small/fast; L2/L3 catch L1 misses. `MPKI = misses per 1000 instructions`.
- **Inclusion policy:** **inclusive** (in L1 ⇒ must be in L2; needs an inclusion bit), **exclusive** (in L1 ⇒ not in L2), or neither (NINE).

### Memory

Lecture: `LessonMemory.pdf`.

SRAM keeps its bits while power is on, uses more transistors, and is the fast memory (caches). DRAM leaks and must be refreshed, and it is the dense memory (main memory).

A DRAM chip is a grid. A row decoder opens one row; a column decoder picks bits out of that open row. Keeping the row open and reading several columns is fast page mode, so consecutive addresses in the same row are cheaper than random ones.

The processor reaches DRAM through a memory controller. An on-chip controller wants a standard DRAM part, which makes the DRAM less free to change.

### Storage

Lecture: `LessonStorage.pdf`.

Storage is larger and slower than main memory. Throughput is still climbing. Latency is barely moving.

One magnetic-disk access:

```
time = seek + rotational latency + sector read + controller + I/O bus + queue
```

Geometry and worst-case numbers:

```
heads            = 2 × platters   (one per surface)
rotation time    = 60 / RPM
sector read time = rotation time / sectors per track
worst-case seek  = (tracks − 1) × time per cylinder
worst-case rot.  = 1 full rotation   (average = 1/2 rotation)
```

Seek moves the head to the cylinder. Rotational latency waits for the sector. The controller checks the sector. The bus carries it. Only one access runs at a time, so the queue is the wait for that turn.

Capacity has grown fast. Seek has crept down. Rotation, the controller, and the bus have improved more than seek has. Optical discs (CD, DVD) are the same shape of device, and because they are portable they are standardized, which slows their improvement. Tape is sequential backup: huge, and you read it in order.

An SSD is DRAM plus a battery (fast, expensive) or flash (transistors, low power). A hybrid drive uses the flash as a cache in front of the magnetic disk.

I/O devices hang off a bus. The bus is standardized so many devices share it, so the bus improves slowly.

### Fault tolerance and RAID

Lecture: `LessonFaultTolerance.pdf`. Formulas: `Equations.pdf`.

A fault is a module that can misbehave (an adder whose 5+3 is 7). An error is that fault actually happening. A failure is the system’s delivered service departing from the service you specified. A fault that is never asked to run is not an error. An error whose bad result is never used is not a failure. A latent error is sitting there; it is effective once it has been activated.

| | What you measure |
| --- | --- |
| Reliability | how long service stays up, continuously. That length is the MTTF |
| Availability | fraction of time service is up: `MTTF / (MTTF + MTTR)` |

One year up and one year down: availability 50%, reliability 1 year. One month up and one month down, for two years: availability still 50%, reliability 1 month.

Cause: hardware, design (a bug), operation (a person’s mistake), environment (power, fire). Duration: permanent, intermittent, or transient. Some faults never become errors.

Three levers. Avoid the fault. Tolerate it so it does not become a failure (ECC, redundancy). Repair it faster, which raises availability and does not raise MTTF.

Checkpointing saves state on a timer and restores it when an error is detected. It covers transient and intermittent faults. A restore that takes too long is itself a service interruption. Two copies that compare and roll back on a mismatch detect one bad module and do not know which copy was right. Three or more copies take the majority, so one bad module is corrected. N=2 detects one fault. N=3 corrects one. N=5 corrects two.

Parity stores one extra bit, the XOR of the data bits. A flipped bit makes the check fail. Parity does not say which bit. ECC corrects one bit and detects two.

RAID replaces one disk with several. Each disk still has its own ECC. The goal is to keep reading and writing through a bad sector or a dead disk, and to go faster.

`f` is one disk’s failure rate. That disk’s `MTTF = 1/f`. N disks fail at `N × f`. The array’s time-to-data-loss is `MTTDL`.

**RAID 0.** Striping. N disks look like one bigger disk. About N times the throughput, and a shorter queue. Any disk death loses data.

```
MTTDL = MTTF / N
```

**RAID 1.** A second disk mirrors the first. A read can use either disk (about 2× read throughput). A write goes to both (write throughput of one disk). Any single disk can die.

```
no repair:  MTTDL = MTTF / 2 + MTTF
with repair: MTTDL = (MTTF / 2) × (MTTF / MTTR)
```

**RAID 4.** Block striping like RAID 0 on N−1 disks, plus one parity disk. A dead disk is rebuilt by XOR of the survivors and the parity. A read hits one data disk, so read throughput matches N−1 disks. A write updates the data disk and the parity disk, and the one parity disk is on every write, so write throughput is half of one disk. That parity bottleneck is why RAID 5 exists.

```
no repair:   MTTDL = MTTF / N + MTTF / (N − 1)
with repair: MTTDL = (MTTF / N) × (MTTF / (N − 1)) × (1 / MTTR)
```

The first term is the time until the first disk dies. The second term is the further time until a second disk dies. Added together, that is the time to data loss when the dead disk is never replaced. With repair, data is lost only when the second disk dies before that repair finishes.

Small-write parity, without reading the whole stripe:

```
new parity = old parity XOR old data XOR new data
```

**RAID 5.** The same parity, rotated across every disk, so there is no single parity disk. Read throughput is about N disks. A small write is read-old-data, read-old-parity, write-new-data, write-new-parity, so write throughput is about `N/4` of one disk. The MTTDL formulas match RAID 4.

**RAID 6.** Two different parity blocks per stripe (one parity, one check block). One dead disk uses the parity. Two dead disks are solved from the two checks. It survives two failures. The extra disk costs more than RAID 5, and a second failure before the first repair is already rare.

### Multiprocessors

Lecture: `LessonMulti-processing.pdf`.

Shared memory: cores communicate by writing memory, and the program has to keep two cores off the same location at once. Distributed memory: cores communicate by messages.

| Flynn | Meaning | Where you see it |
| --- | --- | --- |
| SISD | one instruction, one data | one core |
| SIMD | one instruction, many data | a vector unit |
| MISD | many instructions, one data | a stream processor, rarely built |
| MIMD | many instructions, many data | a multiprocessor |

A single core runs out of frequency and out of issue width. Parallel programs are harder to write and to debug, and speedup is hard to hold.

UMA, also called an SMP: every core has a cache, and they share one main memory. It works for a small machine, under about 16 cores. Past that the memory is big and therefore slow, it sees too many accesses per second, and the cores contend for its bandwidth.

NUMA: each core has a cache and a slice of main memory. Its own slice is fast, and bandwidth grows as cores are added. The OS should put core N’s stack and data pages in core N’s slice.

A cluster (a multi-computer) shares nothing. Each machine has its own cache, memory, and a network interface. The program decides which core owns which part of the array, and a message has to be acknowledged.

| | Message passing | Shared memory |
| --- | --- | --- |
| Communication | the program sends it | a store is the send |
| Data placement | the program places it | the system places it |
| Hardware | simple | a lot of it |
| Correctness | harder | easier than messages |
| Performance | hard | very hard |
| Lines of code for placement | more | fewer |
| Synchronization code | none | locks and barriers |

A shared-memory program locks a location so one core owns it, and hits a barrier so every core finishes the step before any core starts the next one.

Hardware for “many threads” comes in three shapes: cores that share one physical address space, threads that time-share one core, and hardware multithreading. Hardware multithreading is coarse-grained, fine-grained, or simultaneous (SMT). SMT issues several threads in the same cycle. The extra hardware is another program counter, another RAT, and another set of architectural registers. That is close to the cost of a fine-grained multithreaded core.

SMT threads share the cache. Sharing a value is then a hit. They also split the capacity, so they can thrash each other. Co-schedule threads whose combined working sets fit in the shared L1; run any thread whose working set already exceeds L1 by itself.

VIVT (virtually indexed, virtually tagged) plus SMT returns the wrong data: two threads can use the same virtual address for different memory. VIPT and PIPT tag with the physical address, and the TLB has to know which thread the translation belongs to. The same three names are the overlap question in the cache section: PIPT waits for the TLB, VIPT can start the index during the TLB lookup when the index sits inside the page offset, VIVT does not need the TLB to find the line.

### Cache coherence

Lecture: `LessonCacheCoherence.pdf`.

Three requirements for coherence (all to the **same** memory address):

1. A read returns the last valid write.
2. A write by one core is eventually visible to reads by other cores.
3. All cores agree on the order of writes to the same location (write serialization).

Private write-through caches alone are **not** coherent.

**Write-update vs. write-invalidate**

- **Write-update:** broadcast every write so other caches update their copies. Good when one core writes and another reads often. Adding a dirty bit delays memory writes until eviction.
- **Write-invalidate:** broadcast an invalidation so other copies become `I`. Good for bursts of writes to one address, writes to different words in the same block, and threads migrating across cores. All modern processors use write-invalidate.

**Cache-to-cache transfer** (when another core holds `M` and you read): **abort-and-retry** costs two memory latencies; **intervention** (modern processors) lets the owning cache supply the data directly on the bus.

**Protocols**

| State | Meaning |
| --- | --- |
| **M** (Modified) | only valid copy; dirty (memory is stale); must supply data on remote read and write back on eviction |
| **O** (Owned, MOSI/MOESI) | dirty and shared; supplies data on remote reads and writes back on eviction, avoiding memory writes on M→S |
| **E** (Exclusive, MESI/MOESI) | only valid copy, clean; can upgrade E→M silently without a bus transaction |
| **S** (Shared) | clean copy; at least one cache has it; writing requires an invalidation on the bus |
| **I** (Invalid) | not valid (note: in direct-mapped trace problems, an invalidated line keeps its old tag) |

**MESI transitions (2-core snooping trace rules)**

- Read miss, no other cache has it → fill **E**.
- Read miss, another cache has it (E, S, or M) → both end in **S** (if M, it intervenes and writes back).
- Store miss (or store hit in S) → invalidate other copies (**I**, tag stays), writer becomes **M**.
- Store hit in E → silently becomes **M**.
- Evicting an M line writes it back to memory; evicting S or E silently drops it.

**Impossible states (2-core MESI)**

- One core in **S** and the other in **I** for the same block (without a third core or an eviction of the other copy): invalidating the other core required a write, which would leave the writer in **M**, not **S**.
- Both cores in **I** for a block both held: invalidating both requires a writer, and there is no third core.

**Directory-based coherence**

Snooping broadcasts on a single bus and does not scale past ~16 cores. A directory is distributed in slices across cores. Each entry holds `1 dirty bit + 1 present bit per core` (tracking valid copies only), and requests require acknowledgements.

**Coherence misses (4th C)**

- **True sharing:** different cores access the same word, and a write invalidates the other core's copy.
- **False sharing:** different cores access **different** words that happen to sit in the same cache block, causing invalidations anyway.

### Synchronization

Lecture: `LessonSynchronization.pdf`.

A lock is a location in shared memory. The critical section runs completely, on one core at a time (mutual exclusion). Entering requires the lock. A core that finds it held spins until it is free, then releases it at the end of the section.

The check and the acquire have to be one atomic step. A plain load followed by a later store lets two cores both observe “free” and both enter.

| Atomic op | How the lock uses it | Cost |
| --- | --- | --- |
| Atomic exchange | swap a “held” value in. If the old value was free, you own it | keeps storing while it spins, so it keeps hitting the bus |
| Test-and-set | test, and write only when it was free | one instruction that is both a load and a store, which a pipeline does not want |
| Load-linked / store-conditional | LL is a load that also records the address in the link register. SC stores only if the computed address still matches that register | SC fails if another core has already done an LL; you retry |

LL/SC can implement the lock, and a short atomic update can be the LL/SC pair itself with no lock around it.

Spinning on the atomic op floods the bus, and the core that owns the lock slows down with everyone else. Test-and-test-and-set: spin with an ordinary load until the cached copy says free, then do one exchange. While it spins, the check hits in the cache.

A barrier holds every thread until all of them have arrived. It needs a counter of arrivals and a release flag.

The naive barrier:

1. The first arrival sets release to 0.
2. Each arrival increments the count.
3. The last arrival sets release to 1.
4. Everyone else spins until release is 1.

That deadlocks on the next use. A fast thread can come around again and set release back to 0 before a slow thread has observed the 1. Both then wait for a release that nobody will set.

A reusable barrier waits for the flag to flip, not for the value 1. Each generation expects the opposite sense from the generation before it, so a late observer of the old sense cannot confuse it with the next one.

**Sense-reversal ordering trap:** the last arriving thread must reset `cnt = 0` **before** setting `rel = locSense`. If `rel = locSense` runs first, another thread can wake up, finish its work, re-enter the next barrier, and increment `cnt` past `tot` before `cnt = 0` executes — then `cnt == tot` is never hit and all threads deadlock on the next barrier.

### Memory consistency

Lecture: `LessonMemoryConsistency.pdf`.

Coherence orders every core’s accesses to **one** address. Consistency orders accesses to **different** addresses. An out-of-order core, a data-ready flag, and thread exit can all make the program order and the order other cores observe come apart. Consistency is the extra rule that stops that.

Sequential consistency: each core’s accesses appear in its program order, and the cores are interleaved in some order. The slow implementation starts the next access only after the previous one has finished. The usable implementation may reorder loads, watches the coherence traffic from other cores, and repairs the order when that traffic shows the interleaving would break sequential consistency.

A relaxed model tells the programmer that ordinary loads and stores are not sequentially consistent. The order the lecture still wants written in program order is a read of A followed by a read of B. What restores order on the machine is a synchronization operation. The relaxed models in the lecture all have those operations.

A data race is accesses to the same address from different cores with no synchronization ordering them. A data-race-free program behaves the same on every consistency model, so you debug it under sequential consistency and run it on the relaxed machine. A program with a data race can do anything.

### Many cores

Lecture: `LessonManyCores.pdf`. Frequency formula: `Equations.pdf`.

More cores means more coherence traffic. A shared bus saturates. A mesh (a network on chip) replaces the bus: each added core adds links, so throughput grows with the cores. A torus is that mesh with the opposite edges joined.

Coherence then has to be a directory, and the directory has to scale. It is sliced across the cores the same way the last-level cache is sliced. A partial directory keeps entries only for blocks that sit in at least one cache. When a slice is full, LRU evicts an entry, and that eviction invalidates the block. The resulting miss is an invalidation from replacement.

Pins off the chip do not grow as fast as the core count. The last-level cache is shared, distributed, and larger as cores are added, so more of the traffic stays on chip. Slicing that cache by a round-robin of blocks scatters a page. Slicing by a round-robin of page numbers keeps a page’s lines together.

The chip’s power budget is divided by the core count, so each core’s voltage and frequency drop. Cores that are actually busy can be boosted. With voltage tracking frequency, power per core tracks `f³`:

```
f_new = f_old × (N_old / N_new) ^ (1/3)
```

The parallel portion of the program uses Amdahl: a fraction that can run on X cores contributes `fraction / X` to the new time, and the rest of the original time stays. That new time is then stretched by `f_old / f_new`, because the clock is slower.

The OS also has to place the thread on a core. SMT and a shared cache make the wrong core a performance bug.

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
- A percent next to a per-class CPI is an instruction frequency, including when the sentence says “execution time” and then asks for the CPI. Time fractions go into Amdahl, not into `frequency × CPI`.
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
- AMAT’s short form multiplies the miss penalty by the miss rate. The local miss rate’s denominator is the accesses that reached that cache, which for L2 is the L1 misses.
- A valid bit of 0 misses even when the tag matches. Write-back updates memory when a dirty block is replaced. Write-through updates memory on the store.
- Page-table size divides the virtual memory by the page size, then multiplies by the entry size. Physical memory is the wrong numerator.
- Availability can match while reliability does not. One year up and one year down has the same 50% availability as one month up and one month down, and a much longer MTTF.
- RAID 0’s MTTDL is `MTTF / N`. Adding disks makes that worse. RAID 1 with repair is `(MTTF / 2) × (MTTF / MTTR)`, which is the no-repair sum only when you forget the repair.
- A lock’s check and its acquire are one atomic instruction. A load now and a store later lets two cores both see the lock free.
- The naive barrier deadlocks when a fast thread re-enters and clears the release flag before a slow thread has seen it. The reusable barrier waits for the flag to flip.
- Coherence is one address. Consistency is the order across addresses. A data-race-free program matches sequential consistency on a relaxed machine.
- VIPT has no aliasing only when `cache size ≤ associativity × page size` (every index bit sits inside the page offset).
- In MESI, a read miss with no sharer fills **E** (not S); an invalidated line keeps its old tag.
- In a sense-reversal barrier, `cnt = 0` must happen **before** `rel = locSense`, or a fast thread can re-enter and push `cnt` past `tot`.
- For SMT with a shared L1, co-schedule threads whose combined working sets fit in L1; run a thread whose working set already exceeds L1 alone.
- More cores at a fixed power budget lower the frequency: `f_new = f_old × (N_old / N_new) ^ (1/3)`. The parallel speedup and the slower clock both go into the new time.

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

**Disk**

```
seek + rotation + sector read + controller + bus + queue
```

**RAID** (`MTTF = 1/f` for one disk)

```
RAID0:              MTTDL = MTTF / N
RAID1 no repair:    MTTDL = MTTF/2 + MTTF
RAID1 with repair:  MTTDL = (MTTF/2) × (MTTF/MTTR)
RAID4/5 no repair:  MTTDL = MTTF/N + MTTF/(N−1)
RAID4/5 with repair: MTTDL = (MTTF/N) × (MTTF/(N−1)) × (1/MTTR)
```
