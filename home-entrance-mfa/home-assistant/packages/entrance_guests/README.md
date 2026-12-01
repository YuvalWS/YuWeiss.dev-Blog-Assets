# Guest codes

A guest code is a PIN or an RFID card that opens the front door **on its own**, for someone who
doesn't live here: a cleaner, a plumber, a babysitter. The MFA engine
(`packages/entrance_mfa.yaml`) does all the checking. This folder only says who the guests are:
one file per guest.

## What a guest is

A key starting with `guest_` - say `guest_cleaner` - ties three entities together, all defined in
`guest_cleaner.yaml`:

| Entity | Role |
|---|---|
| `input_boolean.entrance_guest_cleaner` | On/off. Its name is the guest's name in the logbook and the Telegram report. |
| `binary_sensor.entrance_guest_cleaner` | The condition: on while the guest is allowed in. Any template. Its optional `maximum` attribute is the limit. |
| `input_number.entrance_guest_cleaner` | How many times the code opened the door. |

The codes themselves are credentials, so they live in `packages/secrets.yaml`, in the same maps as
the family's:

```yaml
entrance_pins: '{"123456": "me", "482913": "guest_cleaner"}'
entrance_cards: '{"1739313143": "me", "2201334455": "guest_cleaner"}'
```

That file sits next to the packages that read it, and git ignores it: `packages/.gitignore` says
so, in that folder and not only in the repository's root `.gitignore`, so the rule goes with the
packages if they are ever moved. `packages/secrets.yaml.example` is the template to copy. Home
Assistant reads a `!secret` from the closest `secrets.yaml` - the packages' folder first, then the
root - so a key defined in both is taken from this one: move a key here, don't copy it.

A guest code is refused when the guest is switched off, not allowed right now, or out of uses - and
also when the factor itself is switched off (`input_boolean.entrance_factor_pin` / `_tag`) or locked
out, or when any of the three entities is missing or broken. Everything fails closed.

Because a guest code opens the door on its own, guessing one is what the engine's brute-force
lockout is for: five PINs, or five cards, that belong to nobody - none more than ten minutes after
the one before - lock that factor out for an hour, guests' codes included, and the phones are told
(`Entrance: alert when a factor is locked out`, with an **End it now** button). A guest's own code
refused out of hours is not a guess, and does not count.

Only a door the code actually opened counts as a use. A code presented at a door that was
already unlocked is reported, but costs the guest nothing.

## Adding a guest

1. Copy `guest_example.yaml` to `guest_<name>.yaml` - lowercase, underscores.
2. Replace `example` / `Example` with the name everywhere in it: the three entity keys, the
   three names and `default_entity_id`.
3. Write the condition, and set or remove its `maximum` attribute.
4. Map the guest's PIN (6 digits or more) and/or card number to `guest_<name>` in
   `packages/secrets.yaml`. To read a card's number, turn on Card Enrollment Mode and scan it: it
   appears on `sensor.entrance_last_scanned_card`.
5. **Developer Tools → YAML → All YAML configuration.** A reload, never a restart.
6. Switch the guest on - a new guest starts off.
7. Decide whether the file goes into git. The Pi's autocommit stages only files git already tracks
   (plus root YAML, `www/`, `esphome/` and some `.storage`), so a new file here stays local until
   you commit it. It holds a name and a schedule, never a code - worth weighing if the repository
   is public.

## Conditions

The condition sensor's `state:` says when the guest is allowed in. Anything a template can
express works; one that uses
`now()` is re-evaluated at least once a minute.

```yaml
# Until an end date (local time)
state: "{{ now() < '2026-10-15 18:00' | as_datetime | as_local }}"

# Between two dates
state: >-
  {{ '2026-10-01' | as_datetime | as_local <= now()
     < '2026-10-08' | as_datetime | as_local }}

# Every Tuesday, 08:00-13:00 (isoweekday: Monday 1 ... Sunday 7)
state: "{{ now().isoweekday() == 2 and today_at('08:00') <= now() < today_at('13:00') }}"

# Sundays and Wednesdays, 16:00-20:00
state: "{{ now().isoweekday() in [7, 3] and today_at('16:00') <= now() < today_at('20:00') }}"

# Only while one of us is home - is_family_home, not is_anybody_home, which counts guests too
state: "{{ is_state('binary_sensor.is_family_home', 'on') }}"

# Always - `maximum` is the only limit
state: "true"
```

Shabbat and chagim are up to each guest's condition: the engine does not refuse guest codes on
Shabbat. A weekday condition knows nothing about a chag that falls on that weekday, so for a guest
who must not come then, add
`is_state('binary_sensor.jewish_calendar_issur_melacha_in_effect', 'off') and ...` to it.

## Limits

`maximum`, an attribute of the condition sensor, is the number of times the code may open the
door. **For no limit, leave `maximum` out** - the tally still counts every use. A high cap "for
safety" buys little:
every use is already reported with a photo, and a cap nobody remembers locks the cleaner out on
some Tuesday morning. Use `maximum` where it means something - a plumber who needs two visits, a
one-off delivery.

When the last allowed use opens the door, the Telegram report says "the last one", and
`Entrance: alert when a guest code is used up` tells the phones, with an **Allow N more** button
that sets the tally back to 0.

## Day to day

- **Switch a guest off or on** with its switch.
- **Reuse a spent code** by setting its tally (`input_number.entrance_guest_<name>`) back to 0: the
  button on the used-up alert, or the number itself on the dashboard.
- **Change a condition or a limit** by editing the file and reloading all YAML.
- **Nothing expires away.** A guest past its end date or out of uses stays defined - refused -
  until you change it or delete it.

## Deleting a guest

