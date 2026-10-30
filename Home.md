# crm — a CRM engine with domain packs

The engine at [`crm/`](https://github.com/ArtemKoval/lab/tree/main/crm) runs a
backoffice: AI case workers read each case, decide it against the domain's
policy documents, and pay the awards a human signs off. One domain pack —
`crm/domains/insurance/` (a fictional travel insurer) — is onboarded; the
`crm-onboard-domain` skill lands new domains from a free-form description.

## Diagrams

- [C4 context](C4-context) — the engine, its people, and the outside systems
- [C4 containers](C4-containers) — backend, agent, context, dashboard, copilot, packs
- [C4 components](C4-components) — the backend and the agent harness, inside
- [Deployment](Deployment) — the devcontainer, the local emulator, and the AWS rollout
- [Case flow](Case-flow) — from queue to paid award, with sign-off and send-back
- [Onboarding](Onboarding) — from a free-form description to a validated pack

## Documents in the repository

- Behavior specs: `openspec/specs/crm-*` (nine capabilities)
- Decisions: `adr/0007-crm-engine-with-domain-packs.md`, `adr/0008-local-emulator-first-aws-targets.md`
- Product docs: `crm/docs/` (BRIEF, HARNESS, PROCESS, TECH_STACK, STATUS)
- Handover: [issue 59](https://github.com/ArtemKoval/lab/issues/59)
