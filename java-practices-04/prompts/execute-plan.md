# Orchestrator instructions for this plan

Filled-in execution prompts for [plan.md](../plan.md). The starter's
[execute.md](execute.md), [continue.md](continue.md) and [stop.md](stop.md)
are generic templates with placeholders; this file resolves them against our
ten steps and our chosen stop boundaries.

Use these only in the independent student copy outside the shared practices
repository. Confirm that before pasting anything:

```powershell
cd <your independent copy>; git rev-parse --show-toplevel
```

An error is the required result before the first run. After the baseline
commit exists, the same command must print the independent copy's own path
and never a parent repository.

## What the orchestrator owns, and what you do not

You paste a prompt and read the report. You do not run `git init`, stage
files, commit, or run the acceptance commands yourself. Per
[workflow/checkpoints.md](../workflow/checkpoints.md) and
[AGENTS.md](../AGENTS.md), the orchestrator owns `log.md`, acceptance,
staging and every checkpoint commit; `java-builder`, `test-builder` and
`verifier` are dispatched one at a time and never delegate further.

Your job between runs is review: read the diff, the evidence directory and
the log, and decide whether the checkpoint deserved to be accepted.

## Stop boundaries

| STOP_AFTER | State reached | Why stop here |
|---|---|---|
| `02` | application decoupled from the JDK, comparison seam in place, no custom transport code yet | smallest reviewable state; proves the interface extraction lost no behavior |
| `06` | accept loop, parser, fixed-length bodies and response writer exist, still unconnected | all raw-socket work done and provable without the application |
| `07` | application served through the custom transport, every shared test runs twice | the compatibility gate; fixed-length framing only |
| `09` | chunked bodies decoded | first point where full Java 03 compatibility may be claimed |
| `10` | measured handoff evidence and documentation | end of the exercise |

Never set `STOP_AFTER` past a step whose dependencies are not accepted. The
dependency column in [plan.md](../plan.md) section 2 is authoritative.

## First run

Start the agent in the independent copy:

```powershell
cd <your independent copy>; claude --agent orchestrator
```

Then paste:

```text
Act as .claude/agents/orchestrator.md for Java 04.
I have reviewed the root plan.md, steps/ and contracts/ and authorize execution.
MODE=EXECUTE
STOP_AFTER=02

Reconcile log.md, Git root/status/history and evidence first. Confirm this
is an independent student workspace; never commit into a parent repository.
Follow workflow/checkpoints.md for the verified baseline import if it does
not already exist. Maven, production source and tests are already present.
Do not repeat Java 03's bootstrap or execute its archived plan.

Build only eligible steps of our reviewed plan, in dependency order through
STOP_AFTER. Dispatch java-builder, test-builder and verifier sequentially;
save actual task IDs and wait for real completion. Record fallback honestly
if native delegation is unavailable. Capture real focused tests, mvn -B
verify, manual checks, test totals and source hashes. Retain failed attempts.
Only the orchestrator accepts, updates log.md and makes checkpoint commits.
A failed gate prevents advancement. Honor normal approvals and direct stops.
Report each accepted hash and stop at the requested boundary. Do not push.
```

The baseline import happens inside this run. It is not a Java 04 checkpoint:
`log.md` must still show all ten steps pending after it, with only the
baseline hash recorded.

## Later runs

```text
Continue the reviewed Java 04 plan as the orchestrator.
MODE=EXECUTE
STOP_AFTER=<06, 07, 09 or 10>
Reconcile log.md, Git and evidence using workflow/recovery.md first.
Complete only eligible steps in dependency order through STOP_AFTER.
Keep sequential ownership, actual verification, retained evidence and one
local commit per accepted step. Report checks, hash and next action after
each checkpoint. Stop at the requested boundary. Do not push.
```

## Stopping

At the next clean boundary:

```text
Finish only the active step: verify, record evidence and log, make its local
checkpoint commit and report the hash. Stop before another step. If any
check fails, record the failure and stop without a completion commit.
```

Immediately, mid-step:

```text
Stop now. Cancel active workers and wait until they stop writing. Preserve
partial changes. If tools remain available, record phase/step, base, paths,
actual checks, open issue and next action in log.md; mark an active
implementation step interrupted. Do not mark complete or commit unfinished
work. Report how to resume with resume.md.
```

A deliberate stop and a clean resume are themselves required handoff evidence
per [steps/10](../steps/10-handoff.md), so run this at least once on purpose
rather than only after an accident.

## What to check after every run

1. `git log --oneline` shows one commit per accepted step, with the intended
   message from that step file and nothing else.
2. `git status --short` is clean apart from the live `log.md` confirmation.
3. `evidence/step-NN/attempt-N/` exists for every accepted step, failed
   attempts included, with real transcripts and a SHA-256 manifest.
4. `log.md` state matches Git: no step marked `complete` without a hash, and
   no hash without a matching commit.
5. The diff touches only the files listed under that step's "Allowed files".
6. Surefire totals never fall below the 107-test baseline and never show a
   skipped test.

If any of these disagree, the checkpoint was not acceptable regardless of what
the report said. Reconcile with [workflow/recovery.md](../workflow/recovery.md)
before continuing.

## If the agent asks you a question

Record the question before answering it. A question means the active step file
did not contain something the executor needed, which is a defect in the plan
and not in the agent. The repair is an edit to that step file, after which the
run is restarted from the same boundary.
