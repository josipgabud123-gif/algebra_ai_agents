# Java 04 plan — replace the JDK HTTP transport, one verified step at a time

This plan is the execution specification for building a custom HTTP/1.1
transport under the existing Java 03 application. It is written to be executed
by a separate agent that has read only `AGENTS.md`, this file, `contracts/` and
the one active step file.

Companion documents: [transport contract](contracts/transport.md) for protocol
decisions, [design contract](contracts/design.md) for interfaces and ownership,
[checkpoint protocol](workflow/checkpoints.md) for acceptance,
[recovery](workflow/recovery.md) after interruption, and [log.md](log.md) for
live state.

## 1. Baseline and assumptions

Observed baseline in this planning checkout on 2026-12-11:

| Fact | Observed value |
|---|---|
| JDK | OpenJDK 21.0.11 LTS (Microsoft) |
| Maven | 3.9.11 |
| `mvn -B verify` | BUILD SUCCESS |
| Tests | 107 run, 0 failures, 0 errors, 0 skipped |
| Production files importing `com.sun.net.httpserver` | 8 |
| Git root of this checkout | the shared `algebra_ai_agents` repository |

Assumptions this plan depends on:

- The 107-test baseline is the floor. No step may reduce it, and no step may
  introduce a skipped test.
- Execution happens in an independent copy outside `algebra_ai_agents`, with its
  own Git history, per `workflow/checkpoints.md`. This planning checkout is
  never committed to.
- `java.net.URI`, `java.net.ServerSocket`, `java.net.Socket`, socket streams,
  virtual threads and `java.util.concurrent` are the only transport tools. No
  new Maven dependency is added at any step.
- The JDK HTTP client stays in tests and `LoadProbe`. The JDK `HttpServer`
  stays runnable behind an adapter until the end of the exercise.

## 2. Step list and dependency order

| Step | Goal | Proof of completion | Depends on |
|---|---|---|---|
| 01 | Introduce `Request`, `Response`, `Exchange` and `AppHandler`; move the JDK server behind an adapter | no production file outside `edu.algebra.http.jdk` imports `com.sun.net.httpserver`; 107 tests still pass | baseline |
| 02 | Parameterize the shared application tests over a `TransportFactory`, with the JDK factory as the only registered transport | the shared suites run through the factory seam; totals unchanged or higher; zero skips | 01 |
| 03 | Accept loop: bind `127.0.0.1`, one virtual thread per connection, bounded shutdown, fixed canned response | raw-socket tests: concurrent connections, port 0, close releases the port, rebind succeeds | 01 |
| 04 | Request head parser: request line and headers with every limit from the transport contract | parser tests over deliberately fragmented input, premature EOF, oversized and malformed metadata | 03 |
| 05 | Fixed-length body reader: `Content-Length` validation and bounded reading | tests for valid, missing, duplicate, non-numeric, oversized and truncated bodies | 04 |
| 06 | Response writer: status line, header order, framing headers, body suppression | raw-socket byte-for-byte assertions, including UTF-8 lengths, `HEAD` and `204` | 03 |
| 07 | Reconnect the application: register the custom factory so every shared test runs on both transports | all shared application suites pass twice; statuses, headers and bodies identical | 02, 05, 06 |
| 08 | Bounds and recovery: read deadlines, connection limit, error responses, cleanup, bounded shutdown | stalled client does not block others; 257th connection gets `503`; permits and sockets released after failures | 07 |
| 09 | Chunked request bodies: decoding, limits, trailers, conflicting framing | chunked binary echo through 4096 bytes, `413` above the limit, `400` for ambiguous framing | 08 |
| 10 | Handoff: packaged run, manual console checks, measured load, documented subset | both transports green, `200/10` load result recorded, docs updated, limits stated | 09 |

Ten steps rather than the eight sketched in
[the scope draft](plans/next-practice.md). Two deviations, both deliberate:

- **Test parameterization is its own step (02).** The draft folds it into the
  first increment. Step 01 already edits eight production files; adding a
  parameterization sweep across six test classes to the same diff would produce
  a change no reviewer can read in one sitting, and a failure in it would be
  indistinguishable from a failure in the interface extraction.
