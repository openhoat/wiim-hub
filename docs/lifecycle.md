# The product lifecycle, reconstructed

This page reads WiiM Hub as a complete product development lifecycle, from the problem it answers to
the product running today. It was written after the fact: the project was not started under this
page, and the reconstruction only uses what the repository holds, the research note, the decision
records, the changelog, the tags and the release dates. Where a phase was walked without its
artefacts, the page says so rather than filling the template.

The two cycles of a product are not the same clock. The product development life cycle (PDLC) runs
once per product and decides: is this worth building, what is the scope, is it worth continuing. The
software development life cycle (SDLC) runs in a loop, one turn per increment, and executes. Here the
loop turned inside the construction phase, and it still turns today with the product in operation.

## The product

A local web page for the LinkPlay players on a home network: what each speaker is playing, what it
reports about itself, and the controls a listener needs when the vendor app is not at hand. The users
are a household operating a mixed fleet, one WiiM Pro driving a group and three Minis following it,
read from a phone, in a room, with the screen off.

The problem it answers, phrased here rather than in the project: a multiroom fleet has no common
view. Each device answers its own local API, the vendor app shows one room at a time, and a speaker
that stops answering looks identical to a speaker that is simply idle. The listener ends up walking
to the room to check.

## The cycle at a glance

```mermaid
flowchart LR
  A[Discovery<br/>feature research] --> G1{Gate 1<br/>problem evidenced}
  G1 --> B[Definition<br/>scope and decisions]
  B --> G2{Gate 2<br/>fleet to serve}
  G2 --> C[Construction<br/>SDLC loop]
  C --> G3{Gate 3<br/>deployed on four devices}
  G3 --> D[Launch<br/>public route, PWA, MCP]
  D --> G4{Gate 4<br/>daily use}
  G4 --> E[Operation<br/>alerts, presence, fixes]
  E --> G5{Gate 5<br/>value review}
  G5 --> F[Retirement<br/>not planned]
```

| Phase        | Window               | What the repository holds                          | Gate, as it was passed                         |
| ------------ | -------------------- | -------------------------------------------------- | ---------------------------------------------- |
| Discovery    | before 9 November    | `docs/feature-research.md`, the backlog board      | evidence gathered, never written as a decision |
| Definition   | 9 November           | ADRs 0001 and 0002, README, features page          | scope chosen, never written as a decision      |
| Construction | 9 to 20 November     | 51 tags, 60 documented releases, ADRs 0003 to 0005 | a deployment on the real fleet                 |
| Launch       | 20 November          | public route, PWA shell, MCP surface               | daily use, never instrumented                  |
| Operation    | 20 November, ongoing | 0.10 to 0.11.7, alerts, reach probes, Sonar sweep  | not reached yet                                |
| Retirement   | none                 | nothing                                            | not reached                                    |

## Discovery

The public history was rewritten at publication: it starts on 9 November with `v0.5.0`, and the work
that came before is not dated in git. What that work left is the research note,
`docs/feature-research.md`. It inventories the device control surface and labels every finding with
one of three evidence tiers: measured on a real player, documented in the vendor API reference, or
inferred from the firmware's behaviour. Quotations of firmware answers are kept and anonymised, so
the wording survives without the identifiers.

That note is the discovery artefact, and it is a stronger one than the usual interview log: the
"users" of this product are speaker protocols, and the evidence is what the protocols answered. It
also carries the behavioural findings that fixed the scope later, among them that a service slot
cannot address a track directly, that an external input reports no track, and that a Mini can keep a
group alive while its API refuses every request.

Gate 1 was passed in practice, on the rule that made the note possible: nothing enters the product
from the third tier without being probed first. It was never written as a decision.

## Definition

Two decision records dated 9 November carry the scope, and both are about what the product refuses
to be. [ADR 0001](/adr/0001-zero-runtime-dependencies) puts the server on Node built-ins only: no
dependency to audit, nothing to install at runtime, a small container next to the speakers.
[ADR 0002](/adr/0002-demo-mode-drives-the-end-to-end-suite) makes the demo mode the driver of the
end-to-end suite, because a public repository and a CI runner have no speaker, no LAN and no
credentials.

