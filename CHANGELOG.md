# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Releases are cut from `package.json`: the version in that file names the section below, and a
`v*` tag on the commit that bumps it publishes the image.

## [Unreleased]

## [0.11.7] - 2026-11-29

### Changed

- The stream reader, the write queue and the reach probe read clearer without changing what they
  do: the body pump is its own function, the write label no longer nests a ternary, and the two
  secondary ports are probed at the same time. Nothing a reader sees moves.
- The Sonar gate is green again. It had turned red on the first analysis of the 0.9.35 to 0.11.6
  burst, which no scan had covered: the sixteen findings were all in that never-scanned code.

### Fixed

- `npm run validate` no longer fails on `.opencode/`, the local agent state an editor writes into
  a checkout. Git already ignored it, Prettier read it.

## [0.11.6] - 2026-11-21

### Fixed

- A tap beside the thumb in the volume pop-in wrote the level it landed on instead of stepping by
  one, on a phone. Android keeps its own range behaviour, the thumb jumping to the contact point,
  even when the pointerdown is cancelled: that jump reached the write path before the tap was read,
  and a tap near the end of the track could send a large jump to the speaker. The painted track
  carries the gesture now, and the native input is inert to the pointer, keeping its keyboard and
  its announced range.

## [0.11.5] - 2026-11-21

### Added

- An offline speaker no longer reads as gone when only its control API died. The hub keeps two
  ports the firmware leaves open probed while the device is silent (8819 and 49152, both measured
  still accepting a connection on a WiiM Mini whose 443 refused every one), and reads the slave
  list of the speaker that drives the group. The card now says the control API is silent, that the
  speaker is still powered and on the network, and which master still lists it, instead of the bare
  offline line.

## [0.11.4] - 2026-11-20

### Fixed

- The lock screen player still did not appear on Android, even with the track clear of the silence
  line: Chrome discards a sound it reads as too short to be playback, and the inaudible track lasted
  two seconds. Measured on a phone, with a probe served from the hub's own origin: a thirty second
  file showed the player, whether served over the network or handed over as a blob, a two second
  loop showed nothing, and the media session, the sample rate and the `loop` attribute changed
  nothing. The track now lasts thirty seconds at the same level and the same forty hertz.

## [0.11.3] - 2026-11-20

### Fixed

- The lock screen player still did not appear on Android: the inaudible track sat at about -72
  dBFS, just under the line Chrome draws for silence (`kSilenceThresholdDBFS`, -72.24719896 dBFS in
  `services/audio/output_stream.cc`), so the tab was still reported silent and no notification was
  built. The track is now forty hertz at about -53 dBFS, a frequency no phone speaker renders,
  nineteen decibels clear of that line.

## [0.11.2] - 2026-11-20

### Fixed

- The lock screen player never appeared on Android, whatever the page published: Chrome builds it
  for a tab that plays audio, and the hub played none, since the music leaves by the speakers. The
  page now loops an inaudible track (a 200 Hz sine at about -72 dBFS, at volume 0.4) while the
  published card plays, paused otherwise, which is what makes the tab a player. A browser that has
  not seen a gesture starts it on the first pointer down.

## [0.11.1] - 2026-11-20

### Fixed

- Muting the room that drives a group silenced every room: the LinkPlay mute of a group master
  propagates to its members, and the row's button used it. A room's mute now goes over UPnP
  `RenderingControl.SetMute`, which silences that speaker alone, while the group keeps a mute of its
  own on the player above the list, named after the group and read from every online speaker of the
  group rather than from the master's own state. Both scopes are measured and documented
  (ADR 0005).

### Added

- The HTTP reference documents `POST /api/group`: the intents it accepts, the fields they take and
  the shape of the answer, beside the mute intent that silences one speaker. The hosts route also
  keeps a heading of its own instead of sitting under the report.

## [0.11.0] - 2026-11-20

### Added

- The card the page plays is published to the lock screen of a phone: the track, the artist, the
  cover and the card's name, with play, pause, previous, next, stop and the three seeks reaching the
  fleet through the same writes as the buttons of the page. One card is published, the first in the
  page's order that plays, otherwise the first that carries a track, so a paused stream stays
  resumable and a title that empties between two tracks does not blink the player away. A browser
  without the Media Session API keeps the page it had.

## [0.10.0] - 2026-11-20

### Added

- The page reads the fleet from `/api/events`, a `text/event-stream` that carries one frame per hub
  tick, so a volume changed on another phone or a speaker that drops out is drawn as it happens
  instead of at the next three-second poll. The poll stays: it is the documented contract, it runs
  every thirty seconds behind a live stream as a backstop, and the page falls back to its three
  seconds by itself when the route is not served, when no frame arrives within five seconds, or when
  the connection breaks three times in a row, which is what a buffering reverse proxy looks like.
  Nothing to configure, and the MCP client keeps reading `/api/state`.

### Fixed

- A reader that cannot take a frame right away skips it instead of losing its stream: backpressure
  now costs one frame, where it used to end the response on the first body larger than the socket
  buffer.

## [0.9.35] - 2026-11-20

### Changed

- The level of a row now opens a pop-in with a track wide enough for a thumb: a drag lands on the
  next multiple of five, a tap on either side of the thumb moves one step, and a tap on the thumb
  itself moves nothing. The keyboard carries both steps (arrows one, Page Up and Page Down a crank,
  Home and End the bounds), the readout follows the gesture before the write leaves, and past the
  loud level nothing is written until the reader confirms. The row keeps the level it shows; the
  inline track is no longer a control of its own. Groups keep their fan-out: a gesture paints every
  row from the levels it started from, and a muted speaker stays out of it.

## [0.9.34] - 2026-11-16

### Changed

- The sleep timer, the output route, the stream URL and the presets left the player of the group
  card. Each one acts on a single speaker, so they now sit in that speaker's own sheet, beside its
  volume, equalizer, source and settings, the master included, where the vendor app keeps them. A
  card of a speaker that drives no group keeps them under its player, since that card is the
  speaker. The output menu of a sheet is announced as "Output: Optical" rather than "Optical", which
  tells it apart from a source of the same name.

## [0.9.33] - 2026-11-16

### Fixed

- The playing card no longer stretches the page sideways on a phone. The card grid had no column
  below the two-column breakpoint, so the implicit column took the width of the track title, which
  never wraps: on a 360 pixel screen the cards were drawn 743 pixels wide, the page scrolled
  horizontally and the controls were cut off at the right edge. The grid now declares that single
  column, and a browser test holds a long title inside the screen, in both views and both languages.