- **Chunked decoding is separated from measurement (09 and 10).** The draft
  pairs them. Chunked decoding is the last correctness gap and the gate for
  claiming Java 03 compatibility; load measurement is an observation that can
  succeed while correctness is broken. Mixing them lets one mask the other.

## 3. Why this order is safe

Each step is safe to accept because the next one cannot start without it, and
because a failure inside it is visible before anything depends on it.

- **01 before everything.** Until the application stops naming `HttpExchange`,
  no second transport can exist. This step changes types, not behavior: the
  whole 107-test suite is the regression gate, and any behavioral drift fails
  immediately. It is the only step that touches handler code for reasons
  unrelated to the new transport.
- **02 before 07, not before 03.** The seam that runs one assertion against two
  transports must exist before the second transport appears, or the custom
  transport would be merged with no comparison. It does not block the transport
  work, so 02 and 03 depend on 01 but not on each other.
- **03 before 04 and 06.** A connection must exist before there is anything to
  parse or write into. A canned response keeps this step testable on its own:
  raw-socket tests can assert accept, overlap, close and rebind without a parser.
- **04 before 05.** The body's framing is declared in the headers, so the head
  must parse before a body can be read. Reversing this would force the body
  reader to re-parse headers.
- **06 independent of 04 and 05.** Writing bytes out does not depend on reading
  bytes in. Keeping the writer on its own branch of the dependency graph means
  exact-byte assertions are available before the full path exists, and a writer
  bug cannot hide inside a parser failure.
- **07 is the compatibility gate.** It is the first step where application
  behavior flows through the custom transport, and the first where both
  transports are compared. Everything before it is provable with raw sockets;
  nothing after it may regress it.
- **08 after 07.** Deadlines, limits and cleanup are only meaningful once there
  is a complete request path to bound. Adding them earlier would mean testing
  them twice, once against the canned response and again against the real path.
- **09 after 08.** Chunked decoding reads an unbounded sequence from a socket
  and therefore depends on deadlines and limits already being in place.
- **10 last.** Measurement and handoff evidence describe a finished system.

A failed step stops progress by construction: the checkpoint protocol forbids
starting a successor while the current step is `pending`, `in_progress`,
`failed` or merely `verified`. Only a confirmed local commit moves a step to
`complete`, and every step's dependency names the step whose commit must exist.

## 4. Ownership and dispatch rules

The main session is the orchestrator. It never writes production code.

| Role | May write | May not |
|---|---|---|
| orchestrator | `log.md`, `plan.md`, `steps/`, `contracts/`, staging, commits | source, tests, evidence |
| java-builder | the production files listed in the active step | tests, log, contracts, evidence, Git state |
| test-builder | the test files listed in the active step | production source, log, contracts, Git state |
| verifier | `evidence/step-NN/attempt-N/` only | any source, test, log or contract file |

Dispatch is strictly sequential: java-builder, then test-builder, then verifier,
one at a time. Before each dispatch the orchestrator requires active worker =
none and records intent in `log.md`; after dispatch it persists the actual task
ID. An acknowledgement is not a result. No worker delegates further, and no
replacement worker is launched while one is pending.

Each task envelope contains exactly: the step number, the base commit, the goal,
the allowed file list, the interface excerpt it must honour, the acceptance
commands, the evidence directory and the return format. It does not contain the
whole plan, the whole contract set or unrelated steps.

If native subagents are unavailable, the roles are performed sequentially in the
same session and `log.md` records `execution_mode: sequential-role-fallback`.
Independence is not claimed in that case.

## 5. Model choices and availability

Models actually available to this harness at planning time: `opus`, `sonnet`,
`haiku` and `fable`, selectable per dispatched worker; the planning session runs
on Claude Opus 5. The agent profiles under `.claude/agents/` do not pin a model,
so the harness default applies unless a step names one.