The product boundary followed from that: one page, one process, no database, one card per speaker.
The README and the features page state the promise, the research note holds the requirements, the
board holds the opportunity list. What the definition chose is a product, not a minimum viable one:
there was no paid pilot to win, and the first user was the author.

Absent at this gate, and named as absent: a business case, success metrics with thresholds, a written
go or no-go. For a personal product the budget is the author's time, and it was spent rather than
argued.

## Construction

The SDLC loop ran for eleven days and produced 51 tags and 60 documented releases, from `v0.5.0` on
9 November to `v0.9.35` on 20 November. Each turn of the loop ended at the same gate: `npm run
validate`, described in the development guide and run identically in CI, covering lint and format,
the Markdown, the unit suite with its coverage thresholds, the type check and the Vite build, then
the end-to-end suite on Node 22.18 and Node 24.

The definition of done behind that gate: the change is tested, the documentation follows, the
changelog entry is written, the version is bumped, the tag is pushed. Nothing is deployed by hand
that the pipeline cannot rebuild.

Three decisions from 20 November record what the interface forced once it met real use:
[ADR 0003](/adr/0003-the-page-reads-a-stream) adds the stream while keeping the poll,
[ADR 0004](/adr/0004-the-lock-screen-follows-one-card) lets the lock screen follow one card, and
[ADR 0005](/adr/0005-a-room-s-mute-goes-over-upnp) sends a room's mute over UPnP because the
LinkPlay mute on the master silences the whole group.

