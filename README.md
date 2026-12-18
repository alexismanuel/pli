# pli

*Software that remembers why.*

Six months from now, someone will ask whether a 24-hour retry window can
be cut to an hour. The code says 24. So do the tests. Did we promise a day
to customers, or did someone pick a convenient cleanup interval?

**pli helps the next person or agent answer that question from the repository.**
It starts with one Markdown file and leaves behind a short map in `AGENTS.md`
and ordinary project documentation.

## Try it

Open the project you want to work on and give your agent this prompt.

> Read https://raw.githubusercontent.com/alexismanuel/pli/main/ONBOARDING.md
> and apply it to this repository.

A local path to [ONBOARDING.md](ONBOARDING.md) works too. That file is the
whole guide. There is nothing to install.

On a new project, expect a conversation about who the software serves and
one example of what it should do. In an existing project, expect the agent
to read what's there first. Sometimes the only edit is a few lines in
`AGENTS.md`.

## Why so little?

Even a model that understands every line of code can't recover a choice
nobody recorded. Write down the trade-off while the people making it are
still in the room. Let future readers and models follow the code, contracts
and tests for the rest.

We use separate documents when readers need different levels of detail.
That also lets a reviewer see a change in intent, a change in a requirement
and a change in implementation independently. Each project chooses its own
layout because the best place for a decision is often a file people already
maintain.

## See it in practice

This repository is our example of starting from scratch. This page explains
the intent, [the spec](SPEC.md) describes the expected outcome, and
[the onboarding guide](ONBOARDING.md) implements it. Start at
[AGENTS.md](AGENTS.md) to see what the next agent gets.

Two fictional projects show how little an existing repository might need.

- [An API with a customer commitment](examples/api.md) answers the retry question.
- [A mobile app with a two-tap shortcut](examples/mobile.md) leaves a question open.

The examples illustrate the approach. [How we'd evaluate it](SPEC.md#does-it-help)
describes what would convince us to keep or drop a practice.

---

*Pli* is French for a fold. A sheet of paper remembers where it was folded.
