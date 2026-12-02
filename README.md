# BNet Cash Terminal

**Coin + bill acceptor → USB HID keyboard** firmware for Arduino-compatible boards.

It turns *validated* acceptor pulses into keystrokes (the denomination + **Enter**) that a
PC cash terminal reads as keyboard input. Short noise bursts and static discharge (ESD) are
rejected and reported to the PC as an **anti-static alert** (`0` + **Enter**), so the host can
flag a spark / tamper event instead of crediting phantom money.

Battle-tested on **Leonardo** and **Raspberry Pi Pico**; now also runs on **ESP32-S2** and
**ESP32-S3** with native TinyUSB HID. All acceptor timing, denomination maps, lock/relay logic
and anti-static behavior are preserved across every board.

> 📄 **Companion doc:** [`BUILD.md`](BUILD.md) has the full `arduino-cli` build commands, IDE
> board settings, and the hardware bench-test checklist. This README covers the
> implementation, wiring, features and configuration.

---

## Table of contents

- [Features](#features)
- [Supported boards](#supported-boards)
- [How it works](#how-it-works)
- [Wiring](#wiring)
- [Configuration](#configuration)
- [Serial commands](#serial-commands)
- [What the PC receives](#what-the-pc-receives)
- [Building & flashing](#building--flashing)
- [Bench test](#bench-test)
- [Diagnostics & event log](#diagnostics--event-log)
- [Project layout](#project-layout)
- [Verification status](#verification-status)
- [Hardware safety notes](#hardware-safety-notes)

---

## Features

- **Dual acceptor support** — independent coin and bill pulse pipelines, each with its own
  validation rules.
- **Pulse-width validation** — only genuine acceptor pulses become credit; spikes that are too
  short (or too long, for bills) are rejected as noise/static.
- **Denomination → keystroke mapping** — editable tables convert pulse counts to currency
  values (Philippine peso by default).
- **Anti-static alerts** — missed edges, sub-threshold spikes, and pulses while locked send
  `0` + Enter to the PC, coalesced and rate-limited so a long spark burst can't flood the host.
- **ESD / brownout reset detection** — a boot "magic" in retention memory detects a restart
  that happened *without* a power cycle (a classic ESD symptom) and raises one alert on boot.
- **Lock / unlock** — drive a relay module **or** wire the acceptor inhibit line directly;
  polarity and "on-when-unlocked" behavior are configurable per acceptor.
- **Money is never lost** — bill pulses are counted even while locked and the credit is held,
  then sent once unlocked.
- **PC-friendly bill output** — large bill values are sent in steps of 10, spaced out so a slow
  host can keep up.
- **Serial control + diagnostics + event log** — single-char commands, a diagnostics dump, and
  a 32-entry ring-buffer event log.
- **One sketch, many boards** — all board differences are `#if`-guarded; the AVR/Pico code paths
  are byte-identical to the original.

---

## Supported boards

| Board | Core | Logic level | USB keyboard backend |
|---|---|---|---|
| Leonardo / Micro / Pro Micro | `arduino:avr` | **5 V** | `Keyboard.h` (native USB) |
| Raspberry Pi Pico | `rp2040:rp2040` | **3.3 V** | `Keyboard.h` (native USB) |
| **ESP32-S2** | `esp32:esp32` | **3.3 V only** | TinyUSB `USBHIDKeyboard` |
| **ESP32-S3** | `esp32:esp32` | **3.3 V only** | TinyUSB `USBHIDKeyboard` |

> ⚠️ **ESP32-S2/S3 and Pico are 3.3 V inputs.** If your acceptor outputs 5 V pulses, use a level
> shifter or resistor divider on the coin/bill signal lines. See
> [Hardware safety notes](#hardware-safety-notes).

The sketch **refuses to compile** on an ESP32 chip without native USB HID, or on an S3 left in
*"Hardware CDC and JTAG"* USB mode, with a clear `#error` telling you what to fix.

---

## How it works

### Signal model

Both acceptor pulse outputs are **idle HIGH, pulse LOW** (open-collector / open-drain style).
The firmware enables `INPUT_PULLUP` on each pulse pin and measures the **LOW period** of every
pulse using a `CHANGE` interrupt: the falling edge starts the timer, the rising edge measures
the width and decides accept/reject.

```
Coin acceptor ──pulse──▶ coinPin        (INPUT_PULLUP, CHANGE ISR)
              ◀─inhibit─ inhibitPin ──▶ coin relay / inhibit wire
                                                          ┐
                                                          ├─▶ MCU ──USB HID──▶ PC cash terminal
                                                          ┘
Bill acceptor ──pulse──▶ billPin        (INPUT_PULLUP, CHANGE ISR)
              ◀─inhibit─ billInhibitPin ──▶ bill relay / inhibit wire
```

### Coin pipeline

1. **Falling edge** → record timestamp, mark pulse active.
2. **Rising edge** → compute LOW width, then apply these checks in order:
   - **Missed falling edge** (pin already HIGH again before the ISR ran) → too fast to be a real
     coin → **static alert**.
   - **Locked** → reject + **static alert** (a coin while locked is suspicious).
   - **Settle window** (within 500 ms of a lock/unlock) → reject silently (relay-click noise).
   - **Width < 10 ms** → reject + **static alert** (noise/spark).
   - **Gap < 10 ms** since the last accepted pulse → reject silently (bounce).
   - Otherwise → **accept**, increment the pulse counter.
3. **End of coin** — after a **100 ms** gap with no new pulse, the accumulated count is mapped to
   a denomination and, if unlocked, sent as `value` + Enter.

### Bill pipeline

1. **Debounce** — edges closer than **2 ms** to the previous accepted edge are ignored.
2. **Rising edge** → compute LOW width:
   - **Width < 20 ms** → reject (noise).
   - **Width > 200 ms** → reject (stuck line / long noise burst).
   - Otherwise → **accept**. Bills are counted **even while locked** — real money is never
     discarded.
3. **End of bill** — after a **500 ms** gap (and no pulse currently active), the count is mapped
   to a bill value and added to a pending-credit balance.
4. **Send** — while unlocked, pending credit is sent in **steps of 10**, one chunk every
   **100 ms** (e.g. a ₱50 bill → `10`,`10`,`10`,`10`,`10`). If the bill finished while locked, the
   credit waits until unlock.

### Anti-static alerts

A static alert is queued by the ISR when it sees a missed edge, a sub-threshold coin spike, or a
coin pulse while locked. The main loop drains the queue and sends `0` + Enter to the PC:

- **Coalesced** — spikes within **30 ms** of each other count as one spark.
- **Capped** — at most **10** pending alerts, so a long burst can't flood the host.
- **Rate-limited** — one alert sent every **100 ms**.
- Independent of `DEBUG`, the serial port, and the log buffer — it always works.

### Lock / unlock & settle window

The terminal **boots LOCKED**. `U` unlocks, `L` locks (see [Serial commands](#serial-commands)).
On every lock-state change the firmware drives the inhibit relay/wire, clears the coin counter,
and opens a **500 ms settle window** during which coin pulses are ignored (to swallow the relay
click). **Bill state is deliberately not cleared**, so a bill already feeding is still counted.

### ESD / abnormal-reset detection

A magic value (`0xA5C0FFEE`) is written to retention memory on every boot:

- **Pico (RP2040):** watchdog scratch register `scratch[0]`.
- **ESP32-S2/S3:** `RTC_NOINIT_ATTR` variable (survives every reset, lost only on power-off).

If the magic is *still present* at the next boot, the chip restarted **without losing power** —
a strong ESD/brownout indicator. The firmware flags it, logs `LOG abnormal restart detected`, and
sends one anti-static alert after a **3 s** USB re-enumeration delay. On ESP32 it also logs the
reset cause from `esp_reset_reason()` (see [Diagnostics](#diagnostics--event-log)).

---

## Wiring

### Pin map

Leonardo / Pico keep the **original pins**; ESP32-S2/S3 use safe GPIOs **4–7**:

| Signal | Leonardo / Pico | ESP32-S2 / S3 | Direction | Notes |
|---|---|---|---|---|
| Coin pulse | **1** | **GPIO 4** | input (pull-up) | acceptor pulse output, idle HIGH / pulse LOW |
| Coin inhibit / relay | **2** | **GPIO 5** | output | drives the coin relay module (or inhibit wire) |
| Bill pulse | **3** | **GPIO 6** | input (pull-up) | acceptor pulse output |
| Bill inhibit / relay | **4** | **GPIO 7** | output | drives the bill relay module (or inhibit wire) |

**Why ESP32 uses 4–7:** GPIO 4/5/6/7 are safe on both S2 and S3 (not strapping, USB, flash,
PSRAM, or UART pins) and all support interrupts. **Avoid on ESP32:** GPIO 19/20 (USB D−/D+),
26–32 (SPI flash), 33–37 (octal PSRAM), and strapping pins 0/3/45/46 — note **GPIO3 is a
strapping pin on the S3**, which is why the ESP32 map skips it.

> On **Leonardo**, only pins 0, 1, 2, 3, 7 have external interrupts. The default coin pin (1) and
> bill pin (3) both qualify. If you move the bill pin to a non-interrupt pin, the firmware
> automatically falls back to a **1 kHz timer poll** (AVR Timer0) — no code change needed.

### Logic levels & level shifting

- **Leonardo** is a 5 V board; **Pico / ESP32-S2 / ESP32-S3** are **3.3 V**.
- Acceptor pulse outputs are often 5 V (or 12 V open-collector pulled up to 5 V). On a 3.3 V
  board, **level-shift or divide** the coin/bill pulse lines down to 3.3 V. A simple resistor
  divider (e.g. 10 kΩ / 20 kΩ) or a logic-level shifter works for these slow signals.
- Never feed 5 V into a 3.3 V GPIO.

### Relay vs direct inhibit

Each acceptor's inhibit line can be driven two ways, selected by `COIN_USE_RELAY` /
`BILL_USE_RELAY`:

- **Relay mode (`true`, default):** the pin is always an `OUTPUT`, driven HIGH or LOW to switch a
  relay module that interrupts the acceptor's inhibit/enable line. Polarity is set by
  `*_RELAY_ACTIVE_LOW`; whether "unlocked" means relay ON is set by `*_RELAY_ON_WHEN_UNLOCKED`.
- **Direct-wire mode (`false`):** the acceptor inhibit wire goes straight to the pin. The pin is
  floated (`INPUT`) or pulled `OUTPUT LOW` depending on `*_INHIBIT_ACTIVE_LOW` and the lock state.

> A relay needs a **driven** pin — a floating `INPUT` can never switch it. That is why relay mode
> always uses `OUTPUT`.

---

## Configuration

All tunables are `const` values near the top of [`bnet_arduino.ino`](bnet_arduino.ino). Edit them
to match your acceptors and recompile.

### Coin settings

| Constant | Default | Meaning |
|---|---|---|
| `coinTimeoutMs` | `100` | gap (ms) that marks the end of a coin |
| `minPulseUs` | `10000` (10 ms) | reject coin pulses shorter than this |
| `minGapMs` | `10` | minimum gap between accepted coin pulses |
| `settleMs` | `500` | ignore coin pulses for this long after lock/unlock |

### Bill settings

| Constant | Default | Meaning |
|---|---|---|
| `billTimeoutMs` | `500` | gap (ms) that marks the end of a bill |
| `billMinPulseUs` | `20000` (20 ms) | reject bill pulses shorter than this |
| `billMaxPulseUs` | `200000` (200 ms) | reject bill pulses longer than this |
| `billDebounceUs` | `2000` (2 ms) | ignore edges closer than this |
| `BILL_CHUNK` | `10` | bill credit is sent in steps of this size |
| `BILL_SEND_GAP_MS` | `100` | pause (ms) between each bill chunk |

### Anti-static settings

| Constant | Default | Meaning |
|---|---|---|
| `STATIC_SEND_GAP_MS` | `100` | pause (ms) between each `0` + Enter alert |
| `STATIC_PENDING_MAX` | `10` | max queued alerts (flood cap) |
| `STATIC_COALESCE_MS` | `30` | spikes within this window count as one spark (`0` = off) |
| `BOOT_ALERT_DELAY_MS` | `3000` | wait for USB re-enumeration before the boot alert |

### Relay / inhibit flags

| Constant | Default | Meaning |
|---|---|---|
| `COIN_USE_RELAY` | `true` | coin inhibit drives a relay module |
| `COIN_RELAY_ACTIVE_LOW` | `false` | coin relay ON when pin **HIGH** (`true` = ON when LOW) |
| `COIN_RELAY_ON_WHEN_UNLOCKED` | `true` | `U` turns the coin relay ON |
| `INHIBIT_ACTIVE_LOW` | `true` | direct-wire coin inhibit polarity (relay mode ignores it) |
| `BILL_USE_RELAY` | `true` | bill inhibit drives a relay module |
| `BILL_RELAY_ACTIVE_LOW` | `true` | bill relay ON when pin **LOW** (`false` = ON when HIGH) |
| `BILL_RELAY_ON_WHEN_UNLOCKED` | `true` | `U` turns the bill relay ON |
| `BILL_INHIBIT_ACTIVE_LOW` | `true` | direct-wire bill inhibit polarity (relay mode ignores it) |
| `DEBUG` | `true` | enable the serial event log |

### Denomination maps

Edit `evaluateCoin()` and `evaluateBill()` to match your acceptors' pulse settings (check their
DIP switches / manual). Values are currency units (**Philippine peso** by default).

**Coin** — pulse count equals the value:

| Pulses | Value |
|---|---|
| 1 | ₱1 |
| 5 | ₱5 |
| 10 | ₱10 |
| 20 | ₱20 |

**Bill** — pulse count maps to a note value:

| Pulses | Value |
|---|---|
| 2 | ₱20 |
| 5 | ₱50 |
| 10 | ₱100 |
| 20 | ₱200 |
| 50 | ₱500 |
| 100 | ₱1000 |

Any unmapped count returns `0` (no credit). An unknown **bill** count also logs a warning so you
can fix the mapping or check for noise/wiring problems.

---

## Serial commands

Open the serial monitor at **115200 baud** (on the USB-CDC port when *USB CDC On Boot* is enabled).
Commands are single characters and act instantly:

| Char | Action |
|---|---|
| `U` / `u` | **Unlock** — relays to the "unlocked" state, credit can be sent |
| `L` / `l` | **Lock** — relays to the "locked" state |
| `x` / `X` | Force a **test anti-static alert** → keyboard sends `0` + Enter (no pin needed) |
| `i` / `I` | Print **diagnostics** (ISR counts, glitches, alerts sent, current pin levels) |

---

## What the PC receives

The board enumerates as a **USB HID keyboard**. The host cash terminal just reads keystrokes:

| Event | Keystrokes sent |
|---|---|
| Valid coin (unlocked) | the coin value, e.g. `5` + **Enter** |
| Valid bill (unlocked) | the value in steps of 10, e.g. `50` → `10`+Enter ×5, 100 ms apart |
| Static / ESD detected | `0` + **Enter** |
| Abnormal restart (ESD) | one `0` + **Enter** after the 3 s boot delay |

No credit is sent while locked; bill credit earned while locked is held and sent after unlock.

---

## Building & flashing

Full commands, core installation, IDE **Tools** settings and the negative-test are in
[`BUILD.md`](BUILD.md). Quick reference:

```bash
# arduino-cli requires the sketch folder name to match the .ino name.
mkdir -p /tmp/bnet_arduino && cp bnet_arduino.ino /tmp/bnet_arduino/

# ESP32-S3 (TinyUSB HID + USB-CDC serial)
arduino-cli compile --fqbn esp32:esp32:esp32s3:USBMode=default,CDCOnBoot=cdc /tmp/bnet_arduino

# ESP32-S2 (TinyUSB HID + USB-CDC serial)
arduino-cli compile --fqbn esp32:esp32:esp32s2:CDCOnBoot=cdc /tmp/bnet_arduino

# Leonardo (AVR regression)
arduino-cli compile --fqbn arduino:avr:leonardo /tmp/bnet_arduino

# Pico (RP2040 regression)
arduino-cli compile --fqbn rp2040:rp2040:rpipico /tmp/bnet_arduino
```

Add `--upload -p <PORT>` to flash. **ESP32-S3 must use `USBMode=default` (TinyUSB)** — the
*"Hardware CDC and JTAG"* mode has no HID keyboard and the sketch will `#error` at compile time.

---

## Bench test

A step-by-step hardware checklist (power-on log, `i`/`x` checks, relay clicks, valid/short coin
pulse injection, bill chunking, and an ESD/spark test) is in [`BUILD.md` §5](BUILD.md). Run it on
each physical board with real acceptors before deployment.

---

## Diagnostics & event log

- **`i` command** prints: total coin ISR calls, fast-glitch count, alerts sent, and the current
  coin/bill pin levels.
- **Event log** (`DEBUG = true`): a 32-entry ring buffer records every fall/accept/reject for both
  acceptors. It is drained in `loop()` and never blocks — on AVR, log lines are dropped (not
  queued) when the PC isn't reading the serial port, so logging can't stall the firmware.
- **ESP32 reset reason** is logged at boot (`esp_reset_reason()`): `1`=power-on, `3`=software,
  `5`=int-wdt, `6`=task-wdt, `7`=other-wdt, `9`=brownout, `11`=USB, `12`=JTAG. Anything other than
  `1` after a field session is worth investigating (ESD/brownout suspected).

---

## Project layout

| File | Purpose |
|---|---|
| [`bnet_arduino.ino`](bnet_arduino.ino) | The firmware (single sketch, all boards) |
| [`BUILD.md`](BUILD.md) | Build commands, board settings, wiring, bench-test checklist |
| [`README.md`](README.md) | This document — implementation, wiring, features, configuration |

---

## Verification status

Compile-verified with `arduino-cli` in the development sandbox:

| Target | Result |
|---|---|
| **ESP32-S3** (TinyUSB + CDC, GPIO 4–7) | ✅ compile + link OK |
| **ESP32-S2** (TinyUSB + CDC, GPIO 4–7) | ✅ compile + link OK |
| **Leonardo** (AVR regression, pins 1–4) | ✅ compile + link OK |
| S3 wrong-USB-mode guard | ✅ fails with the intended `#error` |

> **Sandbox note:** GitHub release-asset downloads are blocked in the dev sandbox, so the builds
> used arduino-esp32 **2.0.17** + Espressif **gcc 12.2.0** (S2 used the LX7 gcc 12.2 front-end with
> the S2 headers/libs). The USB/HID/ISR APIs this sketch uses are identical across arduino-esp32
> 2.x / 3.x / 4.x. For final sign-off, run the [`BUILD.md`](BUILD.md) commands against **3.3.13**
> and **4.0.0** on a machine with normal internet access, then do the hardware bench test on each
> board. The Pico path is unchanged by the guards but was not compiled in the sandbox (toolchain
> download blocked).

---

## Hardware safety notes

- **Logic levels:** 3.3 V boards (Pico / ESP32-S2 / ESP32-S3) must not receive 5 V on their GPIOs.
  Level-shift or divide the acceptor pulse lines.
- **Relay drive:** relay modules need a driven `OUTPUT` pin and their own supply; don't power a
  relay coil from a GPIO. Check the module's active-HIGH/active-LOW jumper and set the matching
  `*_RELAY_ACTIVE_LOW` flag.
- **ESD:** the anti-static and abnormal-restart features *detect* sparks; they don't replace good
  grounding, shielding, and TVS/series-resistor protection on the acceptor lines.
- **Acceptor settings:** the denomination maps must match your acceptor's DIP-switch pulse
  configuration, or credits will be wrong. Verify with the `i` diagnostics and the event log.