Gate 3 was passed on 20 November: four devices served, one Pro and three Minis, the group read from
the master and written back to it. The six steps a turn was made of are mapped, one by one, in [The
SDLC loop, step by step](#the-sdlc-loop-step-by-step).

## Launch

The launch was a deployment, not a campaign: one host, a reverse proxy with single sign-on, a version
pinned in the stack, a shell the browser can install, and a second route for the MCP client that
speaks to the same API. The public site carries the guide, the reference and the decisions.

Gate 4 was adoption, and the product measures none of it. There is no telemetry, by design, and no
account to count. The evidence is indirect and the page states it as such: the page is opened daily,
the fleet is read from it, and the increments after the launch are all corrections that only a daily
user would report, the lagging poll, the mute that spread, the volume tap that jumped, the speaker
that went silent while it was still online.

## Operation

The loop keeps turning with the product in production: 0.10 brought the event stream, 0.11 the media
session, the two scopes of mute, the offline classification, the touch fix on the volume track, and
0.11.7 the Sonar sweep the release burst had skipped.

Operation also holds what the repository does not: alerts towards a webhook or a notification
service, a presence workflow that starts and pauses the music when the phone leaves or comes back,
and the support follow-up on the Mini units that lock up after a few minutes.

The value review is not reached. There is no quarterly ritual that puts the cost of operation, the
usage and the roadmap in the same room: the author is the operator, the reviewer and the roadmap, and
nothing has forced the discipline yet.

## Retirement

Not planned, and not dated. The triggers are worth naming once, because they do not depend on
anyone's appetite: the fleet being replaced by devices that drop LinkPlay, or the vendor API
changing under the product with no workaround worth its cost. The page stops there: it reconstructs
what happened, and nothing happened.

## The SDLC loop, step by step

The loop was the same in Construction and in Operation: one turn per increment, six steps, each with
a condition to leave it. What changed is only who reads the result, a designer of the interface
during the build, a listener in a room afterwards.

```mermaid
flowchart LR
  R[Requirements<br/>a story from the research] --> D[Design<br/>an ADR when it is a decision]
  D --> I[Implementation<br/>code, unit tests, review]
  I --> V[Verification<br/>the gate, then the e2e suite]
  V --> P[Deployment<br/>a bump, a tag, an image]
  P --> O[Operation<br/>alerts and what the rooms report]
  O -->|the next increment| R
```

| Step           | What a turn looked like here                                                                                | What the repository keeps                                  |
| -------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Requirements   | a behaviour observed on a player, or a complaint from a room, written as one small change                   | the research note, the board, the changelog entry          |
| Design         | recorded only when the turn forced a choice; most increments were small enough to code straight away        | five ADRs for about sixty releases, the ratio is the point |
| Implementation | the change in `src/` or `server/`, with its unit test and its review                                        | `src/`, `server/`, `server/fixtures/`, biome and `tsc`     |
| Verification   | `npm run validate` locally and in CI, then the end-to-end suite against the demo fleet in the same run      | the development guide, `.github/workflows/ci.yml`          |
| Deployment     | version bumped in `package.json`, tag pushed, CI builds and publishes the image, the stack pins the version | the release workflow, `docker.yml`, the stack definition   |
| Operation      | the page, the alerts and the rooms report back; the next turn starts from what they said                    | `/health`, the alerts, the reach probes of 0.11.5          |

Two things the loop shows, and one it hides. It shows that the increments were small: 0.11.2, 0.11.3
and 0.11.4 all carry 20 November, and 0.11.5 and 0.11.6 both carry 21 November, a report from a room
and its release often landing the same day. It shows that the verification never moved: the same
`validate` run gated the first release and the last, which is why the density could be that high
without the quality dropping. What it hides is the design step, because it left a record only when it
was a decision, and most turns were too small to deserve one.

## Deliverable to evidence

| Deliverable                     | Where it lives                                          | State                                                    |
| ------------------------------- | ------------------------------------------------------- | -------------------------------------------------------- |
| Problem statement               | `docs/product.md`                                       | exists, written on 1 December 2026                       |
| Users and segments              | `docs/product.md`, `docs/feature-research.md`           | partial: protocol evidence, no user research             |
| Opportunity list                | `KANBAN.md`                                             | exists                                                   |
| Product definition              | `docs/product.md`, `README.md`, `docs/features.md`      | exists                                                   |
| Decision records                | `docs/adr/`, five records                               | exists                                                   |
| Success metrics with thresholds | `docs/product.md`                                       | exists, chosen on 1 December, none instrumented yet      |
| Business case                   | `docs/product.md`                                       | exists, in hours, one measured sample                    |
| Architecture                    | `docs/how-it-works.md`, the ADRs                        | partial: narrative and decisions, no C4 model            |
| Test strategy                   | `docs/guide/development.md`, ADR 0002, the suite itself | exists                                                   |
| CI and deployment pipeline      | `.github/workflows/`, the stack                         | exists                                                   |
| Runbook                         | `docs/runbook.md`                                       | exists                                                   |
| Service levels and monitoring   | `docs/runbook.md`, `/health`, the alerts                | exists, the control round trip is not instrumented       |
| Release plan                    | `CHANGELOG.md`, the tags, the release workflow          | exists                                                   |
| Retirement plan                 | `docs/product.md`: triggers only                        | partial: the plan is the first deliverable of the review |

Four rows moved on 1 December 2026, after the reconstruction: the problem statement, the success
metrics, the business case and the runbook were the gaps this page named, and they were filled as
artefacts rather than described as intentions. The metrics carry a threshold and a date; none is
instrumented, which is the state the definition records rather than hides. What remains open is
structural: the value review is written but not held, and the retirement plan waits for the review
that would trigger it.

## What the reconstruction shows

The cycle was walked in order without being declared. Discovery produced the strongest artefact of
the project, a research note with evidence tiers, and Definition produced its two scope decisions on
the day the repository was published. Construction then carried an unusual density: 60 documented
releases in three weeks, each one gated by the same `validate` run.

The thin spots were the ones a single-user product can afford: no success metrics, no business case,
no value review, no incident procedure. The first two are now written, with their thresholds and
their cost, and the runbook covers the failures the fleet has actually met. What stays open is what
no document can close on its own: the value review is held or it is not, and the gates of this
project were passed in practice long before they were written down.
