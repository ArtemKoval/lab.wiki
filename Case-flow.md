# Case flow — from queue to paid award

The happy path, the sign-off pause, and the send-back, as the engine runs
them. The screening step and the deterministic award engine are the parts
that keep the model honest.

```mermaid
sequenceDiagram
    autonumber
    participant Q as Queue (waiting)
    participant S as Screening model
    participant A as Case agent (LangGraph)
    participant B as Backend
    participant W as Worker (lead)
    participant D as Database

    Q->>A: start(case) — waiting → in progress (once per attempt)
    A->>S: the case, before the case agent sees it
    S-->>A: clean / instructions found
    alt instructions found
        A->>B: record decision "refer" (the agent never sees the case)
    end
    A->>B: get_case, get_contract, get_case_history (tools)
    A->>B: search_documents, read_section (wording + manual, with sources)
    A->>B: calculate_award (deterministic rules from the pack)
    A->>B: record_decision (approve/decline/refer, reason + section)
    alt award over the approval limit
        A-->>A: interrupt() — state saved
        B->>D: case = waiting_for_sign_off
        W->>B: sign-off (records who and when) — or send-back with a note
        B-->>A: resume the case from its checkpoint
        A->>B: pay_award (only after the resumed decision)
    else award within the limit
        A->>B: pay_award (once)
    end
    B->>D: case = decided, payment recorded
```

## Failure path

```mermaid
flowchart TD
    f[An attempt fails] --> g{Which failure?}
    g -->|rate limit or timeout| w[Waits and carries on from the checkpoint, same attempt]
    g -->|any other error, first time| r[Back to waiting; the run retries it]
    g -->|any other error, second time| l[Left for a worker]
    w -->|still failing after the waits| i[Stays in progress for the next run]
```

## Rules that hold everywhere

- A case moves to in progress once per attempt; a second start is refused.
- No case is decided or paid twice: a repeat returns the case, a different
  decision is refused.
- Payment is refused while a case waits for sign-off, whatever the agent does.
- One bad case never stops a run.
