# Runbook

What to do when the fleet misbehaves. Every procedure here comes from a failure the project already
met; a failure nobody has met yet belongs in the diagnostic rules before it belongs in this page.

## Service levels

| Level  | Target                                                            | Read from                                    |
| ------ | ----------------------------------------------------------------- | -------------------------------------------- |
| Page   | `/health` answers 200, `ok: true`                                 | the container healthcheck and any monitor    |
| Fleet  | ≥ 99 % of device polls succeed per day, per device                | `/api/state`: `online`, `errors`, `lastSeen` |
| Stream | a frame at every tick, a heartbeat every 15 s                     | `/api/events`, the `: heartbeat` comment     |
| Alerts | one rule that appears is announced within one poll, once per hour | the webhook or the ntfy topic                |

A level that cannot be read is not a level: the fleet metric is computed from the state the hub
already keeps, the control round trip named in the product definition is not instrumented yet.

## The failure catalogue

| Symptom                                       | First check                              | Likely cause                                    | Where to go |
| --------------------------------------------- | ---------------------------------------- | ----------------------------------------------- | ----------- |
| One card says offline, the room still plays   | the `offlineAlive` finding, then `reach` | the device's API is down, the device is not     | procedure 1 |
| A Mini answers nowhere, the group still plays | `offlineAlive`, the group's master list  | the known Mini firmware lock-up                 | procedure 2 |
| A group card splits into one card per speaker | the master: `online`, `role`, `status`   | the master stopped answering or stopped playing | procedure 3 |
| The page loads but nothing moves              | `/health`, then the browser console      | a proxy buffering the stream, a stale shell     | procedure 4 |
| Every `/api/*` answers 401                    | the token the client sends               | token rotation, or a daemon started without it  | procedure 5 |
| An alert repeats every quiet period           | `NOTIFY_QUIET_MS`, the rule id           | a fault that clears and returns, by design      | procedure 6 |

## Procedures

**1. A speaker stops answering.** Read the card's state: `online`, `errors`, `lastSeen`, and the
`reach` probe of the last silent poll. If `offlineAlive` is raised, the device accepted a TCP
connection on 8819 or 49152 while refusing its API: it is up, its software is not. Leave the card in
place, the hub keeps the last known values on purpose. Power-cycle the speaker if the room matters,
then confirm the card returns to `online` within one poll.

**2. A Mini locks up.** The known shape: after a few minutes of uptime the API refuses everywhere
(443, and the secondary ports too), the SoftAP is silent, BLE still answers, and the machine drops
out of the group. The group keeps playing if its master still lists it, which is why the page can
look healthy. Action: cut the power, leave it unplugged long enough for a real cold start, plug it
back. Do not factory-reset: the reset does not bring it back and loses the provisioning. A second
occurrence on the same unit opens a vendor support dossier with the firmware version and the
`/api/report` of the unit before the failure.

**3. A group card splits.** The card is a group only while the master answers and plays: a silent
master, or one that is not `play` or `pause`, turns its members back into their own cards. Check the
master first: `online`, its `group.role`, and whether it still lists the members. If the master is
offline, the members are read on their own, which is the honest state. If it is online but the group
is empty, re-form it from the page (`join`), then confirm the members appear as rows.

**4. The page loads but does not move.** Ask `/health` first: a 200 with `devices` and `streams`
means the hub is fine. Then the client: a stale shell served from the service worker (hard reload,
the update banner appears when a new version waits), or a reverse proxy buffering `/api/events`
(the response needs `x-accel-buffering: no`; a buffering proxy costs the fast path, the page falls
back to the poll, it does not break). A stream that stays silent for five seconds or breaks three
times falls back on its own; a page that never updates at all is a client problem, not a fleet one.

**5. A 401 on `/api/*`.** The hub accepts a bearer token, or the `x-auth-request-preferred-username`
header the forward auth deposits; a value that does not match answers 401 with a `WWW-Authenticate`
challenge. Check what the client sends, not what the environment holds: a daemon started before the
variable was set never sees it. `WIIM_HUB_TOKEN` accepts a comma-separated list, so a rotation is a
restart with both values, then a second restart with the old one removed.

**6. An alert keeps coming back.** That is the design: a rule is announced when it appears, held for
the quiet hour when it flaps, and announced again when it returns after the hold. Widen
`NOTIFY_QUIET_MS` for a slow flapper, narrow `NOTIFY_RULES` to the rules worth waking someone for,
and keep the four `alert` rules (`offline`, `abnormalReboots`, `crashCounters`, `hardwareFault`) out
of any narrowing.

## Alerts

The fourteen diagnostic rules are evaluated on every poll; an alert leaves towards
`NOTIFY_WEBHOOK` and `NOTIFY_NTFY`, both optional, one after the other, a failing channel logged
without silencing the other. `NOTIFY_MIN_SEVERITY` defaults to `warn`, which leaves the six `info`
rules out, `offlineListed` and `offlineAlive` among them: those two exist to explain a silence, not
to wake anyone.

## What this runbook does not cover

There is no on-call rota and no escalation path: one household, one maintainer. A failure that
outlives a power cycle and a restart of the container goes to the vendor support with the report the
hub can produce (`/api/report?host=<address>`), not to another page of this documentation.
