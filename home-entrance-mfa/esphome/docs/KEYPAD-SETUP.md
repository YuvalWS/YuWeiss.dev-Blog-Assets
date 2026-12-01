# A6-MF-W setup

Out of the box the A6-MF-W is a **standalone access controller**: it stores its own users and
drives its own relay. That is not what we want. We want it to be a **dumb Wiegand reader** that
forwards every card and key press to the ESP32 and lets Home Assistant decide.

Full command reference: [`resources/A6-MF-W/A6-MF-W-manual.md`](../resources/A6-MF-W/A6-MF-W-manual.md).

## Do this in order

Power the reader (10–24 V). Enter programming mode with `*` `<admin code>` `#` — the factory
default admin code is **`123456`** and the red LED shines when you are in. Exit with `*`.

### 1. Change the admin code first

```
*123456#   0# <new code># <new code>#   *
```

Pick your own 6 digits. **Write the new code down somewhere durable; there is no recovery short
of a factory reset.**

#### Why bother, when the reader holds nothing worth stealing?

You are right that in Wiegand reader mode there is no user database in there to protect. The
reason is **denial of service, not theft** — and it is not hypothetical, because this keypad is
bolted to the outside of your house and `123456` is the first thing anyone tries.

With the default code, someone standing at your door can type:

- **`6# 6#`** — back to access control mode. D0/D1 revert to *inputs* and the reader stops
  transmitting. Your PIN and RFID factors go dead **silently**, with no visible damage and no
  broken part to find. If you were relying on those two to get in, you are now locked out of
  your own house and the cause is invisible.
- **`92# 6#`** — turn off the reader's built-in anti-tamper alarm, quietly, in advance.
- **`2# 0000#`** — wipe users. **`91# … #`** — install an admin super code.

None of that opens the door. The relay wires are disconnected, so the architecture holds
exactly as designed. It is vandalism and lockout, not a break-in.

But it costs ten seconds to prevent, and there is one case where it stops being harmless: **if
you ever reconnect the relay wires "just to test something"**, the default admin code becomes a
real door-opening vector, and `91#` gives an attacker a code that works regardless of the
access mode you set.

Worth pairing with a Home Assistant alert: if this device produces no card or key events for
several days, something changed. That is how you would catch the `6# 6#` attack, which is
otherwise indistinguishable from a dead reader.

### 2. Switch to Wiegand reader mode

```
*<admin>#   6# 7#   *
```

This is the important one. From here the reader:

- emits every card read and every key press on D0/D1 instead of matching them internally,
- stops driving its own green LED and buzzer, and hands them to the brown and yellow wires.

To go back to standalone access control mode: `6# 6#`.

### 3. Set the PIN output format to 8-bit

```
*<admin>#   8# 8 #   *
```

Default is 4-bit. **8-bit is strictly better here**: each key is sent as its low nibble plus
the bitwise inverse of that nibble in the high nibble, and ESPHome verifies that relationship
before accepting the key. A corrupted frame on a long cable run gets dropped instead of
silently becoming a wrong digit.

ESPHome maps the values to `0123456789*#` — the same order the reader uses, so no translation
is needed.

Do **not** use `8# 10 #` (10-digit virtual card number). That mode makes the reader emit a PIN
as if it were a card, which would collide with real card reads in `on_tag`.

### 4. Leave the card format at the 34-bit default

**Confirmed working on this unit (2026-08-25).** The reader's 34-bit framing passes ESPHome's
parity check, so no change is needed:

```
[I][wiegand]: Wiegand raw frame: 34 bits, value 0xCF579FEE
[D][wiegand]: received 34-bit tag: 1739313143
```

The `received ... tag` line is the one that matters — the raw line appears whether or not the
frame decodes. If on some other reader you get the raw line but no tag line, or a parity
warning, drop to 26-bit, which is the most universally implemented format:

```
*<admin>#   7# 26#   *      (EM cards)
*<admin>#   8# 26#   *      (Mifare cards)
```

Note the `8#` overload: followed by 4, 8 or 10 it sets the *PIN* format; followed by 26–44 it
sets the *Mifare card* format. The reader disambiguates by the value.

### 5. Enable the built-in anti-tamper alarm

```
*<admin>#   92# 7#   *
```

Off by default. This is the reader's own case-open switch, independent of the enclosure tamper
switch on GPIO27 — the two are complementary, and this one costs nothing.

### 6. Leave the reader's sounds ENABLED

> **Correction.** An earlier version of this guide said to run `92# 0#` to stop double-beeping.
> **Do not.** `92# 0#` gates the buzzer *hardware*, not just the reader's internal trigger — with
> it off, pulling the yellow wire low does nothing either and the device goes completely silent.
> If you have already run it, restore with:
>
> ```
> *<admin>#   92# 1#   *
> ```

The double-beep it was meant to cure came from the firmware, not the reader: `key_collector`
fires `on_progress` a second time when it clears the buffer after a completed entry, so pressing
`#` chirped once for the result and once for the clear. Fixed in `entrance-mfa.yaml` by beeping
only when a digit was actually added.

Whether this reader also beeps on its own in Wiegand reader mode is easy to settle: turn
**Buzzer: Key Presses** off in Home Assistant and press a key. Silence means the ESP32 owns all
the audio. A remaining beep is the reader's own, and only then is `92# 0#` worth considering —
at the cost of every other sound.

| | |
|---|---|
| Sounds off (**silences the yellow wire too**) | `92# 0#` |
| Sounds on (default) | `92# 1#` |
| Red LED off | `92# 2#` |
| Keypad backlight off | `92# 4#` |

## What you should NOT do

- **Do not add users to the reader.** In Wiegand reader mode they are ignored anyway, but
  leaving them there means a later accidental `6# 6#` turns the box back into a working
  standalone door opener with unknown credentials in it.
- **Do not connect the relay wires** (orange / purple / blue). The panel must never be able to open the door itself.
- **Do not use the anti-duress user feature.** Duress handling belongs in Home Assistant, where
  it can notify you rather than just sounding a local alarm.

## Factory reset, if you lock yourself out

Power off. Connect the yellow wire to the negative pole. Hold that connection, power on,
release after two beeps. The LED alternates red and green; swipe the admin card twice for a
long beep. **This resets settings but does not delete user data** — follow it with `2# 0000 #`
in programming mode to clear users.
