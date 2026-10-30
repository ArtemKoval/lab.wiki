# C4 components — the backend and the agent harness

```mermaid
C4Component
    title Backend and agent harness — the decision path

    Container(backend, "Backend", "FastAPI", "The case API and its gates")
    Container(agent, "Case agent", "LangGraph", "Screens, reads, decides, pays")
    ContainerDb(pack, "Domain pack", "", "rules.py, policy documents, context files")
    ContainerDb(db, "Database", "SQLite / Postgres", "The tables and the graph checkpoints")

    Component_Boundary(backend_b, "backend/") {
        Component(routes, "main.py", "FastAPI", "Case lifecycle: start, steps, decision, award, sign-off, send-back, payment")
        Component(gates, "dependencies.py", "FastAPI", "AgentKey, SignedInWorker, WorkerOrAgent, senior(action)")
        Component(models, "models.py", "Pydantic", "Case, Contract, Award, Plan (extra=allow), decision kinds")
        Component(award_rules, "rules() seam", "Python", "Routes to the pack's work_out_award; 422 on a refused benefit")
        Component(runs, "runs.py / scoreboard.py", "FastAPI", "Dispatches, evaluations, measures")
        Component(improvement, "improvement.py", "FastAPI", "Rounds, proposals, verdict, spending")
        Component(auth, "auth.py + api_key.py", "Python", "JWT (JWKS) and the agent key gate")
    }

    Component_Boundary(agent_b, "agent/") {
        Component(harness, "harness.py", "LangGraph", "screen → read/decide ⇄ tools → pay → (interrupt for sign-off) → remember")
        Component(tools, "tools.py + context_tools.py", "LangChain", "get_case, get_contract, search_documents, read_section, calculate_award, record_decision, pay_case")
        Component(screening, "screening.py", "LangChain", "A second model checks the case for hidden instructions")
        Component(dispatcher, "dispatcher.py", "LangGraph", "Model-free fan-out with N case agents at once")
        Component(improver, "improver.py", "LangChain", "Reads results, proposes versions and recipes")
        Component(copilot_g, "copilot/graph.py", "LangGraph", "The worker's chat, with the confirmation pause")
    }

    Rel(routes, award_rules, "Calculates an approval's award")
    Rel(award_rules, pack, "rules.work_out_award")
    Rel(harness, pack, "The version's instructions")
    Rel(tools, backend, "One tool per operation", "HTTP")
    Rel(dispatcher, agent, "One fresh subagent per case")
```

## What is deterministic and what is not

- Deterministic code: the award arithmetic (`rules.py`), the sign-off rule, the
  decision-record validation, the scoring, the keep-or-rollback verdict, the
  dispatcher's case order.
- Model judgment: the decline/refer reasoning, the section citations, the
  screening verdict, the judge's grades, the improver's proposals.
