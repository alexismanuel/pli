# Apply pli to this repository

Help the next person or agent recover why a consequential decision was
made without searching old conversations. Work in the target repository.
This guide is self-contained. Leave the project usable without it.

## Find the starting point

Read the local agent instructions and README first, if present. Follow the
project's own conventions. Check whether the existing map still leads to
the right places. Repair stale references in place. Look for a behavior where two
reasonable choices would lead to different outcomes. Prefer one the user
has brought up.

Trace that behavior as far as the evidence allows. What is someone trying
to achieve? What did they choose and why? What would count as a mistake?
Where is the behavior implemented, and what has actually been checked?

Use these questions to guide your reading. Skip anything that adds no
useful information to the project.

### Starting from scratch

If the goal is missing, ask who the software should help and what should
become easier for them. Get one concrete example of success. If two
interpretations matter, give the owner a
concrete case where they differ and ask which outcome they want. Continue
with what you know. Leave unresolved choices open.

Our default is a short `README.md` with the purpose and the first important
choice in the owner's words. Give the first checkable example its own
heading. Move examples into `SPEC.md` when someone would benefit from
reviewing the details separately. Add files only when there's something
to put in them.

### Joining an existing project

Follow the trail through product notes, contracts, decisions, code, tests
and Git history as needed. Find the sources people already maintain. Keep
their names and locations. If a contract already explains the rule, point
to it. If two sources disagree, show the conflict and ask for a decision
when it affects the work.

A test can tell you what it checks. Code can tell you how a rule works.
Neither establishes why someone chose it. If the reason is missing, say
so when it matters. Label a possible explanation as a hypothesis. A choice
made today settles what to do next, even if the original motive stays unknown.

## Make the smallest useful edit

Put durable knowledge where a human would look for it. A sentence beside
the relevant rule can be enough.

> We keep drafts on this device because field staff need to resume work
> offline. Closing and reopening the app in airplane mode must restore the
> last saved draft.

Use the project's own facts. Preserve a rejected alternative when it explains
a real trade-off. Keep the intended outcome, the checkable requirement and
the implementation distinguishable in a Git diff. Do not change product
behavior or rewrite tests during onboarding.

Add or update a short map in the project's `AGENTS.md`, or its established
equivalent. Preserve existing instructions and their scope. Point to a few
actual sources by responsibility. Tell future contributors where to preserve
the reason for a change and how to flag a changed requirement for review.
For example, in a project that already has these files, you might add this.

```markdown
## Working on drafts

- Read README.md for the offline workflow and docs/drafts.md for recovery rules.
- Check the storage implementation in src/drafts/ against tests/recovery/.
- When a recovery rule changes, record the reason beside the rule. Show
  the old and new expectation in review, even if all the tests pass.
```

Adapt the map to the whole project's main areas without cataloguing every
file. Keep the reasoning beside the decision. Update the map when the way
to find something changes. Skip edits where the existing guidance suffices.

## Check the handoff

Set this guide aside. Start at the local instructions and follow the paths
you wrote. Can you find one decision, its reason or the gap, and a case that
would expose a wrong interpretation? For a new project, use the first
confirmed example if one exists.

Review the diff for unsupported claims, duplicate prose and unrelated edits.
Leave no dependency on pli, no required layout and no new tooling. Tell the
user what changed, what you verified and which consequential questions
remain open. If nothing needed changing, say why.