## [0.9.32] - 2026-11-16

### Changed

- The maximum volume of a speaker is described as the setting it is, not as a slider ceiling, in
  the speaker's sheet.
- The demo fleet carries a member whose reported maximum volume sits below its own level: that is
  the shape that pinned a row to the right of a short slider in 0.9.31, and a browser test now
  holds the full scale and a write above the setting.

## [0.9.31] - 2026-11-16

### Fixed

- A level is no longer capped by the `max_volume` a speaker reports. That field is a setting the
  vendor app exposes, not a hardware stop: measured, a Mini reporting 40 sat at 54, so the group card
  drew its row with the thumb pinned to the right of a slider that stopped at 40, and the hub refused
  a group gesture above it. Every slider, every group write and every single-room write now stays on
  the protocol's 0-100 scale. The setting itself is unchanged: it is still shown and written in the
  speaker's sheet.

## [0.9.30] - 2026-11-16

### Changed

- A muted room leaves the group volume. It no longer carries the anchor (a silenced speaker has no
  audible level to scale the others against) and it receives no volume write, so unmuting it brings
  back the level the reader left it at. Its row greys the slider and keeps the mute button as the
  only control. The master keeps its own write and, when it is muted, the gesture follows the
  loudest member that is not.

## [0.9.29] - 2026-11-14

### Changed

- The live group volume drains its burst through a step rather than a loop: the writes stay
  sequential, one in flight, and the scanner no longer reads the wait between two as a blocking
  loop. The behaviour is unchanged, which is what the drag test pins.

## [0.9.28] - 2026-11-14

### Changed

- A group volume turns on the loudest room, not on the master. The slider carries the level of the
  loudest speaker the hub still reads, so a group kept at 40 in one room and 60 in another follows
  the room at 60; every speaker is scaled from that anchor, and a speaker the fleet cannot read never
  carries the gesture. A level is refused above the anchor's ceiling, not above the master's.
- The gesture runs live. The page paints every row from the anchor as the thumb moves and sends the
  level while it moves, one write in flight and a short beat between two, instead of writing once on
  release: the rooms follow the hand. Only the release reads the fleet back, so a poll can no longer
  replace the projection with a level the speakers answered a moment earlier. Above the confirmation
  threshold nothing is sent until the reader agrees.
- The group card no longer explains its fan-out under the slider. The rows carry the result, and the
  guide describes the gesture.
- What the speaker saved is reached through a Favorites sheet, and named so: the trigger, the sheet
  title and the copy speak of favorites, and the icon is a heart rather than a shelf. The sheet
  offers every favorite the speaker holds, whatever the service it names, so a radio and a service
  list sit side by side; nothing on the page claims a playlist anymore.
- The source picker belongs to the speaker, not to the card that plays. It moved into the settings of
  each speaker, where a group member reaches it from its row and a solo player from its card: a group
  is a stream, not an input, and only the speaker itself has one to switch.

### Fixed

- A speaker that follows a group louder than its master is no longer dragged down to the master's
  level when the group moves.
- A cast no longer leaves the source row with nothing lit. A cast and the streaming services play
  through the network input, which is what the picker would switch back to, so the row shows it
  active instead of looking like a control that lost the player's state.

## [0.9.27] - 2026-11-14

### Changed

- The group volume carries every speaker along in proportion to the one that drives it. The slider
  still writes the driver's level and a `multiroom:SlaveVolume` per member, but each member's level
  is now scaled from the driver's: two rooms at 40 and 20 stay 2:1 wherever the group goes, so a
  gesture of the whole group no longer flattens it to one level. A scaled level is clamped at the
  member's own ceiling, and a gesture with nothing to scale against (a driver at zero, a member the
  fleet has not read yet) lands as asked.
- A running group no longer draws a sound card under its player. Its speakers are rows, and each row
  opens the sheet of that room, which already carries its equalizer and its settings: the master's
  curve therefore sat twice on the same page, one gesture apart. A speaker that drives no group
  keeps the sound card under its player, where it is the only way in.

### Docs

- The captures come from the demo again: the group with its rows and the speaker sheet in place of
  the former card-wide sound card, and one diagnostic card open beside the folded ones.

## [0.9.26] - 2026-11-14

### Added

- The speakers of a group fold away, as a diagnostic card does: the header keeps the count and one
  chevron. Expanded is the default, and the fold is a preference of the browser kept on the master's
  address, so a reload finds the list as the reader left it.
- The volume readout follows the thumb. The number beside a slider comes from the drag itself, not
  from the last level the device reported: dragging still writes once, on release, and the write
  lands with the next poll, which is what made the number look like it answered on release.

### Changed

- The row of the speaker that drives a group is the row of any other speaker: same slider, same
  mute, same settings sheet. The card header no longer carries the settings of a group's speaker.
  Measured, the master's own mute reaches the whole group, and the group's level and mute stay on
  the player above the list.
- The sheet opened from the master's row stops at its equalizer and its settings: the master cannot
  be removed from the group it drives, dissolving the group is the group panel's gesture.

## [0.9.25] - 2026-11-13

### Fixed

- A running group no longer splits into two cards while a speaker of the fleet is offline. The poll
  loop applied each answer as it arrived and ran the group pass only once the slowest speaker had
  timed out, so a page served in between read a master patched as a speaker that drives no group
  next to a member that names it as its master: measured at one read in five, and for most of the
  tick on a fleet that holds an offline speaker. The answers are now collected, applied together and
  followed by the pass in a single synchronous step (`server/tick.ts`), so a reader sees the fleet as
  of the end of the previous pass or of the one that just completed, never half of a tick.

## [0.9.24] - 2026-11-13

### Fixed

- An open window is told when a new release is deployed. The banner and the reload existed, but the
  browser looks for a new service worker by comparing the script it already has with the one served,
  byte for byte, and `public/sw.js` was the same file at every release: the check answered "same
  script", so the banner could never appear. The build now stamps the release into the worker's
  cache name, which also drops the previous shell when the new worker activates.

## [0.9.23] - 2026-11-13

### Added

- A running group's card lists the speaker that drives it as a row, like the speakers that follow
  it, so one room can be settled without moving the group. Its slider is a plain device write:
  measured, `setPlayerCmd:vol` sent to the master moves the master alone, while the group slider
  above it fans the level out to every speaker. The row carries no mute button, because the master's
  own mute reaches the whole group.

## [0.9.22] - 2026-11-13

### Fixed

