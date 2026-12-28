# Cant: design brief

Draft 0.1, 28 December 2026. The same text goes to every designer.

## 1. The job

Design **Cant**: a programming language and toolchain whose implementation code is written, read and maintained only by AI agents.

The aim is to make rewriting the world's critical software a rational thing to do, because the rewrite is provably harder to attack, at least as fast, and smaller than what it replaces.

You are one of three designers working separately. You will not see the other proposals until all three are sealed. Later phases cross-examine the proposals, build prototypes, run benchmarks and merge the results into one language. This document says what to submit now and how it will be judged.

Be radical. Nothing is off limits except the hard requirements in section 4. A proposal that amounts to an existing language with new syntax has failed, unless you can show the evidence points there.

## 2. Premises

These are working assumptions. If you think one is wrong, say so and show what changes.

- **P1.** Agents write, review and maintain all implementation code. People state intent and policy and audit evidence. They do not read implementations.
- **P2.** The safety ceiling of today's languages was set by human patience, not by what is technically possible. Annotation burden, proof effort and unfamiliar notation are far cheaper for agents than they ever were for people. How much cheaper is something this project measures.
- **P3.** Attackers have agents too. The cost of finding flaws in existing code is collapsing, so code that is merely tested will not hold. Code has to carry evidence a machine can check.
- **P4.** No model has seen Cant. It must be learnable from a short reference and the toolchain's feedback, by models from different vendors.
- **P5.** If nobody reads the code, trust must rest on something small: a specification a person can read and a checker a person can audit.

## 3. Who reads what

| Artefact | Written by | Read by | Standard |
|---|---|---|---|
| Intent and policy | People | Agents | Natural language is fine here. It is never evidence. |
| Specification | Agents, from intent | People and agents | A domain expert can check it says what they meant. |
| Implementation | Agents | Agents | No human-readability requirement of any kind. |
| Evidence | Agents and tools | The trusted checker | Machine-checked, or it does not count. |
| Trusted checker | Agents | People | Small enough for one person to audit. |

## 4. Hard requirements

Requirements are stated as outcomes. How you meet them is yours to decide.

Numbers marked *target* are starting points: contest them with evidence, not preference. "v0" is the first agreed specification with a working checker. "v1" is the first version fit to port real software.

### Security

- **S1. Safe by construction.** No accepted program has undefined behaviour, a memory-safety violation or a data race. There is no unchecked escape hatch: what other languages mark `unsafe` either carries a machine-checked proof or cannot be written. Assumptions about hardware or foreign code are allowed only as named axioms listed in the trusted base.
- **S2. No ambient authority.** Code can use only what it is explicitly handed, down to the clock, randomness and foreign calls. A dependency cannot acquire authority its caller did not grant, and an update cannot widen it silently.
- **S3. Failure is visible.** Every way a function can fail appears in its interface. Code handling untrusted input cannot crash, hang or exhaust a resource unless that is declared and bounded.
- **S4. Graded evidence.** Every definition carries its specification and the strongest evidence it has (for example type-checked, property-tested, model-checked, proved). Policy can demand a grade for a region of code, and the toolchain enforces it.
- **S5. A small, listed trusted base.** Name everything that must be correct for your guarantees to hold: checker, compiler passes, runtime, solvers, hardware assumptions. Checking is deterministic. Everything on the list counts against your size budget.
- **S6. No model in the trusted base.** Search can be as wild as you like, including models, solvers and superoptimisers. Its output is accepted only with a certificate the trusted checker verifies.
- **S7. Supply chain.** Builds are reproducible bit for bit. Every artefact traces to what produced it and the evidence behind it.
- **S8. Secrets.** Secret-independent timing can be specified and checked for designated code. Required by v1; v0 must not rule it out.
- **S9. Contained legacy.** The boundary with existing code is explicit. Foreign code is never trusted by default.

### Performance

