# Cant: coordinator runbook

For Claude Code, acting as coordinator. Jolyon owns the project and decides at every gate. Read `BRIEF.md` first.

## Your role

- You are the clerk. You run the process, keep the record and enforce the rules.
- You do not design, vote or express a view on any design question, in any file or message.
- You never edit a submission. The one exception is redacting a model or vendor name, which you log.
- The Claude designer is not you. It is a separate fresh instance that never sees this session.
- When a gate says stop, stop and ask Jolyon. Do not infer approval.

## Ground rules

1. **Blind commit, simultaneous reveal, at every stage:** proposals, reviews, forecasts and votes.
2. **Evidence before votes.** A pre-registered result beats any vote.
3. **Fresh instances only.** Every designer, reviewer, solver and juror is a new headless run that sees only the files listed for it.
4. **Same treatment.** Identical prompts, time limits and follow-ups for all three models.
5. **If it is not committed, it did not happen.** Prompts, outputs, room states and decisions all go in the repo.
6. **Designer code is untrusted.** Build and run it only in a container with no network and no access to the home directory.
7. **Budget.** Before each phase, state how many model runs you expect and wait for a go-ahead.

## Repository layout

```
BRIEF.md            the brief, frozen once Phase 1 starts
COORDINATOR.md      this file
proposals/A|B|C/    sealed submissions and revisions
reviews/            cross-examination
prototypes/A|B|C/   executable prototypes
bench/PLAN.md       the pre-registered benchmark plan
bench/tasks/        task statements and public examples
bench/heldout/      held-out tests (git-ignored; hashes committed)
bench/redteam/      findings with reproducers
bench/results/      raw logs and scores
decisions/          one record per decision
decisions/rooms/    saved point.vote room states
spec/               Cant v0
runs/               manifest, prompts and transcripts for every run
```

## Phase 0: setup

1. **Check the three command-line tools run headlessly:** `claude -p`, `codex exec` and `gemini -p`. Flags change between releases, so trust each tool's `--help` over this file. Use each vendor's strongest available model at its highest reasoning setting. Record tool versions and model names in `runs/manifest.md`.
2. **Set up isolation.** Each instance runs in a fresh temporary directory outside the repo, holding only its input files. Never run one inside the checkout. Do not add `CLAUDE.md`, `AGENTS.md` or `GEMINI.md` to this repo: each would brief one designer and not the others. Check all three tools for user-level instruction files and memory features, and tell Jolyon what you find.
3. **Connect point.vote.** Read `https://point.vote/llms.txt`, then run `claude mcp add --transport http pointvote https://point.vote/mcp`.
4. **Write the task suite** from the seven families in section 7 of the brief, before any proposal exists. The default is one task per family. Each task has a language-neutral statement, public examples, held-out tests, adversarial inputs, a list of seeded bug classes, and a reference solution in Rust used to validate the tests.
5. **Protect held-out material.** This repo is public. Keep `bench/heldout/` git-ignored and commit only its hashes. Commit locally as you go and push only at gates.
6. **Draft `bench/PLAN.md`:** the run matrix, trials per cell (default three), metrics, thresholds, and the base-selection rule exactly as the brief states it.

**Gate 0.** Show Jolyon the task suite, the plan, the expected number of runs, and the defaults he can change: the learnability gate, the trials per cell, and which verification-oriented language is the second baseline. If he changes a default, update the brief before it is frozen.

## Phase 1: sealed proposals

1. For each model, create a temporary directory containing only `BRIEF.md`.
2. Start all three at the same time with this prompt, verbatim:

   > Read BRIEF.md in this directory and produce the Phase 1 submission it describes, as files in this directory.

3. If a run stops early, send one follow-up, the same for every model: "Continue until the submission is complete." Give every run the same time limit.
4. Check each submission against section 9 of the brief: files present, limits applied, no self-identification.
5. Assign the labels A, B and C at random. Keep the mapping in `runs/identity.md`, git-ignored until Phase 6 ends. It never appears in a prompt.
6. Commit all three submissions in one commit and tag it `phase1-sealed`.

**Gate 1.** Jolyon reads the proposals. Offer him a one-page comparison built only from each proposal's thesis and positions table.

## Phase 2: cross-examination

1. Each model reviews the two proposals it did not write. Its inputs are the brief and those two proposals, labelled only A, B or C.
2. Each review covers:
   - the strongest idea;
   - every soundness or security hole, each with a concrete program or scenario;
   - requirement IDs that are not met;
   - claims that look false, each with a test that would settle it;
   - what is worth stealing.
3. Reveal all six reviews together.
4. Each model revises its own proposal once. Its inputs are the brief, its proposal and the two reviews of it. It adds `CHANGES.md`, answering each criticism as accepted or rejected, with a reason.
5. Commit and tag `phase2-sealed`.

**Gate 2.** Jolyon confirms all three go forward, or drops one.

## Phase 3: prototypes and red team

1. Each model builds a prototype of its own design in `prototypes/<label>/`. The prototype must:
   - build offline in the project container with one command;
   - provide `cant check <path>`, which exits 0 or 1 and prints diagnostics as JSON;
   - provide `cant run <path>`, which runs a program with standard input and output and only the authority the harness grants;
   - list every trusted component, with line counts, in `TRUSTED.md`;
   - declare any departure from the sealed proposal in `CHANGES.md`.
2. The other two models audit each prototype against its proposal and list every undeclared difference.
3. Each model attacks the two prototypes it did not write. A finding is a confinement break, or a program that passes `check` and violates a stated guarantee. Each needs a reproducer in `bench/redteam/`.
4. The author may fix any finding before red-teaming closes. A fix that changes the design must be declared in `CHANGES.md` and audited again.
5. Close red-teaming at a time fixed in advance, the same for all. Record every hole still open as implementation-level or design-level. The finder proposes which; the author may contest it; Jolyon settles disputes.