- A member no longer drops out of its group card and comes back a few seconds later. The master's
  slave list answers empty for a single poll now and then while it streams (measured: seven gaps in
  two minutes), which dissolved the group for one tick. The fleet pass now prefers the master the
  member names in its own `getStatusEx` (`master_ip`, steady on every one of those polls) and holds
  the last real slave list for twelve seconds, so a silent poll reuses what the master said rather
  than inventing a membership. The role, the name and the members always come from a real answer,
  timestamped; a group that really ends is still dropped as soon as the device stops reporting it.
- The demo runs the same pass without the hold: a fixture gesture shows on the next frame.

### Changed

- The test suite names its cases with `test` rather than `it`. Nothing else changes: same runner,
  same files, same count.

## [0.9.21] - 2026-11-10

### Added

- The hub drives a multiroom group instead of only reading one: `POST /api/group` takes a volume
  level, a mute flag, and the four membership gestures (join, leave, kick, dissolve). A group
  volume is a fan-out, because the firmware has none: the master takes `setPlayerCmd:vol` and each
  member a `multiroom:SlaveVolume`, in one queue family per speaker, so a drag leaves one pending
  value per speaker instead of one per step. A group mute is a single write on the master, which
  was measured to reach the members. Both paths follow the measurements written down in the
  feature research, section 5.8.1, not the vendor documentation.
- A membership change waits for the fleet before it answers: the joining speaker registers first
  and the master publishes its list afterwards, so the route reads the devices back until the
  group moves and the page never shows the group the reader just left. A join is refused rather
  than sent where the fleet proves it wrong: the speaker already follows a group the hub can see,
  it already drives one, the chosen master is offline or published no uuid, or the speaker is a
  member of that group already.
- A speaker that follows nothing offers the speakers it can join, through a dialog that names the
  master and the gesture; the sheet of a member takes that speaker out of the group with the
  master's kick; the panel of the group card dissolves the group, or leaves it when the panel
  belongs to a member. The mute button of a member row is named after that speaker, since one card
  now carries two of them.

### Fixed

- The model a card shows is the name the speaker publishes, not the build name its firmware
  answered. `getStatusEx` carries no `model` field on the units measured, only a `project` string,
  so a WiiM Mini was drawn as "Muzo Mini" while its own description calls it "WiiM Mini Receiver".
  The public name is now read on the UPnP description the hub already fetches, trimmed of the DLNA
  role, cached for six hours and keyed by firmware; the project string answers only for a build
  that publishes no description, and a failed read is retried ten minutes later rather than kept
  for the day.

### Changed

- The demo answers `/api/group` with the same planner the hub runs, then applies the plan to its
  simulated fleet, so it cannot accept a gesture the real route would refuse. It also reseeds the
  three speakers on `POST /api/demo/reset`, a fixture control the end to end suite now calls before
  every test, since a write can decide what the next one reads.
- The multiroom section of the device guide covers the two driving gestures and the three
  membership ones with the measurement behind each, and the research notes carry the write
  surface command by command, alongside the roadmap position of the release.

## [0.9.20] - 2026-11-10

### Changed

- A running group is drawn as one card, the way the vendor app shows it: the group's name heads the
  card, the speaker that drives it sits under it, and the speakers that follow are rows of the same
  card, each with its own volume and a button that opens that speaker's equalizer and settings. A
  saved group, or a group whose master stopped answering, leaves the speakers on their own cards,
  and a member that plays something of its own keeps its card. The diagnostic view still draws one
  card per speaker. The layout follows the cards, so a folded member loses its pinned rank until it
  is drawn again.
- The demo serves three simulated speakers: Living Room drives a running group, Hallway renders it
  as a member that answers nothing about its own playback, and Bedroom stays offline with a saved
  group. The end to end suite drives that shape instead of patching a state answer.

## [0.9.19] - 2026-11-10

### Changed

- A group plays once: the card of the speaker that drives it keeps the cover and the track, and a
  member card draws no player at all, naming the speaker it follows instead. Repeating the mirror on
  every card showed the same cover once per speaker, so a three-speaker group drew three copies of
  it; the member keeps its own volume, its group chip and its diagnostics.

## [0.9.18] - 2026-11-10

### Changed

- Saved presets leave the player card for a Browse sheet, opened from the controls row: cover,
  name, slot number and the service the slot was saved from, and one tap sends the slot. The card
  keeps only what is playing now, since a list of favourites competes with the track on a phone.
  The player resolves a service slot itself, so a YouTube Music playlist still starts with no
  account held by the hub, and a speaker that saved nothing shows no trigger at all.

## [0.9.17] - 2026-11-10

### Added

- Saved presets are shown as a cover grid instead of a line of text: the cover the service
  gave, the name, the slot number, and the service the slot was saved from, printed as the
  firmware spells it. A slot is not always a playlist, since the app saves radios and
  configurations in the same list, so the source is displayed rather than guessed at. On the
  measured player a YouTube Music slot carries no stream URL and the player resolves the stream
  itself, so one tap starts the playlist with no app in the loop.

- A Features page on the documentation site lists everything the hub ships today, grouped by what
  you would go looking for, each row linking to the page that explains it. It claims nothing that
  is not released, and the behaviours measured on a real player still point at the feature
  research. The home page carries nine feature cards instead of four.

## [0.9.16] - 2026-11-10

### Fixed

- A speaker can be addressed by the name it reports, not only by its address. The MCP client
  already offered the name, while the lookup behind the routes only knew the key the hub polls
  under and the address the device currently answers on: asking by name answered
  `unknown device`. A name two speakers share is still refused, since it names no single machine;
  the address remains the unambiguous way to ask.

## [0.9.15] - 2026-11-10

### Changed

- Three parsers read their input by hand instead of with an expression Sonar flags as
  super-linear: the API key check, the argument formatter behind every sentence, and the base
  URL of the MCP client. A header that is one long run of spaces, a malformed argument in a
  dictionary, or a URL ending on a trail of slashes no longer costs more than the input it
  carries. The formatter still prints an argument it does not understand as it came, which is
  how a typo shows up in the sentence instead of blanking it.
- Alerts reach their channels at the same time instead of one after the other: a channel slow to
  answer no longer delays the other, and a refusal still stays out of the poll loop.
- The settings screen and a mirrored card's headline name their branches instead of nesting
  them, and the dictionary parity test sorts with `localeCompare`.

## [0.9.14] - 2026-11-10

### Fixed

