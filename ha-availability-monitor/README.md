# Home Assistant availability monitor

The full package behind the post
[Unavailable Devices Alert for Home Assistant](https://yuweiss.dev/home-assistant-unavailable-devices-alert/)
(link goes live when the post is published).

| File | What it is |
|---|---|
| [`availability_monitor.yaml`](availability_monitor.yaml) | The whole monitor: a trigger-based template sensor that polls once a minute, and the automation that sends and clears one notification per outage. |

## Install

1. Enable packages in `configuration.yaml` if you have not already:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. Drop `availability_monitor.yaml` into the `packages/` folder.
3. Replace `notify.mobile_app_your_phone` with your own notify service
   (Developer tools > Actions lists the `notify.mobile_app_*` ones).
4. Check configuration, then restart Home Assistant (a template entity added by a package needs a
   reload of template entities at minimum).
5. Create the labels you want in Settings > Areas, labels & zones > Labels. A label that does not
   exist yet simply matches nothing, so the monitor works before you create any of them.

| Label | Put it on | Effect |
|---|---|---|
| `mon:ignore` | a device or an entity | never watched |
| `mon:watch` | entities of a device | watch only those entities, ignore the device's others |
| `mon:instant` | a device | alert after about 1 minute down |
| `mon:5min` | a device | alert after about 5 minutes down |
| `mon:1h` | a device | alert after about 1 hour down |
| none | a device | alert after the default, 2 hours |

Precedence: `mon:ignore` > `mon:watch` > tier label > default. Tolerances live in the `variables:`
block at the top of the template sensor.

`sensor.unavailable_devices` shows what is currently down past its tolerance, with the entities
and the time each device went down.