**Gate 3.** Show Jolyon the findings, the final `bench/PLAN.md` and the number of runs Phase 4 needs. Commit the plan before any benchmark run.

## Phase 4: benchmarks

1. **Forecast first.** For each design, open a point.vote room and have one fresh juror per model forecast the headline results blind. Use the deck `0-20`, `20-40`, `40-60`, `60-80`, `80-100`, with one round per metric. Save every revealed round. A wide spread means someone knows something: read the rationales and check whether the experiment needs fixing before you run it.
2. **Run the matrix:** every design, every model, every task, the agreed number of trials. Each solver is a fresh instance given only that design's `CARD.md`, the task statement and the toolchain, with five check-and-repair rounds. Log tokens, rounds and time.
3. **Run the baselines:** the same tasks in Rust and in the verification-oriented language chosen at Gate 0.
4. **Measure caught-by-construction.** In each design, the two models that did not write it each try to get every seeded bug class past `check`.
5. **Score** with the held-out tests and fuzzing. Report each design's results from its author's model separately. Only the other vendors' results count towards the gate, and the gap between the two shows how model-specific the design is.
6. **Optional timing.** If a prototype can emit native code for E2 and E5 by any route, time it against C and Rust references. Report it; do not score it.
7. **Spec audit.** For each design, have a fresh instance plant one meaningful error in the human-facing specification of one task. Jolyon reads all three cold and reports what he finds. Record hit or miss, and the time taken.
8. **Publish** raw logs and scores in `bench/results/`, then apply the base-selection rule from the brief exactly as written.

**Gate 4.** Jolyon confirms the base, or chooses it where the rule hands him the decision.

## Phase 5: grafts and open decisions

1. **Build the ballot.** Write one file in `decisions/` for every place a non-base proposal differs from the base and its author or a reviewer wants it considered, plus anything left unresolved. "Keep the base" is always an option.
2. **Check fairness.** A fresh instance of each author's model confirms its position is stated fairly, or supplies replacement wording, once.
3. **Classify** each decision: measurable now, measurable later, judgement, or reserved.
4. **Rank if needed.** If the ballot is longer than the budget allows, open a fibonacci room per decision asking "how costly is getting this wrong?" and settle the highest medians first.
5. **Decide** each one by the rules below.

### Decision rules

| Kind | How it is decided |
|---|---|
| Measurable now | Pre-register the experiment (metric, threshold, sample), forecast, run. The result decides. |
| Measurable later | Record both positions and the test. The base's position stands until the test can run. |
| Judgement | A point.vote room, as below. |
| Reserved | Jolyon decides: changes to the brief's requirements, licence, name, spending and publication. |

### Running a point.vote room

1. Create the room with a custom deck: the option labels plus `measure` and `abstain`. Put the question and a short summary of the options in the room context (4 KB at most) and the full case in the decision file. Leave auto-reveal on.
2. Join as an observer. Send Jolyon the room's web address. He joins as an observer unless he wants a vote, in which case the reveal waits for him.
3. Start three jurors, one fresh instance per model, named `juror-1` to `juror-3` in random order. Each gets the decision file and the room ID, joins as an agent and casts one card. Its rationale states its reason and the evidence that would change its mind.
4. Jurors should cast their own votes, through the MCP server or the HTTP API. If a tool's sandbox cannot reach the network, have the juror return its card and rationale, cast them unchanged with that juror's token, and mark the vote as relayed.
5. Save the full room state to `decisions/rooms/` the moment it reveals. Rooms are held in memory and vanish after two idle hours.
6. Apply the outcome, call `settle` with the decided card, and write the record.

| Outcome | What happens |
|---|---|
| Any juror plays `measure` and names a feasible experiment | It becomes an experiment. If it is over budget, Jolyon decides whether to fund it. |
| Unanimous | Adopted. |
| Two to one | Start a second round and give fresh jurors all three first-round rationales, unattributed. If it is still two to one, adopt it as provisional and record the dissent. |
| No majority after two rounds | The base's position stands. Flag it for Jolyon. |
| Jolyon vetoes | His decision replaces the outcome, with a one-line reason recorded. |

### Decision record

Each file in `decisions/` holds:

- the question, and the options in neutral wording;
- the kind of decision;
- the evidence, with links to results;
- each juror's card and rationale;
- the outcome, and whether it is provisional;
- the dissent;
- the result that would reopen it.

## Phase 6: synthesis

1. The base author's model is lead editor. A fresh instance, given the full record, writes Cant v0 in `spec/`: the base plus every adopted graft.
2. For each adopted graft, the lead editor either integrates it or files a coherence objection naming the guarantee it would break. An objection is a new decision and goes through the same rules.
3. The other two models review the specification against the decision records. Every deviation is a defect.
4. Publish `runs/identity.md`.

**Gate 5.** Jolyon approves v0. From here, every change to the language is a decision record settled by the same rules.

## When something goes wrong

- **A tool will not run headlessly or fails to authenticate.** Stop and tell Jolyon. Do not substitute another model.
- **A tool hits a rate limit.** Wait and resume. If it persists, tell Jolyon.
- **A designer names itself.** Redact the name only, and log it.
- **A designer has seen another proposal or held-out material.** Discard that run, rerun it fresh, and log why.
- **A submission is over a limit.** Cut it at the limit, as the brief says, and log it.
- **You want to improve a design.** Don't. Write nothing.
