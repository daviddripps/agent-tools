---
paths:
  - '{app,apps,lib,packages,src}/**/*.{js,jsx,ts,tsx}'
---

# Commenting Javascript/Typescript Code

Keep the reason, cut the words. This codebase comments the why — the constraint, the failure a
guard exists for, the reason for a non-obvious choice — and that is worth keeping. The failure mode
here is length, not presence: comments that restate the code, replay the change's history, or argue
the case to a future reviewer. Comments should be as short as necessary, but no shorter. There is
no line limit; length has to be earned by the reason it carries. A genuinely subtle invariant or a
hard-won ordering constraint can be worth a paragraph. A try/catch around a read usually is not.

Brevity is not licence to drop the reason: an uncommented non-obvious guard is worse than an
over-explained one. Cut words, not _why_. Long-form rationale belongs in the commit message, the
PR body, or `docs/` — all searchable, none re-read on every visit to the file.

The same standard governs prose you write into a `README` or `docs/` page: describe what happens,
in order, in plain declaratives. Cut the connective editorializing that argues the doc's own
structure: "this is the layer that actually guarantees freshness", "which is why step 2 exists",
"it is a starting point, not the version you end up on". A reader who just read step 2 does not
need step 3 to justify it.

## Do not:

- **Narrate history or review.** Examples: "This used to 500", "the readback used to escape",
  "review asked for…". The old behaviour is in git log and the PR thread. Comment the code as it is
  _now_.
- **Enumerate every failure mode you considered.** Name the one that motivated the line; drop the
  rest.
- **Pre-argue with a reviewer or bot.** If a choice is contested, answer it in the PR thread, not
  in a comment. Every future reader has to scroll past your comments so there's a high cose.
  - One exception: a decision a review bot has flagged more than once earns a one-line note with a
    link to the authority that settles it — that comment prevents the next re-litigation.
- **Justify the choice over its alternatives.** Examples: why unpinned, why this ordering, why not
  the other approach. That is decision rationale aimed at a reviewer, and it belongs in the PR
  body. A comment carries what a reader needs in order to not break the code, not what convinced
  you to write it. A constraint that still binds ("must run after the chown or writes EACCES")
  stays, but a defence of a settled decision goes.
- **Document what isn't there.** Examples: "No build-time marketplace adds needed", "there is
  deliberately no version pin". A comment about an absence describes a non-event. Delete it.

## Contrasting Examples

```bash
# Too long — the pin debate and the layer-ordering argument are PR-body material.
#
# Install Claude Code natively. Unpinned: the build-time version only has to run once,
# because `claude update` in postCreateCommand is what makes a container current — a pin
# would be manual maintenance buying no freshness. Sits below the toolchains (a rebuild
# there refreshes it too) and above the COPYs (a .zshrc edit shouldn't re-download it).

# Right.
#
# Install Claude Code natively.
```

```ts
// Too long — six lines to justify one try/catch.
//
// Everything from the publish commit onward is best-effort, and these two
// reads are no exception: the status is already terminal, so letting a
// transient DB error escape would 500 an interactive publish (and report
// `publishFailed` from the sweep) for a post that IS published, with no way
// to retry — a second attempt can't re-enter this finalizer.

// Right — the constraint, once.
//
// Best-effort tail: the status is already terminal, so a thrown read would
// permanently 500 an already-published post.
```
