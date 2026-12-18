# Why two taps?

A fictional workout app lets people repeat yesterday's session. A designer
wants to add a confirmation step. Would a third tap defeat the shortcut?

## What the repository already knows

`README.md` explains how to build the app. `UI/Repeat.swift` implements
the shortcut. `UITests/Repeat.swift` checks that two taps start the same
workout. No design note or commit explains the tap count. The team keeps
agent instructions in `CONTRIBUTING.md`.

## The entire onboarding change

The agent adds this paragraph under the existing agent instructions in
`CONTRIBUTING.md`.

```diff
+For the repeat shortcut, compare UI/Repeat.swift with UITests/Repeat.swift.
+The test checks two taps. We don't know why two was chosen. Before
+changing the check, confirm which part of the shortcut people rely on
+and record that decision under a new feature heading in README.md.
```

## What the next reviewer can ask

“Would three taps be acceptable if the person still never has to type?”

If avoiding typing is the goal, the extra confirmation may be fine. If
starting in two taps is a commitment, the proposal changes it. Both
interpretations fit the current test.

Suppose the owner now accepts the confirmation to prevent accidental
starts. The team can add a feature note to `README.md`.

> We now allow a third tap to confirm the workout because accidental
> starts are hard to undo. Repeating yesterday's workout must still
> require no typing.

That is a new decision. The reason for the original two taps remains
unknown. Whether the confirmation reduces accidental starts is a separate
question for observation.
