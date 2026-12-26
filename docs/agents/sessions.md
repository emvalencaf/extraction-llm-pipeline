# Session rules

Rules for Sessions in this repo, on top of the installed skills. This file belongs to the factory: software-forge's `prepare_repo.py` rewrites it, so change it there.

## Implementation report

Applies to `implement` and `implement-spec`. Reports are issue comments.

- Comment on each Ticket you worked on, as soon as that Ticket is finished.
- Close with a comment on the Spec: what went in, what was left out, and the PR link.
- An Item without Tickets gets a single report. The source issue above the Spec gets nothing.
- Content: what was implemented; evidence (commands or tests, with their results); decisions made; what was left out, and why. The handoff stays a separate document.
- A Ticket you started and did not finish gets a report marked **não concluído**: what was done, why it stopped, and where the work is.
- A Ticket you never started is only listed among what remains, on the Spec.
- A new attempt comments only on the Tickets it worked on. Earlier comments stay.
- Changes from the review at the end of the Session go only in the closing comment (or the single report). Leave the Ticket comments unedited.

## Spec label

When publishing a Spec (`to-spec`), apply the `spec` label, on top of the labels the skill already applies.

## Types and Rework

- Types, by label: `feature`, `enhancement`, `bug`, `refactor`, or no type. Sub-issues inherit the parent's Type. Old `enhancement` issues stay as they are.
- In triage, these four Types replace the `bug` / `enhancement` category pair of the `triage` skill.
- Rework is between Items. Every `bug` counts, with no mark. Other Types count only with the `retrabalho` label, when they revoke an earlier Item. If that origin is known, add the line `Revoga: #N` to the issue body.
- Triage proposes the Type and the mark. Apply them only after the author confirms.