- A speaker that joins a group is now shown with the group it follows. Its own answer carries
  neither the group name nor its members, and its transport reads `mode 99, stop` because the
  stream runs on the speaker that drives the group; the hub joins the two answers it already
  polls, so a member card names the group, the speaker it follows, and the track that speaker is
  playing, labelled as the group's playback. The member's own fields are untouched, the copy lives
  in a separate `mirror`, and the report still prints what the device itself answered. The
  transport is not offered on such a card: a command sent to a member drives its own silent input,
  not the group. The "no sound" flow follows the same rule: it reads the group's transport instead
  of the member's own stopped one, and it stops asking a member for an output list it does not
  have.

## [0.9.13] - 2026-11-10

### Added

- The API can ask for a key: `WIIM_HUB_TOKEN` makes every `/api/*` route require either that key
  as a bearer or the identity a forward auth left on the request
  (`X-Auth-Request-Preferred-Username`, as oauth2-proxy writes it). A browser keeps its session and
  an agent stops needing one, which is what an MCP client could not have. The key is compared in
  constant time over hashed values, several comma separated values answer at once so a rotation
  needs no downtime, and a refusal is a `401` with `WWW-Authenticate: Bearer`. Unset, the hub keeps
  its old contract, the trust of the network it sits on: the static shell, the manifest, the worker
  and `/health` stay open either way.

## [0.9.12] - 2026-11-10

### Added

- The twelve diagnostic rules can post an alert: a JSON webhook in `NOTIFY_WEBHOOK` and an ntfy
  topic in `NOTIFY_NTFY` (with an optional `NOTIFY_NTFY_TOKEN`), both optional and independent. A
  rule that stays raised is one message and not one per poll, and a rule that clears and comes back
  inside `NOTIFY_QUIET_MS` (one hour by default) is held: a weak link flapping around its threshold
  is one fault. `NOTIFY_MIN_SEVERITY` leaves the four `info` rules out by default, `NOTIFY_RULES`
  narrows the channel to the rules named, and an unknown id is reported at start rather than
  silently ignored. A send is fire and forget with a five second budget, so a channel that is down
  is a log line, never a poll that waits or a channel that silences the other one. Nothing is
  retried and nothing is stored: a restart announces the open rules once, as a first start would.
- An MCP server beside the hub exposes the read and write surface to an agent: the fleet state, one
  diagnostic report, one settings sheet and one intent, over stdio. It is written as a client of the
  HTTP API rather than a route inside the hub, so `server/` keeps no dependency beyond node built-ins
  and the image is unchanged; the tool answers are the hub's own, errors included, and the security
  boundary is the network the two sit on, since neither authenticates anybody.

### Changed

- The page formats through the selected language, not the browser's: numbers go through
  `Intl.NumberFormat`, ages through `Intl.RelativeTimeFormat` (an outage older than a day reads
  "3 days ago" instead of "72 h ago"), and the two hand-written timestamp helpers that ignored the
  language setting are gone.
- Translations understand `{count, plural, one {# device} other {# devices}}`: English and French
  each pick their own branch, a count no longer carries an `(s)`, and French counts zero as
  singular, as it should. A plural can also carry the verb, so "1 crash counter is non zero" is a
  sentence the dictionary writes, not one the code assembles.
- A failed command and a failed settings write are one sentence with the device's answer inside it
  (`Command failed: {error}`), rather than two strings glued together at the call site.
- French copy pass: the update hint addresses the reader the way the rest of the page does, the hub
  "interroge" instead of "repolle", the crash counter is a "compteur de plantage" in both places that
  names it, and the ellipses are the typographic ones.

## [0.9.11] - 2026-11-10

### Added

- A name is resolved through a chain of sources instead of two fixed steps: the static pairs in
  `DEVICE_STATIC_HOSTS`, then the router's dnsmasq lease table in `DEVICE_LEASES_FILE` when the hub
  can read it, then the system resolver, then the built-in mDNS query. No single source covers a home
  network (a bridged container sees no multicast, a container is often blind to the host resolver)
  and the router that handed the address out already knows it. Each source is optional, so the chain
  degrades to what it can see.
- The diagnostic report names the source that answered a name:
  `Probe path: kitchen → 192.168.1.10, resolved by dhcp leases over https.` An address that came from
  the lease table says mDNS never answered, which is a different problem from an address mDNS got
  wrong.

### Changed

- Resolution timing is stated once and tested with an injected clock: an answer is kept for 30 s, a
  name that answered nothing is asked again after 60 s, two attempts are at least 5 s apart, and a
  device that stops answering drops the known answer so the next poll resolves again, while the
  failed attempt throttles the polls that follow. The last known address stays as the fallback. The
  lease table is read at most once a minute, matched by full hostname then by first label, and an
  expired lease is dropped.

## [0.9.10] - 2026-11-10

### Changed

- Internal only, no behaviour change: `server/device.ts` is now a directory, one module per area
  (`transport`, `resolve`, `payload`, `art`, `status`, `inputs`, `outputs`, `presets`, `acoustic`,
  `multiroom`, `diagnostics`, `settings`, `probes`), with `index.ts` keeping `DeviceState` and the
  two entry points. Each caller imports the module that owns its symbol instead of one 1200 line
  file, and the unit suite follows the same split.

### Added

- The hub stops asking a player for a command its firmware does not implement. An `unknown command`
  answer is remembered per address, firmware and command, so a model without an equalizer or a
  preset list costs one request per build instead of one per cache window; a firmware update changes
  the key and the probe is asked once again. The same answer seen on the write side was already
  read as a capability verdict rather than a transient failure.

## [0.9.9] - 2026-11-09

### Changed

- Internal only, no behaviour change: the visible height is read through an optional chain instead of
  a null test followed by a scale test, which is the one finding Sonar counted on the new code of
  0.9.8.

## [0.9.8] - 2026-11-09

### Fixed

- A sheet pinned to the bottom no longer disappears behind the on-screen keyboard on a phone. Chrome
  on Android keeps the layout viewport at full height and paints the keyboard over it, so the sheet
  stayed where it was and the form it held was entirely hidden; adding an address could not be
  finished. The document now asks for the content to be resized (`interactive-widget`), and
  `src/lib/viewport.ts` measures the gap for the engines that ignore the hint, publishing
  `--keyboard-inset` and `--visible-height`. A sheet sits above the keyboard and never grows past
  what is visible, so the field and its button stay on screen. The device sheet, which holds the
  name field, gets the same answer.

## [0.9.7] - 2026-11-09

### Changed

