# Kanban

Board conventions follow the `task-format` rule: stable `#N` numbers, `[CATEGORY]` plus optional
`(P1|P2|P3)` in the Backlog, `[TAG]` in In Progress, and no Done column (git history is the
record). An item moved to In Progress keeps its number and gains a start timestamp.

Detailed requirements live in `docs/feature-research.md`; cards stay coarse and point there.
Fine grained work in progress goes to the gitignored `.scratch/<slug>/` directory, never here.

## Backlog

### #1 [DEVOPS] Emit the product metrics named in the definition (P2)

- [ ] Score the control round trip client-side, from the gesture to the confirmed state
- [ ] Record fleet availability per device per day from `online`, `errors` and `lastSeen`
- [ ] Expose the three numbers, not only the state they are computed from
