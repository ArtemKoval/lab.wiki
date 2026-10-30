# Screenshots — a visual overview of the product

Full-page shots of every flow, captured by the e2e visual tour
(`crm/e2e/tour.spec.ts`) against the insurance pack's seeded queue with the
sign-in stand-ins. No model key is needed: the stand-ins replay what the
agents do.

## The worker's day

![The cases queue with its dispatch panel](images/queue.png)

**The cases queue** — every case with its standing, the dispatch panel, and
the run panel. A worker starts here.

![A case with the agent's work on it](images/case-with-agent-work.png)

**A case with the agent's work** — the story and documents, the agent's steps,
its decision with the reason and the section it relied on, and the contract
panels beside it.

![A case declined by the agent](images/case-declined.png)

**A declined case** — the refusal with its section reference, shown where a
payout would be.

## The team's tools

![The scoreboard with a finished evaluation](images/scoreboard.png)

**The scoreboard** — decision accuracy, cost of mistakes, cost and time per
case, for every evaluation the team has run.

![The configuration versions](images/configuration.png)

**Configuration** — the case agent's instructions, model, and reasoning
effort in versions, with the diff to the one before.

![The improvement rounds](images/improvement.png)

**Improvement** — the improver's rounds: proposals waiting for a lead, the
verdict on the held-out runs, and the scores of every version tried.

![The settings](images/settings.png)

**Settings** — the approval limit, objectives, noise and tolerance, the
round spending limit, and the agents at once. A lead can change them; other
workers see why they can't.

## The copilot

![The copilot sidebar beside the queue](images/copilot-sidebar.png)

**The copilot sidebar** — a worker's chat beside every page, with its own
tools under the worker's own token.

## Regenerating

The shots regenerate on every run of the tour:

```bash
cd crm && CRM_TOUR=1 npx playwright test tour --project=dashboard --headed
```

`02-case-held-for-sign-off` is captured by the send-back spec's run in the
default suite (the tour's held case is decided by the lead, so its shot
comes from the same flow).