- Internal only, no behaviour change: the four findings the quality gate counted on new code were
  cleared. An unused `String.raw` tag on a streaming fixture, the last level of a tier read through
  its length instead of `at(-1)`, a set that discovery filled and emptied but never read, and a
  ternary nested inside another in the host dialog.

## [0.9.6] - 2026-11-09

### Added

- The cards keep the order the reader gave them. The hub answers its devices in the order it happens
  to hold them, which moves when a speaker joins or is rediscovered, so two cards swapped with no
  visible reason. The page now pins the first order it saw, appends a speaker it has never seen, and
  stores the whole thing in `localStorage` (`src/lib/layout.ts`). A pair of arrows in each card
  header moves it against its neighbour, and only that gesture changes the order; the diagnostic
  view reads the same one.
- Each diagnostic card folds to its header, remembered per address. The header keeps the name, the
  state and the export, the body is one click away.

### Fixed

- The device sheet no longer reloads itself while it is open. Its reader depended on the device
  object, which the poll rebuilds every three seconds, so the effect replayed and the field was
  rewritten with the value held by the speaker: a name took longer to type than one poll, so the
  save button could never be reached. The sheet reads once when it opens, and once after each write.
  A card is also keyed by address instead of name, so a speaker renaming itself does not remount the
  card and close the sheet under the hand.

## [0.9.5] - 2026-11-09

### Added

- A deployed hub now reaches the app installed from it, without a reinstall. The document was
  already served network first, so a launch picked the new bundle up; a window left open kept the
  one it loaded. A new service worker now waits instead of taking over, and the page offers a
  reload: the click activates it (`SKIP_WAITING`) and reloads once when it controls the page, so
  nothing is swapped under the pointer, and the view, the language and the last state survive. A
  check runs when the app returns to the foreground and every 30 min. A worker found waiting at
  startup is activated silently, since the page on screen already came from the network.

### Changed

- The web manifest and the icons are served network first, with the cached copy as a fallback. Served
  cache first, they answered the installed release's manifest to a browser asking about this one, so
  a changed name, colour or description never arrived. The manifest also carries `"id": "/"`, without
  which a changed `start_url` installs a second app instead of updating the first.

### Notes