- **F1. No hidden cost.** No mandatory tracing garbage collector, and no allocation or control transfer that the interface does not show.
- **F2. Safety is paid for at check time.** *Target:* within 10% of optimised C and Rust on standard compute benchmarks once a native backend exists. *Stretch:* faster than both, by exploiting facts the checker has proved and by search-based optimisation with checked equivalence.
- **F3. Fast feedback.** Re-checking a change to one definition is interactive at any codebase size. *Target:* under 100 ms on a laptop.
- **F4. Checked resources.** Stack depth, allocation and worst-case bounds can be specified and checked where they matter. Required by v1; v0 must not rule it out.

### Tiny

- **T1. Small core.** The language reduces to a core small enough that a mechanised soundness proof is realistic. Count its constructs and judgement forms.
- **T2. Small trusted base.** *Target:* one competent person can audit the checker in a week. Commit to a line count.
- **T3. Small runtime.** No mandatory services. A freestanding program carries kilobytes of runtime, not megabytes. Commit to a number.
- **T4. Small reference.** `CARD.md`, everything an agent needs to write correct Cant, is at most 40 KB.
- **T5. Bootstrappable.** Show a credible path to building the toolchain from a seed small enough to audit, so trust does not rest on an existing compiler binary.

### Agent-native

- **A1. Learnable cold.** A fresh instance of another vendor's model, given only `CARD.md` and the toolchain, writes correct programs. This is measured (section 7).
- **A2. One stored form.** A program has exactly one representation. Layout, ordering and style are not choices an author makes.
- **A3. Local reasoning.** Changing a definition needs that definition and the interfaces it touches, never the whole codebase.
- **A4. Diagnostics are data.** Structured, stable, minimal, and where possible carrying a counterexample and a candidate fix.
- **A5. Concurrent authorship.** Many agents can change one codebase at once. Combining their work never raises a conflict about layout or ordering, and cannot silently break a guarantee.
- **A6. Queryable.** "What can reach the network?", "what rests on this lemma?" and "what evidence backs this binary?" have exact, cheap answers.
- **A7. Provenance.** Every definition records which agent wrote it, against which intent, and which evidence was checked.
- **A8. Economy is measured end to end.** The measure is total tokens to a correct result, not program length. Dense notation that makes models err is a cost.

### Human-facing

- **H1. Specifications are for people.** For each worked example, show what a human reviewer would be asked to read, and argue that a competent non-author could find a mistake in it.
- **H2. Plain answers.** Any artefact can say what is guaranteed, at what grade, checked by what.
- **H3. Views on demand.** A readable rendering of any implementation can be generated. Nothing depends on it.

### Migration

- **M1. Coexistence.** Cant can call and be called through the C ABI, so systems can be replaced piece by piece.
- **M2. Ports carry evidence.** A port ships with evidence against the original: differential tests at least, checked equivalence where feasible.
- **M3. Runs today.** v0 runs on commodity hardware and an existing operating system (Linux on x86-64 or AArch64). New hardware, instruction sets and operating systems are welcome as a long game, not as a precondition.

## 5. Non-goals

- Being pleasant, or even possible, for a person to write by hand.
- Familiar syntax, or compatibility with any existing language.
- Readable implementations. If yours are readable, that should fall out of something you measured.
- Any feature justified only by taste.

## 6. The open design space

### Questions you must answer

Take a position on each. "It depends" is not a position.

