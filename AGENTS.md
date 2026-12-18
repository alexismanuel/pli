# Working on pli

## Where to look

- [README.md](README.md) explains who pli is for and why we keep it small.
- [SPEC.md](SPEC.md) defines what an adoption must achieve and how to review it.
- [ONBOARDING.md](ONBOARDING.md) is the entire deliverable. Read it as instructions for the adopting agent. Apply it here only when asked to onboard this repo.
- [The API](examples/api.md) and [mobile](examples/mobile.md) examples are fictional walkthroughs of existing projects.

## Making changes

Keep the guide usable in isolation. An adopting agent may have only that
file and the target repository. Keep examples synthetic and free of private
project details.

When a change affects what we promise, show the old and new expectation
and record why the choice changed. Keep edits to intent, expectations and
instructions separately reviewable. Leave unaffected files alone.

For guide changes, walk through the relevant [review cases](SPEC.md#review-cases)
using only the guide as input. Check relative links and any paths in the map
that changed. Report what you checked and what remains untested.
