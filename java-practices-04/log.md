# Java 04 progress

## Current state

- Phase: planning_complete_awaiting_review
- Mode: PLAN
- STOP_AFTER: PLAN
- Plan: [plan.md](plan.md), ten steps, all pending
- Contracts: [transport.md](contracts/transport.md), [design.md](contracts/design.md)
- Execution prompts: [prompts/execute-plan.md](prompts/execute-plan.md)
- Active step: none
- Active worker/task ID: none
- Execution mode: not started
- Baseline commit: none in this starter; execution must create one in an
  independent copy outside `algebra_ai_agents`
- Last accepted implementation checkpoint: none
- Starter preparation checks: see [VALIDATION.md](VALIDATION.md)
- Planning baseline observed 2026-12-11: `mvn -B verify` BUILD SUCCESS,
  107 tests, 0 failures, 0 errors, 0 skipped, JDK 21.0.11, Maven 3.9.11
- Next action: student review of plan.md, steps/ and contracts/. Execution
  requires a separate explicit instruction naming MODE=EXECUTE and a
  STOP_AFTER from the reviewed plan; the suggested first stop point is 02.

## Implementation checkpoints

| Step | State | Depends on | Owner | Attempt | Base | Evidence | Intended commit message | Next action |
|---|---|---|---|---|---|---|---|---|
| 01 interfaces | pending | baseline | java-builder, test-builder, verifier | 0 | baseline | evidence/step-01/ | `step-01: introduce transport-neutral interfaces behind a JDK adapter` | await execution instruction |
| 02 shared test seam | pending | 01 | test-builder, verifier | 0 | step-01 | evidence/step-02/ | `step-02: run shared application tests through a transport factory seam` | blocked on 01 |
| 03 accept loop | pending | 01 | java-builder, test-builder, verifier | 0 | step-01 | evidence/step-03/ | `step-03: add accept loop with per-connection tasks and bounded shutdown` | blocked on 01 |
| 04 request head | pending | 03 | java-builder, test-builder, verifier | 0 | step-03 | evidence/step-04/ | `step-04: parse request line and headers with bounded reads` | blocked on 03 |
| 05 fixed-length body | pending | 04 | java-builder, test-builder, verifier | 0 | step-04 | evidence/step-05/ | `step-05: read fixed-length request bodies within declared limits` | blocked on 04 |
| 06 response writer | pending | 03 | java-builder, test-builder, verifier | 0 | step-03 | evidence/step-06/ | `step-06: write responses with exact framing and body suppression` | blocked on 03 |
| 07 reconnect application | pending | 02, 05, 06 | java-builder, test-builder, verifier | 0 | step-06 | evidence/step-07/ | `step-07: serve the application through the custom transport` | blocked on 02, 05, 06 |
| 08 bounds and recovery | pending | 07 | java-builder, test-builder, verifier | 0 | step-07 | evidence/step-08/ | `step-08: bound reads, connections and failure cleanup` | blocked on 07 |
| 09 chunked bodies | pending | 08 | java-builder, test-builder, verifier | 0 | step-08 | evidence/step-09/ | `step-09: decode bounded chunked request bodies` | blocked on 08 |
| 10 handoff | pending | 09 | orchestrator, verifier | 0 | step-09 | evidence/step-10/ | `step-10: record measured handoff evidence and document the HTTP/1.1 subset` | blocked on 09 |

No step is complete. The presence of this plan is not progress on any
implementation checkpoint.

## Events

- Starter prepared from the completed Java 03 reference. No custom HTTP
  transport or Java 04 implementation checkpoint is included.
- 2026-12-11, planning session: inspected the baseline, ran `mvn -B verify`
  (107 tests, all passing), identified the eight production files importing
  `com.sun.net.httpserver` and the nine `HttpExchange` members the application
  actually uses.
- 2026-12-11: wrote `contracts/design.md`, `contracts/transport.md`, `plan.md`
  and `steps/01` through `steps/10`. No source, test or POM file was changed;
  no Git history was created and no commit was made.
- Open decisions are recorded in `plan.md` section 9 rather than resolved
  silently.
