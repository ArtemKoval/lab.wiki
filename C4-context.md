# C4 context — the crm engine

The engine as one box, its people, and the systems it depends on.

```mermaid
C4Context
    title crm engine — system context

    Person(worker, "Case worker", "Reviews and signs off what the agent decided")
    Person(lead, "Support lead", "Senior worker: signs off large awards, starts improvement rounds")
    Person(admin, "Platform admin", "Changes settings, approves versions and recipes")

    System(crm, "CRM engine", "Works a backoffice queue of cases with AI case workers, on the active domain pack")

    System_Ext(openrouter, "OpenRouter", "Serves the models the agents run on")
    System_Ext(auth, "Auth service", "Signs workers in; issues JWTs and serves JWKS (local dev service, Cognito at rollout)")
    System_Ext(aws, "AWS (or the local emulator)", "Lambda-style backend, agent runtime, gateway, memory (ADR 0008)")
    System_Ext(judge, "Judge model", "Grades the agent's explanations against the workers' decisions")

    Rel(worker, crm, "Works the queue in the dashboard")
    Rel(lead, crm, "Signs off, starts rounds")
    Rel(admin, crm, "Runs the improver, changes settings")
    Rel(crm, openrouter, "Runs the case agents, the screener, the judge, the improver", "HTTPS / OpenAI-compatible")
    Rel(crm, auth, "Verifies worker sign-ins", "JWKS")
    Rel(crm, aws, "Serves the backend and the agent at rollout", "Lambda / AgentCore")
    Rel(crm, judge, "Grades explanations during evaluations", "HTTPS")
```

## Notes

- In development the tests, the smoke run, and the e2e never reach OpenRouter,
  the auth service, or AWS: a stub model, a local auth service, and stand-in
  servers stand in.
- The judge rides OpenRouter too; `JUDGE_URL` names its address.
