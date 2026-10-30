# Deployment — devcontainer, local emulator, AWS rollout

ADR 0008 owns the rule: every AWS target runs against a local emulator in
development, and the rollout points the same variables at real AWS.

## Development (devcontainer)

```mermaid
flowchart LR
    subgraph devcontainer["Devcontainer (crm/.devcontainer)"]
        py["Python 3.12 venv (uv)"]
        node["Node 22"]
        b1["backend :8000"]
        a1["agent :8080"]
        c1["copilot :8081"]
        ctx["context server :8006"]
        d1["dashboard :5173"]
        au["auth service :8004 (dev JWTs + JWKS)"]
        sqlite[("crm.db (SQLite)")]
    end
    worker["Developer"] --> d1
    d1 --> b1
    b1 --> sqlite
    a1 --> b1
    c1 --> b1
    a1 --> ctx
```

- `npm run dev` starts backend, agent, auth, and dashboard; `npm run seed`
  rebuilds `crm.db` from the active pack.
- Tests, the smoke run, and the e2e use a stub model and stand-in servers:
  no network, no model key.

## The local emulator (wiring tests)

```mermaid
flowchart LR
    subgraph docker["Docker"]
        floci["floci emulator :4566"]
    end
    subgraph app["crm engine"]
        b2["backend (Mangum handler)"]
        a2["agent runtime entry"]
    end
    b2 --> floci
    a2 --> floci
```

- `docker compose -f crm/deploy/compose.yaml up -d` starts floci.
- The engine's tests cover the wiring with stand-ins; floci's runtime data
  plane is canned, so behavior stays with the human tests.

## AWS rollout (`crm-aws-rollout` skill)

```mermaid
flowchart LR
    subgraph aws["AWS account"]
        lam["Lambda: crm-app (backend.main.worker)"]
        acr["AgentCore runtimes: agent + copilot"]
        gw["AgentCore gateway: the tools"]
        mem["AgentCore memory"]
        rds[("Postgres")]
        cw["CloudWatch logs"]
    end
    or2["OpenRouter"] --> acr
    auth2["Auth service / Cognito"] --> lam
    lam --> rds
    acr --> lam
    acr --> gw
    acr --> mem
```

Variables (the same names in both worlds, per ADR 0008):
`CRM_AGENT_RUNTIME`, `CRM_COPILOT_RUNTIME`, `CRM_GATEWAY_URL`,
`CRM_MEMORY_ID`, `DATABASE_URL`, `CRM_AGENT_KEY`, `AUTH_URL`,
`VITE_AUTH_URL`. The skill's up path deploys in order and stops on the
first failed step; the down path deletes in reverse and prints the manual
remainder (the database and the log groups).
