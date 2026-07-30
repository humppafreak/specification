# signalk specification — received-notifications branch

Patch to the Signal K specification, on `humppafreak/specification`
(fork of SignalK/specification), branch `received-notifications`.

## What it adds
A well-known `received` branch under notifications:
`vessels.self.notifications.received.<severity>.<key>`, where `<severity>` is
one of the existing notification states (nominal/normal/alert/warn/alarm/
emergency) and `<key>` is an implementation-defined disambiguator (e.g.
`<transport>-<uuid>`).

## Changes
- `schemas/vessel.json` — new `received` property + reserved word in the
  exclusion regex.
- `schemas/groups/notifications.json` — reserved word in the recursive
  `notificationBranch` pattern.
- `mdbook/src/notifications.md` — new "Notifications Received From Other
  Vessels" section.
- Sample data in `samples/full` and `samples/delta` docs-notifications.json.
- One full-valid and two full-invalid test fixtures under `test/data/`.

## Later commits on the same branch
- ITU-priority-category proposal: distress/urgency/safety well-known
  notification names (recommended severity mapping distress->alarm,
  urgency->warn, safety->alert — later revised elsewhere to
  distress->emergency/urgency->alarm/safety->warn, see
  [[signalk-notification-dispatcher]]), nestable by nature (e.g.
  `distress.mob`) via a new self-referential `notificationsGroup` definition
  in `groups/notifications.json` (`vessel.json`'s `notifications` is now a
  single `$ref` to it instead of a duplicated inline copy).
- `sar.json` refactored to share the same `notificationsGroup` definition as
  `vessel.json` (removing its own stale duplicate), giving SAR entries
  distress/urgency/safety/received too. Real constraint surfaced: SAR's
  wrapper key/mmsi only accepts SAR-range MMSIs (`^97[0-9]{7}$`), a uuid, or a
  URL — an ordinary vessel's mayday relay must be mirrored under a
  synthesized uuid, not its real MMSI. Associating that mirror back to the
  source vessel is left to implementations (no new cross-reference field
  added).
- Transport sub-key convention (`<transport>-<uuid>` for `received`'s `<key>`)
  documented as "related, not yet settled" rather than a schema requirement.

## Status
All 213 tests in the specification repo's own suite (`npm test`) pass with all
three commits applied. Per the repo's CONTRIBUTING.md, substantial changes are
expected to go through an RFC (GitHub issue) before merging — none of these
three commits has opened one yet.
