# Alarm, Alert, and Notification Handling

Handling alarms, alerts, and notifications in Signal K is a multi-stage process. Alarms, alerts and notifications are
all handled the same way, and are all referred to as alarms below.

We need a flexible model to define alarm conditions, and a standard way to announce and record them.

## Alarm Process

* Define alarm states as zones in the meta object attached to any Signal K value. See [[Metadata for Data Values]]
* If the value is within an alarm zone raise the defined alarm.
* If the value goes out of the zone, remove the alarm by setting its value to null
* Alarms are raised by placing an alarm object in the `vessels.self.notifications` tree

## Expected implementation behaviour

* The server (or device) should monitor the current value and compare it to the defined zones.
* If a value enters an alarm zone, then a key is written to `vessels.self.notifications..`
* If a value leaves an alarm zone, then the key is removed from `vessels.self.notifications..`
* Alarms raised are monitored by an alarm process on the server, which takes appropriate action, sounding alarms, or
  displaying messages.
* Clients interested in alarms can subcribe to the `vessels.self.notifications...` tree in the usual way and be informed
  of alarms in the same way as normal signalk keys.
* When an alarms is removed, a delta should be sent to subscribers with the path and a null value.

## Example

eg If we exceed our anchor alarm radius: `vessels.self.navigation.anchor.currentRadius` enters
`vessels.self.navigation.anchor.currentRadius.meta.zones : [ {lower: "0", upper: maxRadius, state : "normal"}, {lower: maxRadius, upper: 999999, state: "alarm"}]`

The alarm is : `vessels.self.notifications.navigation.anchor.currentRadius`

The alarm object is

[>]: # (mdpInsert ``` fsnip ../../samples/full/docs-notifications.json --snip currentRadius --ellipsify timestamp "'$..['\$source']'")
```
{
  "value": {
    "method": ["sound"],
    "state": "alarm",
    "message": "Dragging anchor!"
  },
  "timestamp": "...",
  "$source": "..."
}
```
[<]: #
The server alarm manager will see this new entry and turn on the alarm. Using a manager process allows flexibility in
situations where multiple alarms are triggered and your vessel is a mass of flashing and beeping. eg A single 'Pause'
button can give you 5-10 minutes to take action, stopping annoying noise, and removing popup messages from screens.

Since the `vessels.self.notifications` tree mirrors the other data in the signal k model, we can selectively watch or
react to specific branches or keys. When displaying multiple alarms a screen can also sort and filter them.

## Other Alarms

Above we have discussed monitoring existing values and raising alarms. There are other alarms that must be considered,
eg MOB, fire, sinking etc, and misc alerts "GPS signal lost".etc.

The `vessels.[uuid].notifications` tree is the same as any other Signal k branch. Keys can be added and removed as
required in the usual way. Since the branch is being monitored we only need to add a key of any sort to create a
suitable alarm.

In the case of an emergency, create a unique key: The alarm is : `vessels.[uuid].notifications.[alarm.key]`

The alarm object is

[>]: # (mdpInsert ``` fsnip ../../samples/full/docs-notifications.json --snip mob --ellipsify $ ~value)
```
{
  "value": {
    "method": ["visual", "sound"],
    "state": "emergency",
    "message": "Man Overboard!"
  },
  ...
}
```
[<]: #
Alarm objects that have been raised this way must be cleared manually, or by the process that created them. You can use
any suitable path, keeping in mind the context of the alarm.

eg In the case of an alert, create a unique key by generating a path: The alarm is :
`vessels.[uuid].notifications.navigation.gnss`

The alarm object is

[>]: # (mdpInsert ``` fsnip ../../samples/full/docs-notifications.json --snip gnss --ellipsify $ ~value)
```
{
  "value": {
    "method": ["visual"],
    "state": "alert",
    "message": "GPS signal lost!"
  },
  ...
}
```
[<]: #
### Well Known Names

Some alarms are especially important, eg MOB. This is a list of keys for special alarms.
 * `..notifications.mob.*`
 * `..notifications.fire.*`
 * `..notifications.sinking.*`
 * `..notifications.flooding.*`
 * `..notifications.collision.*`
 * `..notifications.grounding.*`
 * `..notifications.listing.*`
 * `..notifications.adrift.*`
 * `..notifications.piracy.*`
 * `..notifications.abandon.*`
 * `..notifications.distress.*` (ITU mayday-equivalent priority)
 * `..notifications.urgency.*` (ITU pan-pan-equivalent priority)
 * `..notifications.safety.*` (ITU securite-equivalent priority)

