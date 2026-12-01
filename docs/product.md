# The product definition

The definition of the product: the problem it answers, what it is and is not, the metrics that say
whether it works, and what it costs to run. It was written on 1 December 2026, after the first
release, from what the project had already established in practice. Every figure carries its source
and the date it was read; a chosen threshold says when it was chosen.

## The problem

**A listener cannot tell what a multiroom fleet is doing without walking to each room.** The speakers
answer their own local API and nothing else: the vendor app shows one room at a time, a speaker that
stopped answering looks like a speaker that is simply idle, and a group is read from the master
while the members stay silent. The cost is measured in round trips: open the app, find the room,
look, come back.

## What the product is

One local page, one process, no database, no runtime dependency. Every speaker gets a card with what
it plays, what it reports about itself, and the controls a listener needs when the vendor app is not
at hand. A running group is one card with its members as rows, each row carrying its own room.

What it is not, on purpose:

- not a remote control for the cloud, it speaks to the LAN only;
- not a library manager, it drives what the speakers already play;
- not a multi-tenant service, one household, one page;
- not a vendor app replacement for setup and firmware updates.

## Who it is for

The household that runs the fleet: four rooms on 1 December 2026 (one Pro driving the group, three
Minis following it), read from a phone, in a room, with the screen off. The protocol evidence for
each capability lives in `feature-research.md`, tier by tier.

## Success metrics

Three numbers, with a threshold and a date. The threshold is the decision; the figure it is compared
to is the measurement.

| Metric             | What it says                                                          | Threshold                                         | Measured where                                 |
| ------------------ | --------------------------------------------------------------------- | ------------------------------------------------- | ---------------------------------------------- |
| Control round trip | a gesture on the page reaches the speaker and comes back as state     | p95 ≤ 1 s through the stream, ≤ 3.5 s on the poll | to instrument: no timing is recorded today     |
| Fleet availability | the share of device polls that succeed, per day, over the whole fleet | ≥ 99 %                                            | `/api/state`: `online`, `errors`, `lastSeen`   |
| Display freshness  | the page is at most one tick behind the hub                           | ≤ 1 frame, heartbeat every 15 s                   | `/api/events` frames and the heartbeat comment |

The first is the product's promise, the two others are what makes it hold. A fourth guard sits
beside them, alert delivery: a rule that appears is announced within one poll, and never repeated
inside the quiet hour (`NOTIFY_QUIET_MS`, one hour by default).

Read on 1 December 2026, the hub answered `/health` with `{"ok":true,"devices":4,"streams":0}`: the
fleet was covered, no client was attached, which says nothing about availability. None of the three
metrics is emitted today; the state and the stream carry what they need, the round trip needs a
client-side mark before it can be trusted.

## What it costs

Cost shown in hours, because the product has no revenue and no budget of its own. The case is a
ceiling, not a business: what the household spends must stay under what the fleet costs to babysit.

| Item        | Observed                                                                       | Note                                               |
| ----------- | ------------------------------------------------------------------------------ | -------------------------------------------------- |
| Runtime     | 42.3 MiB of memory, 0.01 % CPU, no database, no volume                         | `docker stats`, one sample on 1 December 2026      |
| Maintenance | 8 releases and 13 commits between the launch and 1 December                    | a burst, not a steady state                        |
| Support     | two Mini units replaced or reinstalled, one dossier with the vendor            | one-off hardware, not a product cost               |
| Value       | four rooms read from one page, no per-room app round trip, a group as one card | the value is the round trip that no longer happens |

The maintenance line is the one to watch: eight releases in eleven days is the cost of a product
still finding its feet, not its equilibrium. The target after stabilisation is two hours a month,
which is the number the annual review compares against.

## The value review

Once a year, on the launch anniversary (20 November), three questions and one written decision:

1. Does the fleet still get served? The three metrics against their thresholds, over the year.
2. Does the cost hold? Runtime and maintenance hours against the two-hour monthly ceiling.
3. Does the value still exist? Whether the rooms still use it, and whether the vendor app has closed
   the gap it was built for.

The decision is one of three, dated and signed: **invest** (back to Definition with a new scope),
**maintain** (the status quo, budgeted), or **retire** (the retirement plan, with its triggers). Until
the review is held, the product stays in Operation by default, which is a decision too.

## Retirement triggers

Named once, because they do not depend on anyone's appetite: the fleet is replaced by devices that
drop LinkPlay, or the vendor API changes under the product with no workaround worth its cost. The
retirement plan itself is not written; it is the first deliverable of the review that decides to
retire.
