# Onboarding — from a free-form description to a validated pack

The `crm-onboard-domain` skill lands a new domain in five gated steps. The
skill changes no engine code: a domain that needs new engine behavior is an
engine change, not an onboarding.

```mermaid
flowchart TD
    d["Free-form description\n('FastFix IT Support runs a helpdesk…')"] --> e
    e["1. Extract\nentities, decision kinds,\naward rules, thresholds"] --> g
    g["2. Generate\ncrm/domains/<name>/ :\nmanifest, rules.py, policy,\ncontext, data, instructions, evals"] --> v
    v["3. Validate\n.venv/bin/python validate.py <name>\nexit 0, or named findings"] -->|findings| g
    v -->|clean| s
    s["4. Smoke\n.venv/bin/python smoke.py <name>\n3 cases on the stub model,\nno network, no key"] --> r
    r["5. Review\nthe pack goes to the user;\nthe held-out evals need\nhuman review before any\naccuracy claim"]
```

## What a pack carries

| Artifact | What the engine does with it |
| --- | --- |
| `manifest.json` | Names the pack, carries the settings (the approval limit), names the documents and the seed files |
| `rules.py` | The deterministic award arithmetic, behind the engine's contract (`work_out_award`, `needs_sign_off`) |
| `policy/wording.md`, `policy/manual.md` | The decision documents, with versioned front matter, served by section |
| `context/*.yaml` | The glossary, plans, case rules, data dictionary, reference data — with sources |
| `data/*.json` | The seeded queue, customers, contracts, workers |
| `instructions/*.md` | The case agent's and the queue's instructions — naming only the engine's tools |
| `evals/` | The workers' held-out decisions, for the scoreboard and the improver |

## The gates

- `validate.py` names a finding per broken contract rule and exits 2.
- `smoke.py` proves the pack works end to end, hermetically.
- The noun guard keeps domain nouns out of engine code, so a new pack cannot
  leak into the engine by side effect.
- The pack's own tests run in the default suite with `CRM_DOMAIN=<name>`.