An example to send an MOB alarm from an N2K source, the gateway would convert and send something like:

[>]: # (mdpInsert ``` fsnip ../../samples/delta/docs-notifications.json --delKeys $.updates[1] --ellipsify source)
```
{
  "context": "vessels.urn:mrn:signalk:uuid:c0d79334-4e25-4245-8892-54e8ccc8021d",
  "updates": [
    {
      "source": {...},
      "timestamp": "2017-08-15T16:00:05.200Z",
      "values": [
        {
          "path": "notifications.mob",
          "value": {
            "message": "MOB",
            "state": "emergency",
            "method": ["visual", "sound"]
          }
        }
      ]
    }
  ]
}
```
[<]: #
The resulting full signalk tree would be:

[>]: # (mdpInsert ``` fsnip ../../samples/full/docs-notifications.json --ellipsify $ ~vessels --delKeys navigation --ellipsify uuid "'$..['\$source']'")
```
{
  "vessels": {
    "urn:mrn:signalk:uuid:c0d79334-4e25-4245-8892-54e8ccc8021d": {
      "uuid": "...",
      "notifications": {
        "mob": {
          "value": {
            "method": ["visual", "sound"],
            "state": "emergency",
            "message": "Man Overboard!"
          },
          "timestamp": "2017-04-10T08:33:53Z",
          "$source": "..."
        }
      }
    }
  },
  ...
}
```
[<]: #
To clear the alarm condition, send:

[>]: # (mdpInsert ``` fsnip ../../samples/delta/docs-notifications.json --delKeys $.updates[0] --ellipsify source)
```
{
  "context": "vessels.urn:mrn:signalk:uuid:c0d79334-4e25-4245-8892-54e8ccc8021d",
  "updates": [
    {
      "source": {...},
      "timestamp": "2017-08-15T16:00:05.538Z",
      "values": [
        {
          "path": "notifications.mob",
          "value": null
        }
      ]
    }
  ]
}
```
[<]: #

## Notifications Received From Other Vessels

A notification that concerns another vessel's own state (e.g. an AIS
target's anchor alarm, or its own MOB) is raised in that vessel's own
context, under `vessels.<context>.notifications.*`, exactly as described
above.

Separately, a device or plugin may become aware of a notification *about*
another vessel by receiving it over some transport - DSC, AIS binary
messages, a mesh radio network, etc. - rather than by observing that
vessel's own Signal K data. Since this was not raised by monitoring a local
value or zone, and does not belong to the sending vessel's own Signal K
tree, it is recorded on the *own* vessel instead, under the well-known
`received` branch:

```
vessels.self.notifications.received.<severity>.<key>
```

* `<severity>` must be one of the notification states (`nominal`, `normal`,
  `alert`, `warn`, `alarm`, `emergency`) - the same state the notification
  itself carries. This lets a client subscribe to, filter, or display
  received notifications by severity without inspecting each one's `value`.
* `<key>` is an implementation-defined identifier used to disambiguate
  multiple concurrent received notifications of the same severity - for
  example `<transport>-<uuid>`, so a consumer can tell which radio or
  network a given notification came in on. `<key>` is not itself a
  well-known name, and its exact form is left to implementations.
* `received` is itself a reserved, well-known name (like `mob` or `fire`
  above) and must not be reused as an arbitrary notification path.

For example, a VHF radio receiving a DSC PAN PAN (urgency) relay from MMSI
211234567 might raise:

```json
{
  "context": "vessels.self",
  "updates": [
    {
      "source": { "label": "dsc.VHF1", "type": "NMEA0183", "sentence": "DSC" },
      "timestamp": "2017-08-15T16:00:05.300Z",
      "values": [
        {
          "path": "notifications.received.alarm.dsc-3f9a1b2c",
          "value": {
            "message": "PAN PAN relayed by MMSI 211234567: vessel adrift",
            "state": "alarm",
            "method": ["visual"]
          }
        }
      ]
    }
  ]
}
```

The resulting tree:

```json
{
  "notifications": {
    "received": {
      "alarm": {
        "dsc-3f9a1b2c": {
          "value": {
            "method": ["visual"],
            "state": "alarm",
            "message": "PAN PAN relayed by MMSI 211234567: vessel adrift"
          },
          "timestamp": "2017-08-15T16:00:05.300Z",
          "$source": "dsc.VHF1"
        }
      }
    }
  }
}
```

A separate plugin or process monitoring `vessels.*.notifications.*` may
choose to mirror a received notification back into the originating vessel's
own context (`vessels.<mmsi>.notifications.<nature>`) in addition to
`received.*`, or a plugin implementing the transport directly (e.g. a DSC
receiver) may write to both in one step; either approach is a matter of
implementation and both are compatible with the `received` structure above.

## ITU Priority Categories (Distress, Urgency, Safety)

Marine radio distinguishes three priority categories for distress and safety
traffic: **mayday** (distress), **pan-pan** (urgency), and **securite**
(safety) - in descending order of priority. `distress`, `urgency`, and
`safety` are well-known notification names (alongside `mob`, `fire`, etc.)
that let a notification be tagged with which of these three categories it
belongs to, independent of - and in addition to - the `state` it's raised
with.

Like `mob` and the other well-known names, `distress`/`urgency`/`safety` can
be raised directly as a notification. Unlike them, they can *also* be used
as a branch, nested by a more specific nature, to preserve what kind of
emergency this is without losing the priority category - for example
`distress.mob` (a mayday-priority call that is specifically a man
overboard) versus a plain `distress` (a mayday-priority call whose nature
isn't further specified). This nesting reuses the same well-known names
(`mob`, `sinking`, etc.) available at the top level of `notifications` -
`vessels.<context>.notifications.distress.mob` and
`vessels.<context>.notifications.mob` are deliberately distinct paths: the
first says "this vessel is the subject of a mayday-priority MOB call", the
second says "this vessel currently has an active MOB alarm", and a given
situation may raise one, the other, or both depending on how it was
detected.

### Recommended severity mapping

There's no strict schema-level requirement tying a category to a specific
`state`, but implementations should follow this mapping so that consumers
can rely on it as a convention:

| ITU category | Signal K category | Recommended `state` |
|---|---|---|
| Mayday | `distress` | `emergency` |
| Pan-pan | `urgency` | `alarm` |
| Securite | `safety` | `warn` |

### Example: a distress relay from another vessel

Continuing the [Notifications Received From Other Vessels](#notifications-received-from-other-vessels)
example above: a VHF radio receives a DSC urgency (pan-pan) call from MMSI
211234567. Since this concerns *that* vessel's own state, it's raised in
its own context first:

```json
{
  "context": "vessels.urn:mrn:imo:mmsi:211234567",
  "updates": [
    {
      "source": { "label": "dsc.VHF1", "type": "NMEA0183", "sentence": "DSC" },
      "timestamp": "2017-08-15T16:00:05.100Z",
      "values": [
        {
          "path": "notifications.urgency",
          "value": {
            "message": "PAN PAN: vessel adrift",
            "state": "alarm",
            "method": ["visual"]
          }
        }
      ]
    }
  ]
}
```

A plugin monitoring `vessels.*.notifications.*` for exactly this kind of
message then forwards it into the own vessel's `received` tree, as shown in
the previous section - the two features work together, but are independent:
`distress`/`urgency`/`safety` says what *kind* of priority call this is, at
its source; `received.<severity>.*` says that *we* picked it up and are
recording it in our own tree, keyed by the state it carries.

### Related, not yet settled

A couple of ideas came up alongside this proposal that are worth recording
but are intentionally **not** part of this patch:

* **A `<transport>` sub-key in `received`.** Consumers may want to know not
  just the severity but which radio/network a received notification came in
  on. The `received.<severity>.<key>` structure already supports this as a
  convention - a recommended (not required) form for `<key>` is
  `<transport>-<uuid>`, e.g. `dsc-3f9a1b2c`, so a consumer can parse out the
  transport if it needs to without `<key>` itself being a well-known name.
* **MOB back-compatibility.** Existing plugins that key specifically off
  `notifications.mob.*` will keep working unaffected by any of the above -
  nothing here changes the top-level `mob` path. An implementation adding
  `distress.mob` support alongside an existing flat `mob` alarm should keep
  emitting both until consumers have had a chance to migrate.

Mirroring distress messages into the `sar` tree (see below) was also raised
alongside this proposal, but unlike the two items above it's now covered.

## Mirroring Notifications Into the SAR Tree

Some clients (e.g. Freeboard-SK) render entries under the root-level `sar`
tree as search-and-rescue targets, distinctly from ordinary AIS vessel
targets under `vessels`. A plugin that detects a distress-priority
notification concerning something other than the receiving boat itself -
for example a DSC mayday relay - may choose to mirror it into `sar` instead
of, or in addition to, the source `vessels.<context>` entry, so it renders
that way.

`schemas/sar.json` shares the same well-known notifications definition as
`vessels.<context>.notifications` (`distress`/`urgency`/`safety`/`received`,
plus the original `mob`/`fire`/etc.), so everything described above in this
document applies identically under `sar.<key>.notifications.*`.

There is a real constraint on `<key>` and on `sar.<key>.mmsi`, though: the
`sar` wrapper only accepts identifiers in the SAR MMSI range (MMSIs matching
`^97[0-9]{7}$`, used for AIS-SART/MOB/EPIRB-type transponders), a Signal K
uuid, or a URL - see `schemas/signalk.json`'s `sar` property and
`definitions.json`'s `sarMmsi`. This is fine for a beacon that already has
its own SAR-range MMSI:

```json
{
  "sar": {
    "urn:mrn:imo:mmsi:972055000": {
      "mmsi": "972055000",
      "notifications": {
        "distress": {
          "mob": {
            "value": {
              "method": ["sound", "visual"],
              "state": "emergency",
              "message": "AIS-MOB beacon activated"
            },
            "timestamp": "2017-01-23T14:24:17Z",
            "$source": "ais.n2k"
          }
        }
      }
    }
  }
}
```

But an ordinary vessel's own MMSI (a mayday relay from a normal AIS target,
for instance) will almost never be in the SAR range, so it can't be used
directly as the `sar` key or in `sar.<key>.mmsi`. To mirror that kind of
distress call for SAR-style rendering, use a synthesized Signal K uuid
identifier for the `sar` entry instead:

```json
{
  "sar": {
    "urn:mrn:signalk:uuid:b7590868-1d62-47d9-989c-32321b349fb9": {
      "uuid": "urn:mrn:signalk:uuid:b7590868-1d62-47d9-989c-32321b349fb9",
      "notifications": {
        "distress": {
          "value": {
            "method": ["visual", "sound"],
            "state": "emergency",
            "message": "MAYDAY relayed from a vessel outside the SAR MMSI range; mirrored here under a synthesized uuid identifier for SAR-target rendering"
          },
          "timestamp": "2017-04-10T08:34:20Z",
          "$source": "dsc.VHF1"
        }
      }
    }
  }
}
```

Associating that mirrored `sar` entry back with the vessel it actually came
from (e.g. its real MMSI) is left to implementations - for example in the
notification's own `message` text, as above - since neither `sar.json` nor
this patch defines a dedicated cross-reference field for it. This mirroring
is entirely optional: a plugin can just as validly leave the notification
where it originated (`vessels.<context>.notifications.distress`, from the
previous section) and never touch `sar` at all.


## Multiple cases of the same alarm

Should multiple cases of the same alarm occur (eg a gps loses signal, then a second gps loses signal) the alarms are
handled the same as any other multiple values in signalk. However alarms will tend to be re-issued whenever the
underlying data changes.

The servers alarm monitoring processes are expected to be smart enough to know that the anchor alarm is triggered, and
its not necessary to raise a second copy of the same alarm, after all there is only one boat dragging!

This may be handled differently for notifications. It may be useful to know that your gps's are all failing
intermittently, or that . Hence the handling of multiple copies of alarms is an implementation issue, and may vary.

## The key should be unique

If we have an alarm `vessels.self.notifications.navigation.anchor.currentRadius` and we attempt to write another higher
in the same tree at `vessels.self.notifications` it must not replace or remove the existing alarm. Since the
`meta.zones` structure is only valid on signalk leaf values this occurs naturally in most circumstances. But it is
possible to set an alarm value arbitrarily (eg MOB) and care should be taken in implementations that keys do not
overwrite existing paths.