- The icon of an app already installed on desktop Chrome still needs a reinstall: `icons` is not a
  field Chrome updates on desktop, and no site can change that
  ([manifest-updates](https://web.dev/articles/manifest-updates)). Android updates it with the rest
  of the manifest.

## [0.9.4] - 2026-11-09

### Added

- The diagnostic card states the streaming tier each service reaches on this model. A new panel
  reads `streamServicesCapability` when the card opens (five minute cache, never in the poll) and
  lists the services the firmware can drive with the top of the quality ladder it publishes for
  each one: `HI_RES` for Tidal, `UHD` for Prime, `FLAC 24 <= 192 kHz` for Qobuz (its format ids are
  translated), `FLAC 24 bit` for KKBOX. The full ladder sits in the row tooltip, the service playing
  comes first with an "in use" badge read from `getPlayerStatusEx.vendor`, and a dash says the
  firmware publishes nothing, which is the case for the cast endpoints the vendor app drives. No
  named tier is turned into a bitrate, and the 22 families that publish no level stay behind a
  count rather than being hidden.
- `GET /api/services?host=` answers that table as `{ts, host, services}`.

## [0.9.3] - 2026-11-09

### Fixed

- The web manifest is served as `application/manifest+json`, its media type, instead of
  `application/octet-stream`. Chrome read the file anyway, a stricter user agent would have taken it
  for a download.

## [0.9.2] - 2026-11-09

### Added

- The page opens without a network, and keeps what it last saw. A service worker caches the shell
  (the document, its bundle, the font and the icons) and never `/api/`: the live truth stays live,
  and its failures stay visible. When the hub stops answering, the cards keep the last state
  received, the banner dates it, and their clock stops at that moment so a seek bar does not advance
  on a position nobody measured. A first visit installs the whole shell, and each deploy replaces it
  while dropping the assets of the previous one.
- The host list is managed from the page. A server icon in the header opens the devices dialog: it
  lists every address the hub polls, says where each one came from, and writes the new list back to
  one JSON file on a volume (`HOSTS_FILE`, `data/hosts.json` next to the sources by default).
  `DEVICE_HOSTS` stays the operator's seed and cannot be edited from the page, a discovered host is
  kept by saving it, and a saved one can be repointed at another address or removed. Two rules keep
  the list honest: an address that resolves to a speaker already polled is refused with the entry it
  clashes with, and changing an address starts a new card, because the samples belonged to the old
  one and would follow the wrong machine. The demo serves the same dialog read only and says so
  instead of pretending to save.

## [0.9.1] - 2026-11-09

### Added

- The screenshots are on the documentation site, not only in the README. The home page opens on
  the interface itself: the now playing view sits right under the hero, full width, before any
  prose. Below it, the sound card, the diagnostic view and the same page on a phone; the
  how-it-works page shows the diagnostic view beside the findings it produces, and the demo page
  shows what the demo serves. The README keeps the captures it needs to make the point in ten
  seconds, and links to the site for the rest.

### Changed

- Every generated file now lands under `dist/`: the UI bundle in `dist/app`, the documentation site
  in `dist/docs` with its cache in `dist/docs-cache`, coverage in `dist/coverage`, the Playwright
  traces in `dist/playwright/results` and the Sonar workspace in `dist/sonar`. The repository root
  keeps its sources and no longer grows a directory per tool, and `npm run clean` removes all of
  them, plus the wireit cache and the generated `docs/public/logo.svg`, in one command.

### Fixed

- A streaming position reported in microseconds is read as milliseconds. `curpos` and `totlen`
  carry no unit: milliseconds on local and AirPlay sources, microseconds on some streaming
  firmwares, and the hub passed the raw value through. Measured values above ten hours are now
  read as microseconds, while the local sources keep their milliseconds so a file longer than ten
  hours still shows its real position, and the progress bar no longer runs to the end of a track
  on those sources.

## [0.9.0] - 2026-11-09

### Added

- The page installs as a web app. A manifest declares the name, the standalone display, the theme
  and background colours, and four icons: 192 px, 512 px, a maskable 512 px drawn inside the safe
  zone, and the SVG. Chrome and Edge now offer "Install" from the address bar, and the installed
  window carries the project's mark instead of a generated tile; iOS keeps using the
  `apple-touch-icon`. Until now the page had only a favicon, which is not an installable icon.
- A documentation site, built with VitePress from `docs/` and published to GitHub Pages by
  `.github/workflows/docs.yml`: a guide (quick start, configuration, devices, UPnP events, demo
  mode, development), a how-it-works page with Mermaid diagrams, and the API reference. The
  existing feature research and the two decision records are part of it, so the material that used
  to sit in the repository as files is now readable as a site.
- One mark, `docs/img/logo.svg`, drawn for the project: a green tile with three bars. It serves as
  the page favicon, the app icon on a phone home screen (`public/apple-touch-icon.png`), the README
  header and the site logo, so the project is recognisable at 16 px as it is in a tab.
- `docs:dev`, `docs:build` and `docs:logo` tasks: the site builds locally the way the pipeline
  builds it, and the two copies of the mark are produced from the source rather than redrawn.
- The page declares two `theme-color` values, one per colour scheme, so a phone paints its browser
  chrome in the page's own background instead of a default white or black.
- The event hub is now tested against a player that breaks: it drops the subscription in the
  middle of it, refuses to renew one, sends a notification without a `SID`, and sends one larger
  than the listener buffers. Coverage of `server/upnp.ts` goes from 92.8 % to 99.1 % of its lines,
  and the listener's `close` is checked to be idempotent.
- `server/guides.test.ts` pins the wording of every verdict the four flows can emit, one case per
  identifier, so a sentence cannot drift from the row it explains.
- The README carries a static `sonar ratings` badge (`docs/img/sonar-ratings.svg`), and
  `CONTRIBUTING.md` says how it is kept: the scan runs where the instance is reachable, never in the
  pipeline, and the badge is updated by hand when the ratings change.

### Changed

- The support report quotes a verdict, not a pass: a flow with nothing to report now says so in one
  sentence instead of quoting the row that settled it. The page is untouched, it keeps every
  sentence in both languages.
- The view switch is a `fieldset` with a visually hidden legend: the same segmented control, with
  the native element for a group of related buttons instead of a `div` carrying `role="group"`.
- The play-URL field no longer sets `autoFocus`: the dialog already moves the focus to its first
  field when it opens, so the attribute only repeated it.
- Sonar reads clean: 62 open issues to none, with the four ratings at A. The write vocabulary is a
  table of one parser per action (`server/commands.ts`), the three route chains are a route table
  plus one handler per endpoint (`server.ts`, `demo.ts`), and the device readings are one function
  per area, which removed the cognitive-complexity findings rather than suppressing them. Three
  findings are recorded in Sonar instead: the two multicast group addresses (protocol constants,
  not configuration) and the per-device drain loop, whose `await` is the serialisation.

## [0.8.1] - 2026-11-09

### Fixed

- The guided-flow end-to-end test no longer pins a signal value the demo drifts on every tick
  (the RSSI walks a couple of dBm around -52): it asserts the sentence's shape, so the suite stops
  failing on a render that landed between two samples.

## [0.8.0] - 2026-11-09

### Added

- The device parsers are pinned by tests against the answers a real player sent:
  `server/fixtures/wiim-pro.ts` keeps those answers verbatim (sanitised), and
  `server/device.test.ts` runs them through the pure seams `parseDevice`, `parseCapability`,
  `parsePresets`, `parseAcoustic` and `parseRegistry` — hex titles, `unknown command`, empty
  bodies, numeric counters, the `unknow` placeholders, an external input with no position, a live
  stream with no duration, and an unmapped playback mode that must light up no input.
- The optimistic reconciliation left the hook: `src/lib/optimistic.ts` holds what a click paints
  and how long it survives, and `src/lib/optimistic.test.ts` covers it without a browser. The unit
  suite now spans `src/**/*.test.ts` as well as `server/**/*.test.ts`.
- The support report carries a capability inventory: `server/inventory.ts` asks the eighteen
  commands the hub depends on (`getStatusEx` … `getShutdown`), classifies each answer as
  `supported`, `unsupported` (`unknown command`), `failed` (`Failed`, an HTTP answer that refuses),
  `empty` or `unreachable`, and prints the command, the area, the status and the first 160
  characters of the body, followed by the counts. The probe path (`host` → address → scheme that
  answered) rides the same section, and `/api/report` returns `inventory` and `resolution` next to
  the Markdown. An offline player is not probed: eighteen timeouts would say nothing the offline
  finding does not already say, so the section states that the probe was skipped.
- The four guided checks answer the questions a user arrives with ("no sound", "it drops", "wrong
  output", "cannot join a group"). `server/guides.ts` reads the device in a fixed order and stops at
  the first check that is not a pass, so the last row is the first anomaly: mute, volume, sleep
  timer, source, transport, output for "no sound"; link then network and crash counters for "it
  drops"; the active route for "wrong output"; the group protocol version, role and link for
  "cannot join a group". The source is read before the transport so an external input with no signal
  is named instead of reading as "the transport is stopped". A check the device could not answer
  stops the flow without counting as a pass (`settled: false`), and every row names the field it read.
  `guides` rides `/api/state`, the page shows the flows as tabs under the findings, and the report
  gains a `## Guided checks` section between the findings and the capability inventory.

### Fixed

- The album and the artist fall back to the player's own hex fields when `getMetaInfo` answers
  nothing, as the title already did: a failed metadata read used to blank two thirds of the track.
- A failed `multiroom:getnamegrouplist` probe no longer erases the saved group from the panel for a
  minute; the other cached probes already kept the last good answer.

## [0.7.0] - 2026-11-09

### Added

- Diagnostic findings: the diagnostic view now reads the device's own counters (`getNetworkHealth`,
  `getDebugInfo`, `getHwErrorInfo`, refreshed every 60 s in three parallel commands) and turns them
  into a short list of facts, each with the number that supports it and the command it came from.
  Twelve rules: offline, weak link, Wi-Fi and wired drops, ping failures, abnormal reboots, crash
  counters, lost UPnP actions, flash wear, hardware faults, a degraded push channel, a running
  sleep timer. A clean device says "no anomaly detected" and lists what was read.
  `parseDiagnostics` is a pure seam, tested against the payloads the reference player really sends
  (the counters arrive as numbers where `getStatusEx` answers strings).
- `GET /api/report?host=` renders the same findings as an English Markdown report with the raw
  answers appended; the page copies or downloads it, and the two actions are covered by the demo
  and its end-to-end test.
- `HUB_VERSION` names the version in the report: the runtime image carries no `package.json`.

### Fixed

- A callback port already in use is reported instead of leaving the hub silently on the fast poll
  with no explanation of why the subscriptions never appear.

## [0.6.0] - 2026-11-09

### Added

- UPnP event subscriptions, opt-in: with `UPNP_CALLBACK` naming an address the speakers can reach,
  the hub subscribes on port 49152, renews on the same SID and receives the volume, the mute, the
  transport state, the track metadata and the duration as the player emits them. Measured on the
  reference player, a volume write reaches the page in under half a second instead of waiting for
  the next poll, and the poll relaxes to `SLOW_POLL_MS` for the fields nobody events (position,
  counters, group, inputs, equalizer): about five times fewer requests per minute.
- The diagnostic card shows the push state (`subscribed`, `polling only`, `polling fallback`) with
  the age of the last event, so a silent channel is not mistaken for a device nobody touches.

### Changed

- The poll loop reschedules itself: the interval follows the subscriptions instead of being fixed.
- A subscription that fails its renewal, or that two polls contradict, is declared degraded and the
  hub drops back to the fast poll; the entry is kept so the page can say why.

## [0.5.1] - 2026-11-09

### Fixed

- An external input (optical, line in) is no longer rendered as a broken player. The firmware keeps
  answering the position and the duration of the last stream it played while the input has no track,
  which showed a moving seek bar under "nothing playing"; the hub now nulls that position for those
  inputs, keeps the real transport state and prints the name of the source instead.

### Changed

- The README opens on a notice: the hub is an independent, community project, not affiliated with
  or endorsed by WiiM or LinkPlay Technology, and it ships no vendor code.
- TypeScript 7 (`7.0.2`): the `baseUrl` option is gone, so the `@/*` paths now resolve from the
  configuration directory, and the stylesheet side-effect import is typed by the Vite client
  declarations (`src/vite-env.d.ts`). `@types/node` follows, at 26.

## [0.5.0] - 2026-11-09

### Added

- Demo mode (`npm run demo`): the real interface over two simulated speakers, one playing and one
  offline with a saved group, with generated covers, a seeded signal history and writes that mutate
  the state the page renders. It needs no device and no extra dependency, and every simulated state
  is typed as the device state the hub renders, so a change in the polling code breaks it at compile
  time.
- End-to-end suite (`npm run test:e2e`): Playwright drives that demo in Chromium, covering the
  cards, the group panel, the sound card, the diagnostic view and its CSV export, a volume write
  that survives a poll, the persisted view, language and theme, and the phone layout. The CI
  workflow runs it on every push, so the suite needs no real player.
- Continuous integration: type check and build on every push and pull request, on Node 22.18 and
  24 (`.github/workflows/ci.yml`).
- Quality gate (`npm run validate`): biome for lint and format, markdownlint and prettier on the
  Markdown, the unit suite with its coverage thresholds, the type check and the build, wired as a
  wireit task graph that CI caches. `npm run qa:fix` rewrites the formatting.
- Unit suite (`npm run test:coverage`, vitest): the intents the hub accepts, the commands it builds
  from the state, and the per-device write queue now extracted to `server/queue.ts`, so its
  ordering and coalescing are tested without a speaker.
- Contributor material: `CONTRIBUTING.md`, `SECURITY.md` and `GLOSSARY.md`, plus architecture
  decision records in `docs/adr/` (zero runtime dependencies, the demo mode as the e2e substrate).
- Repository automation: weekly Dependabot updates for npm and the actions, a tag-driven GitHub
  release that reads the notes from this changelog, and commitlint behind a Husky hook.
- SonarQube scan (`npm run sonar`, `sonar-project.properties`): sources, tests, coverage from the
  vitest report; the instance URL and the token come from the environment, never from the
  repository.
- This changelog.

### Changed

- The README screenshots are captures of the demo mode instead of a real fleet: simulated
  speakers, invented titles, generated covers and documentation addresses.
- The release workflow publishes to `ghcr.io` only; the private registry it also pushed to is
  gone, along with its secrets.
- `scripts/build.sh` defaults to the published image namespace.
- Device, group and member names, addresses and uuids quoted in the documentation are anonymised;
  the payload shapes and the firmware wording are unchanged.
- The CI validate job runs `npm run validate` behind the wireit cache instead of running the type
  check and the build as separate steps.

## [0.4.3] - 2026-11-09

### Added

- Multiroom, read only: the role a speaker claims (`master`, `member` or `none`) from
  `multiroom:getSlaveList`, the group name and its members from `multiroom:getnamegrouplist`, a
  group chip on the now playing card and a member panel. A saved group that is not running says
  so, and a member with no address reports an unknown state rather than a fake offline one.

### Fixed

- The card showed the device's own name as a group name: `GroupName` carries the speaker name on
  this firmware, so the group name comes from the registry only.

### Changed

- `start` and `start:server` read `.env` through `--env-file-if-exists`, so the device list lives in
  one file instead of a shell export; a variable already set in the environment still wins.

## [0.4.2] - 2026-11-08

### Security

- The album art relay is confined to the device and to public image hosts: the target name is
  resolved once and the connection goes to the address that was checked, a private, loopback,
  link-local, carrier NAT or multicast address is refused except the speaker's own, the type comes
  from the first bytes rather than from the response headers, the transfer stops at 6 MiB and 5 s,
  and every refusal is logged with its reason.

## [0.4.1] - 2026-11-08

### Changed

- The sound card stays folded until it is opened; the quality chip remains in the header.

## [0.4.0] - 2026-11-08

### Added

- Graphic equalizer: the curve is read per source, edited one band at a time, with the 24 factory
  curves, and room correction reported as a read-only capability.
- Stream quality: sample rate, bit depth and bit rate from `getMetaInfo`, shown as one chip.
- Device settings sheet: name, status LED, touch controls, balance, maximum volume and fade, read
  when the sheet opens and written on an explicit gesture.
- Stream URL: the speaker fetches the URL itself (`setPlayerCmd:play`), with the stream numbers
  read back from the stream.
- One card per speaker, with its own state, samples, events and write queue.

## [0.3.0] - 2026-11-08

### Added

- Controls on the now playing card: play and pause, previous, next, stop, seek, volume and mute,
  source switching, saved presets, sleep timer and audio output routing.
- An intent based write surface: the browser sends an action, the server validates it against the
  state it holds (volume ceiling, available inputs and outputs) and maps it to the device command.
- One writer per device, with last value coalescing for volume and seek, and an immediate re-read
  so an optimistic value is confirmed or dropped within a few hundred milliseconds.

### Fixed

- The image did not copy `public/`, so the favicon answered 404 since 0.2.1.

## [0.2.1] - 2026-11-08

### Fixed

- The page ships the favicon link; `.scratch/` is ignored.

## [0.2.0] - 2026-11-08

### Added

- Album art relayed by the hub, because an https page cannot load the speaker's plain http cover;
  the route only accepts the cover the device reported on its last poll.
- A multi-stage image: Vite builds the bundle, the runtime carries the server and `dist` only.

### Changed

- The interface is rebuilt on React 19, Vite, Tailwind CSS v4 and shadcn/ui primitives, with a warm
  dark theme by default and one green accent.
- Now playing view centred on the album art, diagnostic view on the numbers; the chosen view,
  language and theme persist per browser.
- Fixed dBm window for the RSSI sparkline, so a flat line means a steady signal, with the
  weak-signal threshold drawn in.
- Toast, dropdown, skeleton and empty states, an icon-only view switch on narrow screens, and an
  `aria-live` summary of playback.

## [0.1.0] - 2026-11-08

### Added

- Read-only hub for LinkPlay based WiiM devices: per-device polling with https/443 to http/80
  transport fallback, name resolution by mDNS with the last known address retained, and SSDP
  discovery as a best-effort complement to an explicit device list.
- A now playing view and a diagnostic view over the same data, RSSI history, an event log, a
  sample table, JSON and CSV export.
- English and French labels, picked from the browser, with an English fallback.

[Unreleased]: https://github.com/openhoat/wiim-hub/compare/v0.11.7...HEAD
[0.11.7]: https://github.com/openhoat/wiim-hub/compare/v0.11.6...v0.11.7
[0.11.6]: https://github.com/openhoat/wiim-hub/compare/v0.11.5...v0.11.6
[0.11.5]: https://github.com/openhoat/wiim-hub/compare/v0.11.4...v0.11.5
[0.11.4]: https://github.com/openhoat/wiim-hub/compare/v0.11.3...v0.11.4
[0.11.3]: https://github.com/openhoat/wiim-hub/compare/v0.11.2...v0.11.3
[0.11.2]: https://github.com/openhoat/wiim-hub/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/openhoat/wiim-hub/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/openhoat/wiim-hub/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/openhoat/wiim-hub/compare/v0.9.35...v0.10.0
[0.9.35]: https://github.com/openhoat/wiim-hub/compare/v0.9.34...v0.9.35
[0.9.34]: https://github.com/openhoat/wiim-hub/compare/v0.9.33...v0.9.34
[0.9.33]: https://github.com/openhoat/wiim-hub/compare/v0.9.32...v0.9.33
[0.9.32]: https://github.com/openhoat/wiim-hub/compare/v0.9.31...v0.9.32
[0.9.31]: https://github.com/openhoat/wiim-hub/compare/v0.9.30...v0.9.31
[0.9.30]: https://github.com/openhoat/wiim-hub/compare/v0.9.29...v0.9.30
[0.9.29]: https://github.com/openhoat/wiim-hub/compare/v0.9.28...v0.9.29
[0.9.28]: https://github.com/openhoat/wiim-hub/compare/v0.9.27...v0.9.28
[0.9.27]: https://github.com/openhoat/wiim-hub/compare/v0.9.26...v0.9.27
[0.9.26]: https://github.com/openhoat/wiim-hub/compare/v0.9.25...v0.9.26
[0.9.25]: https://github.com/openhoat/wiim-hub/compare/v0.9.24...v0.9.25
[0.9.24]: https://github.com/openhoat/wiim-hub/compare/v0.9.23...v0.9.24
[0.9.23]: https://github.com/openhoat/wiim-hub/compare/v0.9.22...v0.9.23
[0.9.22]: https://github.com/openhoat/wiim-hub/compare/v0.9.21...v0.9.22
[0.9.21]: https://github.com/openhoat/wiim-hub/compare/v0.9.20...v0.9.21
[0.9.20]: https://github.com/openhoat/wiim-hub/compare/v0.9.19...v0.9.20
[0.9.19]: https://github.com/openhoat/wiim-hub/compare/v0.9.18...v0.9.19
[0.9.18]: https://github.com/openhoat/wiim-hub/compare/v0.9.17...v0.9.18
[0.9.17]: https://github.com/openhoat/wiim-hub/compare/v0.9.16...v0.9.17
[0.9.16]: https://github.com/openhoat/wiim-hub/compare/v0.9.15...v0.9.16
[0.9.15]: https://github.com/openhoat/wiim-hub/compare/v0.9.14...v0.9.15
[0.9.14]: https://github.com/openhoat/wiim-hub/compare/v0.9.13...v0.9.14
[0.9.13]: https://github.com/openhoat/wiim-hub/compare/v0.9.12...v0.9.13
[0.9.12]: https://github.com/openhoat/wiim-hub/compare/v0.9.11...v0.9.12
[0.9.11]: https://github.com/openhoat/wiim-hub/compare/v0.9.10...v0.9.11
[0.9.10]: https://github.com/openhoat/wiim-hub/compare/v0.9.9...v0.9.10
[0.9.9]: https://github.com/openhoat/wiim-hub/compare/v0.9.8...v0.9.9
[0.9.8]: https://github.com/openhoat/wiim-hub/compare/v0.9.7...v0.9.8
[0.9.7]: https://github.com/openhoat/wiim-hub/compare/v0.9.6...v0.9.7
[0.9.6]: https://github.com/openhoat/wiim-hub/compare/v0.9.5...v0.9.6
[0.9.5]: https://github.com/openhoat/wiim-hub/compare/v0.9.4...v0.9.5
[0.9.4]: https://github.com/openhoat/wiim-hub/compare/v0.9.3...v0.9.4
[0.9.3]: https://github.com/openhoat/wiim-hub/compare/v0.9.2...v0.9.3
[0.9.2]: https://github.com/openhoat/wiim-hub/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/openhoat/wiim-hub/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/openhoat/wiim-hub/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/openhoat/wiim-hub/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/openhoat/wiim-hub/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/openhoat/wiim-hub/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/openhoat/wiim-hub/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/openhoat/wiim-hub/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/openhoat/wiim-hub/compare/v0.4.3...v0.5.0
[0.4.3]: https://github.com/openhoat/wiim-hub/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/openhoat/wiim-hub/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/openhoat/wiim-hub/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/openhoat/wiim-hub/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/openhoat/wiim-hub/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/openhoat/wiim-hub/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/openhoat/wiim-hub/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/openhoat/wiim-hub/releases/tag/v0.1.0
