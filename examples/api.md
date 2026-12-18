# Can we shorten the retry window?

In this fictional orders API, a developer wants to keep retry keys for
one hour to cut storage costs. The service currently keeps them for 24.

## What the repository already knows

- `AGENTS.md` says to run `make check` before submitting changes.
- `decisions/07-retries.md` records why the team rejected one hour. Shops
  queue orders offline overnight and replay them when they reconnect.
- `openapi.yaml` promises that retrying an identical order with the same
  key within 24 hours returns the original order.
- `orders/retry.go` handles retries. `orders/retry_test.go` retries after
  five minutes and checks that the order ID stays the same.

## The entire onboarding change

The agent edits only `AGENTS.md`.

```diff
 Run `make check` before submitting changes.
+
+## Order retries
+
+Read decisions/07-retries.md for the customer workflow and openapi.yaml
+for the guarantee. Check orders/retry.go and orders/retry_test.go together.
+If the guarantee changes, record the accepted trade-off in decisions/
+and call out the old and new windows in review.
```

## What the next reviewer can say

An order sent at 18:00 with a lost response could be retried at 08:00
the next morning. That's 14 hours later. The same key must return the
original order ID. With a one-hour cutoff the shop risks placing a second
order, even though the five-minute test still passes.

The reviewer can suggest adding the overnight case. Onboarding itself
leaves the test, implementation and contract untouched.