| ID | Question |
|---|---|
| Q1 | **Representation.** What is a program, physically? What does an agent emit to create or change one? |
| Q2 | **Surface.** What do models read and write, token by token, and why is that the right trade between density and error rate for models that have never seen it? |
| Q3 | **Specification.** What do people read? How does intent become specification, and how is the specification itself validated? |
| Q4 | **Evidence.** Which proof technology? What is the kernel, what is automated, and what does a certificate look like? |
| Q5 | **Memory and resources.** How are lifetime, aliasing and allocation controlled? |
| Q6 | **Effects and authority.** How is S2 enforced in practice? |
| Q7 | **Failure and totality.** What can fail, diverge or run out, and how is that expressed? |
| Q8 | **Concurrency and distribution.** What is the model, and why can it not race? |
| Q9 | **Compilation.** Which targets and backend? How is the compiler kept out of the trusted base, or kept small inside it? |
| Q10 | **Abstraction and reuse.** Generics, modules, metaprogramming, and what a dependency is. |
| Q11 | **Change over time.** Versioning, refactoring, and how evidence survives a change. |
| Q12 | **Boundary of the language.** Build, packaging, testing, deployment: inside or outside? |
| Q13 | **Legacy.** Foreign calls, sandboxing, and translation of existing code. |
| Q14 | **Learning.** How does a model with no exposure become fluent? How does Cant generate its own training material? |
| Q15 | **Deletions.** What does every mainstream language have that Cant should not? |

### Latitude

All of these are in bounds. None is a suggestion.

- Programs that are not text.
- No distinction between source, build and package.
- A language that is also its own version control, or its own interface to the operating system.
- Implementations treated as a regenerable cache of specification plus evidence.
- A new instruction set or operating system as the long game.
- Equally: arguing that the right answer is a strict profile of an existing language or proof assistant. If so, show exactly what is missing today.

### Heresies

Include at least two ideas a human language designer would reject out of hand. Give the argument for each and a test that would settle it. Then name one idea you expect neither of the other designers to propose.

## 7. How proposals are judged

Proposals are judged on evidence, in three stages.

**Cross-examination (Phase 2).** The other two designers review your proposal blind and try to break it. You revise once.

**Prototype and red team (Phase 3).** You build the smallest executable version of your design: a checker and a way to run programs, covering the task families below. The other two attack it, looking for programs that pass the checker and violate a stated guarantee.

**Benchmarks (Phase 4).** The task suite is written before any proposal is opened, and has held-out tests. Fresh instances of all three vendors' models attempt every task in every design, given only your `CARD.md` and your toolchain. Your design is scored on how well the *other* vendors' models use it.

### Task families

1. Parsers for untrusted input.
2. Stateful protocol handling.
3. Concurrency.
4. Confinement of a hostile dependency.
5. Secret handling.
6. Porting a small C component.
7. Changing unfamiliar Cant code.

A family your prototype cannot run scores zero.

### Metrics

| Metric | What it measures |
|---|---|
| Solve rate | Tasks solved within five check-and-repair rounds, cold. |
| Caught by construction | Share of seeded bug classes a red team cannot get past the checker. |
| Escapes | Accepted programs later shown wrong by held-out tests or fuzzing. |
| Confinement breaks | Any success is a critical finding. |
| Cost | Total tokens and rounds to a correct result. |
| Size | Reference, core and trusted base. |
| Latency | Time to re-check a change. |

The same tasks are run in Rust and in one verification-oriented language, as baselines. If Cant cannot beat what exists, the project needs to know.

### Choosing the base

One design becomes the base of Cant v0. The others contribute grafts. The rule is fixed before any benchmark runs.

1. A design with an unfixed design-level hole in S1, S2 or S6 when red-teaming closes cannot be the base.
2. Designs that clear the learnability gate are ranked by caught-by-construction, then by escapes. *Default gate:* other vendors' models solve at least 60% of tasks. Differences under five percentage points are ties.
3. Ties go to the smaller trusted base, then to the lower cost.
4. If no design clears the gate, or the strongest design on security misses it, the project owner chooses, with both sets of numbers to hand.

Performance is not in this rule, because it cannot be measured honestly before a native backend exists. Your performance claims are recorded as debts and tested in the next round. A failed claim reopens every decision that relied on it.

## 8. How decisions are made

