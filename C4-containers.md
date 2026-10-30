# C4 containers — inside the crm engine

```mermaid
C4Container
    title crm engine — containers

    Person(worker, "Case worker / lead")
    System_Boundary(crm, "CRM engine (crm/)") {
        SystemDb(pack, "Domain pack (crm/domains/<name>)", "Manifest, rules.py, policy documents, context files, seed data, instructions, evals")
        ContainerDb(db, "Database", "SQLAlchemy: SQLite locally, Postgres at rollout", "Cases, decisions, awards, runs, versions, rounds, conversations")
        Container(backend, "Backend", "FastAPI (uvicorn / Lambda)", "Cases, decisions, sign-off, payment, runs, versions, rounds, settings")
        Container(agent, "Agent app", "LangGraph on OpenRouter (port 8080 / AgentCore)", "Screens each case, works it with tools, records steps, pays")
        Container(context, "Context server", "FastMCP (port 8006)", "Serves the pack's governed files with sources")
        Container(copilot, "Copilot", "LangGraph chat (port 8081)", "Answers workers, runs tools, waits for confirmations")
        Container(dashboard, "Dashboard", "React, Vite, TypeScript (port 5173)", "Queue, case, scoreboard, configuration, improvement, settings pages")
        Container(loader, "Pack loader", "Python (domains/loader.py)", "The one seam between the engine and the packs")
    }

    Rel(worker, dashboard, "Uses")
    Rel(dashboard, backend, "REST, 2 s polling", "JSON/HTTP")
    Rel(backend, db, "SQLAlchemy Core")
    Rel(backend, pack, "Seeds and reads governed files", "loader")
    Rel(agent, backend, "Tools call the operations they are named after", "JSON/HTTP, X-API-Key")
    Rel(agent, context, "Lookups carry sources", "MCP")
    Rel(agent, pack, "Instructions, versions, pack rules", "loader")
    Rel(copilot, backend, "Tools under the worker's own token", "JSON/HTTP")
    Rel(copilot, db, "Conversations, turns, steps")
    Rel(loader, pack, "Reads the active pack", "CRM_DOMAIN")
```

## Notes

- `CRM_DOMAIN` names the pack; the loader at `crm/domains/loader.py` is the one
  module that names a default pack.
- The backend also carries the Lambda-style handler (`backend.main.worker`) for
  the AWS rollout.