Delete `guest_<name>.yaml`, remove the guest's codes from `packages/secrets.yaml`, and reload all YAML.
All three entities disappear completely:

- the switch and the tally are YAML helpers, which Home Assistant removes from the entity
  registry once their YAML is gone;
- the condition sensor has **no `unique_id`, on purpose**, so it is never in the entity registry at
  all. A template entity *with* a `unique_id` outlives its YAML as an orphaned "no longer
  provided" entry in Settings → Entities, until somebody deletes it there by hand.
  `default_entity_id` is what pins its entity id instead.

A code left behind in `packages/secrets.yaml` is harmless: it maps to a guest that no longer exists, so it
is refused ("there is no such guest").

To bring a guest back, if its file was ever committed, git has it: `git log -- packages/entrance_guests/`.

## What gets reported

Every guest outcome - the door opened, it was already unlocked, the code was refused (and why), or
the lock failed - goes out on the `entrance_access` event with `guest: true`.
`Entrance: report guest code use` in `automations.yaml` turns each one into a Telegram report, and
every report says something about both pictures, whether it could get them or not:

1. **The doorbell camera's picture comes first.** The moment the report starts, Frigate's full-size
   frame of the doorbell (`camera.front_door_frigate`) is saved to a file of its own under
   `/media/camera_snapshots/` and goes out with the report as its caption; if Frigate has none, the
   Reolink (`camera.front_door_fluent`) is asked and the caption says so. The name is never reused.
   A camera that has nothing to send (privacy mode, offline) makes `camera.snapshot` return without
   an error and without a file, and a reused name would then send the last visitor's face under this
   visit's caption. With a name of its own, no file means no picture. Both pictures go through
   `script.telegram_send_camera_photo`.
2. **Frigate's picture of the person follows** - the clearest frame it kept of them, cropped to the
   person (Frigate has no face-only picture; this is the closest). It is fetched as the report goes
   out and never kept in a file. It goes only while Frigate is tracking someone at the door
   (`binary_sensor.front_door_frigate_person_occupancy` on): otherwise the last frame it holds could
   be anybody, hours ago.
3. **A picture that cannot be had is never skipped.** A line goes out in its place, saying why: each
   camera's state and that its snapshot could not be taken or sent; Frigate seeing nobody, not
   answering (with what its sensor reports), or tracking someone but not serving the picture. The
   automation's trace holds the error itself.
4. **When Telegram takes nothing at all,** the report goes to the phones instead (`notify.both`,
   "Telegram is not answering").

The snapshots stay in `/media/camera_snapshots/`, one small file per report: they show under Media
in Home Assistant, and they are the record of who came. Nothing deletes them - clear out the old
ones now and then.

## Guests and the alarm

A guest code that lets somebody in also switches `input_boolean.guest_present` on. While it is on,
the house counts as occupied (`binary_sensor.is_anybody_home`), and the alarm ignores the door and
the windows - but the silverware closet stays armed, as does any sensor whose trigger in
`Alarm Away Trigger` has the ID `guarded`.
The alarm's mode never follows a guest, only us: it arms when the last of us leaves and disarms
when one of us comes back, so vacation mode survives a plant-waterer's visit.

It switches off when the guest locks up behind them with the bell key's double press while none
of us is home, and every morning at 05:00 while one of us is. While none of us is home the door
also locks itself 30 seconds after it is shut (`Lock: Re-lock after entry`, not on Shabbat), so the
double press counts only within those 30 seconds - after that it finds the door locked already, and
changes nothing. A guest who leaves without the
double press while we're out is caught by "Alarm: ask whether the guest has left", which asks the
phones once the last of us has left, or after four hours - one tap on **They left** clears it.

## Dashboard

Built-in cards can't list entities by pattern, so the guest list uses
[auto-entities](https://github.com/thomasloven/lovelace-auto-entities) from HACS. Every guest file
shows up after a reload, and drops out when it is deleted:

```yaml
type: custom:auto-entities
card:
  type: entities
  title: Guest codes
show_empty: false
filter:
  template: >-
    {%- set ns = namespace(rows=[]) -%}
    {%- for g in states.input_boolean
         | selectattr('object_id', 'match', 'entrance_guest_')
         | sort(attribute='name') -%}
      {%- set limit = state_attr('binary_sensor.' ~ g.object_id, 'maximum') | int(none) -%}
      {%- set ns.rows = ns.rows + [
            {'type': 'section', 'label': g.name},
            {'entity': g.entity_id, 'name': 'Enabled'},
            {'entity': 'binary_sensor.' ~ g.object_id, 'name': 'Allowed now'},
            {'entity': 'input_number.' ~ g.object_id,
             'name': 'Uses' ~ ((' (limit ' ~ limit ~ ')') if limit is not none else '')}
          ] -%}
    {%- endfor -%}
    {{ ns.rows }}
```

The template ends with one finished list, on purpose. A template that prints a dict after each
guest is not a list to Home Assistant: the card receives it as a string of text, splits it at every
space and comma, gets nonsense instead of entities, and hides itself without a word. When the card
shows nothing, paste the template into Developer Tools > Template - what it prints must start
with `[`.

The switches that gate every code, guests' included, and the lockouts fit a plain built-in card.
A running lockout shows the time it has left; cancel it to end the lockout early.

```yaml
type: entities
title: Entrance
entities:
  - input_boolean.entrance_factor_wifi
  - input_boolean.entrance_factor_face
  - input_boolean.entrance_factor_tag
  - input_boolean.entrance_factor_pin
  - input_boolean.entrance_factor_finger
  - timer.entrance_lockout_tag
  - timer.entrance_lockout_pin
  - timer.entrance_lockout_finger
  - input_boolean.entrance_bell_lock
  - input_boolean.guest_present
```