1. **Evidence before votes.** What can be measured is measured. A pre-registered result beats any vote.
2. **Base and grafts.** Features are not voted in one by one. A graft is adopted only if the base's lead editor can integrate it without breaking a guarantee.
3. **Blind votes for judgement calls.** Questions that cannot be measured are voted on at point.vote by fresh instances of each model that do not know who proposed what. Votes stay hidden until all are in. Each carries a rationale and the evidence that would change it. Any juror can play `measure` to demand an experiment in place of a vote.
4. **The project owner can veto anything.**
5. **Everything is recorded:** the evidence, the dissent, and the result that would reopen the decision.

## 9. What to submit now

Write these files in your working directory.

| File | Limit | Contents |
|---|---|---|
| `PROPOSAL.md` | 60 KB | The design, using the sections below. |
| `CARD.md` | 40 KB | The complete reference a cold model would be given. |
| `PREDICTIONS.md` | 8 KB | At least five numeric, falsifiable predictions about how your design will score: at least two about how other vendors' models will cope, and at least one about performance. |
| `examples/E1` to `examples/E7` | None | The worked examples below. Keep each one minimal. |

Anything over a limit is cut off at the limit.

### Sections of `PROPOSAL.md`

1. **Thesis.** At most 150 words: what Cant is, and the one bet that sets this design apart.
2. **Positions.** A table answering Q1 to Q15: your position, why, and what would change your mind.
3. **The core.** Constructs, static semantics and dynamic semantics, precise enough that another model could implement a checker from it.
4. **Trust.** The trusted base, itemised with a size budget. The soundness argument: what is proved, what is argued, what is open.
5. **Requirements trace.** For every ID in section 4: met, partly met or deferred, with a pointer.
6. **Performance.** Compilation strategy. For E2 and E5, the machine code you expect and why no safety check survives to run time.
7. **Human surface.** H1 to H3 demonstrated on E2 and E4.
8. **Heresies.**
9. **Why not what exists.** The strongest existing alternative for this job, and exactly where it falls short.
10. **Risks.** The top five, and the result that would make you abandon the design.
11. **Prototype plan.** The smallest executable subset that can run all seven task families, and its size.

Tag every non-trivial claim `[known]` (with a citation), `[argued]` or `[speculative]`.

### Worked examples

Every designer implements the same seven.

| ID | Example | Must show |
|---|---|---|
| E1 | Copy standard input to standard output. | How authority over the two streams arrives. |
| E2 | Parse untrusted records: a 1-byte tag, a 2-byte big-endian length, then that many bytes. Output a count per tag, or the offset of the first error. | No read out of bounds, termination on every input, bounded memory. |
| E3 | A bounded work queue with several producers and consumers, and a clean shutdown. | No data race, no lost or duplicated item. |
| E4 | A host passes a third-party transform exactly one buffer. | Why the transform cannot open a socket, read a file or keep the buffer afterwards. |
| E5 | Compare two 32-byte secrets in constant time. | What stops the compiler undoing it. |
| E6 | Call an untrusted C function `size_t decode(const uint8_t *in, size_t in_len, uint8_t *out, size_t out_cap)`. | The boundary, and what remains guaranteed. |
| E7 | The E2 format gains an optional 4-byte checksum. | Exactly what an agent submits to make the change, and which evidence is re-checked and which is reused. |

Each example directory contains:

- `implementation`: exactly what an agent would emit. If it is not text, give the serialisation and explain it.
- `human.md`: what a person would review.
- `evidence.md`: the evidence produced, and its grade.
- `seeded-bug.md`: one plausible bug, and the diagnostic the toolchain returns, as data.

## 10. Rules of engagement

- **Work alone.** Do not look for other proposals or read outside your working directory. You may search the web for prior art.
- **Stay anonymous.** Do not name yourself, your model or your vendor anywhere. Proposals are reviewed blind.
- **Be concrete.** Reviewers will assume anything not shown in an example does not work.
- **Test your own claims.** You may write and run code to check your ideas. Only the files in section 9 are read.
- **Do not write to persuade.** Your readers are models that will try to break every claim.
- **Say what you do not know.**
