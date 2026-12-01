# BNet Cash Terminal — Build & Test Guide

Coin + bill acceptor → USB HID keyboard. The firmware validates pulse widths so that
only genuine acceptor pulses become credit, while short bursts / static discharge are
rejected and reported to the PC as an anti-static alert (`0` + Enter).

This sketch now runs on **ESP32-S2** and **ESP32-S3** in addition to the original
**Leonardo / Micro / Pro Micro (AVR)** and **Raspberry Pi Pico (RP2040)** targets.
All acceptor timing, denomination maps, lock/relay logic, serial commands and the
anti-static behavior are unchanged from the battle-tested original.

---

## 1. Supported boards & logic levels

| Board | Core | Logic level | USB keyboard backend |
|---|---|---|---|
| Leonardo / Micro / Pro Micro | `arduino:avr` | **5 V** | `Keyboard.h` (native USB) |
| Raspberry Pi Pico | `rp2040:rp2040` | **3.3 V** | `Keyboard.h` (native USB) |
| **ESP32-S2** | `esp32:esp32` | **3.3 V only** | TinyUSB `USBHIDKeyboard` |
| **ESP32-S3** | `esp32:esp32` | **3.3 V only** | TinyUSB `USBHIDKeyboard` |

> ⚠️ ESP32-S2/S3 and Pico are **3.3 V** inputs. If your acceptor outputs 5 V pulses,
> use a level shifter or divider on the coin/bill signal lines.

---

## 2. Required ESP32 board settings

Set these in the Arduino IDE **Tools** menu (they are encoded in the FQBNs below):

| Setting | ESP32-S3 | ESP32-S2 |
|---|---|---|
| **USB Mode** | `USB-OTG (TinyUSB)` — **required for HID** | always TinyUSB (no option) |
| **USB CDC On Boot** | `Enabled` (serial commands over the same USB cable) | `Enabled` |

- If USB Mode is left at *"Hardware CDC and JTAG"* on the S3, the sketch stops with a
  clear `#error` telling you to switch to TinyUSB (HID is not available in that mode).
- With **USB CDC On Boot = Enabled**, `Serial` (the `L`/`U`/`x`/`i` commands and logs)
  appears on the same native USB port as the keyboard. With it **Disabled**, `Serial`
  is on UART0 (GPIO43/44) and the keyboard still works on native USB.

---

## 3. Build with arduino-cli

> **Sketch folder name:** arduino-cli requires the folder name to match the `.ino`
> name. This repo is `BNet-Cash-Terminal-Arduino` but the sketch is `bnet_arduino.ino`,
> so compile from a matching folder (non-destructive):
> ```bash
> mkdir -p /tmp/bnet_arduino && cp bnet_arduino.ino /tmp/bnet_arduino/
> ```
> Then use `/tmp/bnet_arduino` as the sketch path below (or rename your local copy).

### 3.1 Install the cores

```bash
# ESP32 (S2/S3) — latest stable. Pin @3.3.13 if you prefer the 3.x line.
arduino-cli core update-index \
  --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core install esp32:esp32 \
  --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json

# AVR (Leonardo) — regression target
arduino-cli core install arduino:avr

# RP2040 (Pico) — regression target
arduino-cli core update-index \
  --additional-urls https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
arduino-cli core install rp2040:rp2040 \
  --additional-urls https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
```

### 3.2 Compile per target

```bash
# ESP32-S3  (TinyUSB HID keyboard + USB-CDC serial)
arduino-cli compile --fqbn esp32:esp32:esp32s3:USBMode=default,CDCOnBoot=cdc /tmp/bnet_arduino

# ESP32-S2  (TinyUSB HID keyboard + USB-CDC serial)
arduino-cli compile --fqbn esp32:esp32:esp32s2:CDCOnBoot=cdc /tmp/bnet_arduino

# Leonardo  (regression — must still build)
arduino-cli compile --fqbn arduino:avr:leonardo /tmp/bnet_arduino

# Pico      (regression — must still build)
arduino-cli compile --fqbn rp2040:rp2040:rpipico /tmp/bnet_arduino
```

Add `--upload -p <PORT>` to flash, e.g.
`arduino-cli compile --upload -p /dev/ttyACM0 --fqbn esp32:esp32:esp32s3:USBMode=default,CDCOnBoot=cdc /tmp/bnet_arduino`.

### 3.3 Negative test (guard works)

Compiling the S3 with the wrong USB mode must fail with a clear message:

```bash
arduino-cli compile --fqbn esp32:esp32:esp32s3:USBMode=hwcdc,CDCOnBoot=cdc /tmp/bnet_arduino
# → error: #error "BNet: set USB Mode to USB-OTG (TinyUSB). Hardware CDC/JTAG mode has no HID keyboard."
```

---

## 4. Wiring (ESP32-S2 / S3)

Same pin numbers as the Pico wiring — all four are plain GPIOs and interrupt-capable:

| Signal | GPIO | Notes |
|---|---|---|
| Coin pulse | **1** | acceptor pulse output (idle HIGH, pulse LOW) |
| Coin inhibit / relay | **2** | drives the coin relay module |
| Bill pulse | **3** | acceptor pulse output |
| Bill inhibit / relay | **4** | drives the bill relay module |

**Avoid on ESP32-S2/S3:** GPIO **19/20** (USB D−/D+), GPIO **26–32** (SPI flash),
GPIO **0/45/46** (strapping). GPIO 1–4 are safe on both chips.

---

## 5. Serial commands & bench test

Open the serial monitor at **115200 baud** (on the USB-CDC port when CDC On Boot is enabled).

| Char | Action |
|---|---|
| `U` / `u` | Unlock (relays to "unlocked" state) |
| `L` / `l` | Lock |
| `x` / `X` | Force a test anti-static alert → keyboard sends `0` + Enter |
| `i` / `I` | Print diagnostics (ISR counts, glitches, alerts sent, pin levels) |

**Bench checklist (per board):**
1. Power on → serial shows `LOG ready` and `LOG reset reason: 1` (power-on).
2. `i` → coin/bill pins read HIGH (idle), counters at 0.
3. `x` → PC receives `0` + Enter (keyboard path works).
4. `U` then `L` → relays click; `LOG state: UNLOCKED` / `LOCKED`.
5. Unlock, inject a valid coin pulse (≥10 ms LOW) on GPIO1 → after the 100 ms gap the
   PC receives the denomination (1/5/10/20) + Enter.
6. Inject a short spike (<10 ms) on GPIO1 → PC receives `0` + Enter (static alert).
7. Inject valid bill pulses (20–200 ms LOW) on GPIO3 → PC receives the bill value in
   steps of 10 (e.g. 50 → `10`,`10`,`10`,`10`,`10`).
8. ESD / spark near the wiring → static alert, or an abnormal-restart alert on reboot
   (`LOG abnormal restart detected`).

---

## 6. What changed for ESP32 (all `#if`-guarded; AVR/Pico unchanged)

- **Keyboard backend:** `USBHIDKeyboard Keyboard;` + `USB.begin()` (TinyUSB). Same
  `write()/print()/KEY_RETURN` call sites. Clear `#error` for non-USB ESP32 chips or
  the wrong S3 USB mode.
- **ISR safety:** `IRAM_ATTR` on `coinISR`, `billISR`, `logEvent`, `queueStaticAlert`
  (ESP32 ISR code must stay in RAM). `queueStaticAlert` drops `inline` on ESP32 only —
  `inline` + `IRAM_ATTR` misplaces the Xtensa literal pool (`l32r` relocation error).
- **ESD-reset detection:** `RTC_NOINIT_ATTR` magic (same idea as the Pico watchdog
  scratch register) + `esp_reset_reason()` logged at boot.
- **LED:** `#ifdef LED_BUILTIN` guard (S2/S3 devkits use an onboard RGB LED).
- Pins, timings, thresholds, denomination maps, lock/relay logic: **unchanged**.

---

## 7. Verification status

Compile-verified with arduino-cli in the development sandbox:

| Target | Result |
|---|---|
| **ESP32-S3** (TinyUSB + CDC) | ✅ compile + link OK |
| **ESP32-S2** (TinyUSB + CDC) | ✅ compile + link OK |
| **Leonardo** (AVR regression) | ✅ compile + link OK |
| S3 wrong-USB-mode guard | ✅ fails with the intended `#error` |

> **Sandbox note:** GitHub release-asset downloads are blocked in this sandbox, so the
> builds above used arduino-esp32 **2.0.17** + Espressif **gcc 12.2.0** (S2 used the
> LX7 gcc 12.2 front-end with the S2 headers/libs). The USB/HID/ISR APIs this sketch
> uses are identical across arduino-esp32 2.x / 3.x / 4.x. For a final sign-off, run
> the §3 commands on a machine with normal internet access against **3.3.13** and
> **4.0.0**, and do the §5 hardware bench test (real acceptors + ESD) on each board.