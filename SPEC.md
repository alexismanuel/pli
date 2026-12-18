# What a successful adoption looks like

Give an agent the [guide](ONBOARDING.md) and a target repository. Then take
the guide and the conversation away. A new collaborator starting from the
project's own instructions should be able to answer three questions.

1. What outcome are we protecting, and why was this choice made?
2. Which example or contract would show that a proposed change breaks it?
3. Where can I check what the software actually does?

An answer can be unknown. A collaborator should be able to tell which part
is missing without mistaking a plausible explanation for a decision.

## Review cases

| Starting point | What a reviewer should find after onboarding |
| --- | --- |
| Empty repository with a confirmed goal and one example | The goal, the example and a short local map. No empty sections, invented implementation or tooling. |
| Empty repository with no stated goal | A focused question about the intended user and outcome. No invented product brief. |
| [API with a documented decision](examples/api.md) | The existing command in the agent instructions survives. A reviewer can find the reason for 24 hours and explain why a one-hour cutoff breaks the contract. |
| [Mobile app with only a test](examples/mobile.md) | The two-tap check is discoverable. Its historical motive stays unknown. A new decision can be recorded without rewriting history. |
| Existing map with one stale path | The entry points to the current source. Unrelated instructions and the project layout stay intact. |
| A second pass with nothing new | No duplicate guidance or cosmetic churn. The project still works without access to pli. |

## Reviewing a later change

Try shortening the API window to one hour in both code and tests. A reviewer
should still be able to point to the 24-hour commitment, name a request that
would break and ask who accepted the change. A passing suite alone cannot
answer that question.

## Does it help?

This is an open question. Compare the same task in fresh sessions with the
same model, tools and time budget. Give one session the original repository,
another the smallest pli edit, and a third a direct improvement to the
existing docs or tests. Keep the review questions out of the inputs.

Include a decision with a documented reason and one with no known reason.
Have someone who doesn't know which version produced each answer check for
broken commitments and invented explanations. Count review time and the
cost of keeping the record current. Repeat as models improve. Drop practices
that add work without improving the result.