| Role | Model | Why |
|---|---|---|
| orchestrator | session default (opus) | holds the plan, judges acceptance, reviews diffs |
| java-builder | opus for steps 04, 05, 08, 09; sonnet otherwise | parsing, framing and concurrency carry the real difficulty; the mechanical steps do not |
| test-builder | opus for steps 04, 05, 08, 09; sonnet otherwise | adversarial input design is the hard part of those steps |
| verifier | sonnet | it runs named commands and transcribes real output; judgement is not required and cheaper execution reduces the incentive to skip attempts |

Token and cost accounting: the host exposes session-level usage, but not a
per-worker token breakdown. Per-step token figures are therefore recorded as
`unavailable` rather than estimated.

## 6. Context and repair limits

- A worker receives the active step file, the relevant contract section and the
  files it is allowed to change. It does not receive other step files.
- Repair limit: **two** repair attempts per step, each a new attempt directory.
  After the second failure the orchestrator stops, records the exact failing
  command and output, and reports. It does not widen the step, relax the gate,
  weaken a test or switch models to obtain a pass.
- A repair attempt is owned by the role that caused the failure: a failing
  production behavior returns to java-builder, a wrong or missing assertion to
  test-builder, an incomplete or unreadable transcript to the verifier.
- If a step needs more than two repairs, that is evidence the step is too large;
  the orchestrator stops and proposes splitting it rather than continuing.

## 7. Evidence and checkpoint protocol

Every accepted step requires all of:

1. The step's focused tests, by name, passing.
2. `mvn -B clean verify` with exit 0, a nonzero test total at or above 107, and
   zero failures, errors and skipped tests.
3. The manual observations named in the step file, with their actual output.
4. `evidence/step-NN/attempt-N/` containing `verification.md`, raw
   `.stdout.txt` and `.stderr.txt`, command metadata with timestamp, cwd, exact
   command and exit code, and a SHA-256 manifest of `pom.xml` and every
   production and test source file.
5. An orchestrator review of the actual diff against the step's allowed files.
6. Explicit staging, the whitespace gate from `workflow/checkpoints.md`, and one
   commit with the step's intended message.
7. The observed commit hash written back into `log.md`.

Failed attempts are kept. A later edit to any hashed file invalidates that
attempt's evidence and requires a new verification run.

## 8. Stop and resume

Ready-to-paste orchestrator prompts for every boundary below are in
[prompts/execute-plan.md](prompts/execute-plan.md).

`STOP_AFTER` names one step from this plan. The suggested first stop point for
execution is **STOP_AFTER=02**: it ends with the application fully decoupled
from the JDK and the comparison seam in place, while no custom transport code
exists yet, which is the smallest state worth reviewing.

On a stop or interruption the orchestrator writes the current step, attempt,
base commit, active worker, exact next command and reason into `log.md` before
yielding, and preserves partial work. Resumption reads `log.md` and
`workflow/recovery.md` and continues the same attempt; it never resets, cleans,
amends or re-initializes.

## 9. Open decisions

These are recorded rather than invented, as required by the planning prompt.

1. **Persistent connections.** Out of the core build. Whether to add
   `keep-alive` as an eleventh step depends on remaining class time; it changes
   sections 7 and 8 of the transport contract and needs its own tests.
2. **Whether `Date` is worth emitting.** The transport contract says yes, for
   parity with the JDK output students will compare against. No test asserts its
   value, only its syntax, so this could be dropped with one contract edit.
3. **Connection limit of 256.** Chosen as a round number comfortably above the
   10-client load probe and far below any OS descriptor limit. It has no
   measured basis and should be revisited if step 10's measurement shows
   contention.
4. **Whether step 06 should precede step 04.** Both are valid first children of
   step 03. The writer is the simpler component and would give an earlier
   confidence win; the parser is the larger risk and arguably belongs earlier.
   This plan keeps the parser first so that the hardest work meets the gate
   soonest, but the order could be swapped without affecting any other step.
5. **Load measurement target.** Java 03 recorded 1993 requests/second on an
   Apple M4 Max. That figure is not a target and must not be copied. Step 10
   records whatever this machine actually produces, with its own hardware note.
