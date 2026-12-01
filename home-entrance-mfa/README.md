# Home entrance MFA: any 2 of 5 factors

Code for the post **[Building My Own Home Entrance System - Secure, Custom and Cheap](https://yuweiss.dev/home-assistant-access-control-mfa/)** on yuweiss.dev.

A front-door entrance system where **any two of five factors** unlock a smart lock: phone (WiFi), face (Frigate), RFID card, PIN, and fingerprint. The panel at the door is an ESPHome **sensor hub with no relay**. It only reports what it reads, and Home Assistant makes every decision.

## Files

| Path | What it is | Where it goes |
|---|---|---|
| `esphome/entrance-mfa.yaml` | The panel firmware: Wiegand keypad and RFID reader, Grow R503 fingerprint, LED and buzzer feedback, events to HA | your ESPHome config folder |
| `esphome/common.yaml` | WiFi, API encryption, OTA, web server with auth | next to it |
| `esphome/secrets.yaml.example` | Template for the device's own secrets | copy to `secrets.yaml` |
| `esphome/docs/KEYPAD-SETUP.md` | Putting the A6-MF-W into Wiegand reader mode | keypad programming |
| `home-assistant/packages/entrance_mfa.yaml` | **The engine**: factor window, 2-of-5 rule, guest codes, brute-force lockout, auto re-lock, audit events. It holds no names or credentials. | `config/packages/` |
| `home-assistant/packages/entrance_people.example.yaml` | Who lives here: fingerprint slots, face names, presence sensors | rename to `entrance_people.yaml` |
| `home-assistant/packages/secrets.yaml.example` | PIN and card maps | copy to `packages/secrets.yaml` (git-ignored) |
| `home-assistant/packages/entrance_guests/` | One file per guest: an on/off switch, a condition (any template) and a use limit | `config/packages/entrance_guests/` |
| `home-assistant/packages/entrance_bell.yaml` | Double-press the keypad's bell key to lock the door on your way out | `config/packages/` |

The engine needs packages enabled (`homeassistant: packages: !include_dir_named packages`). To reuse it, change only the three "wiring" entities named in its header: your lock, your door contact and your Frigate camera.

## Notes
- Copied from the author's working setup. Household names were replaced with `me` and `partner`, and no credentials are included.
- The pin map, with wire colours, is at the top of `esphome/entrance-mfa.yaml`. The parts list is in the blog post.
