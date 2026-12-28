# Laser Timer Firmware v2 — Technical Reference

Source-verified against the v2 TX/RX sketches on this branch. Product README
covers intent; this file is the protocol and state-machine reference.

## 1. Directory layout

```
firmware/
  common/radio_protocol_v2.h          # canonical copy (not on the Arduino include path)
  transmitter/laser_timer_v2_tx/
    laser_timer_v2_tx.ino             # setup/loop; constructs LCD at I2C 0x27
    src/macros_laser_timer_v2_tx.h
    src/functions_laser_timer_v2_tx.h # all TX logic (header-implemented)
    src/radio_protocol_v2.h           # compile-time copy
  receiver/laser_timer_v2_rx/
    laser_timer_v2_rx.ino             # setup/loop
    src/functions_laser_timer_v2_rx.h # gate/timer/radio core
    src/menu_rx.{h,cpp}               # table-driven menu
    src/display_rx.{h,cpp}
    src/encoder_rx.{h,cpp}
    src/settings_rx.{h,cpp}           # EEPROM
    src/macros_laser_timer_v2_rx.h
    src/radio_protocol_v2.h
```

Arduino IDE expects each sketch opened from its folder. `#include "src/..."`
resolves next to the `.ino`. The three `radio_protocol_v2.h` files are identical
today; editing only `firmware/common/` does not change the build.

`functions_laser_timer_v2_rx.h` and `functions_laser_timer_v2_tx.h` **define**
functions and globals. The include guard does not make a second include safe.
Only the `.ino` includes them. Another `.cpp` should `extern`-declare symbols
the way `menu_rx.cpp` does.

## 2. Radio protocol (`radio_protocol_v2.h`)

### Packet

```c
struct __attribute__((packed)) RadioPacket {
  uint8_t magic;  // RADIO_MAGIC 0xA5
  uint8_t cmd;
};
```

Fixed payload size is `sizeof(RadioPacket)` (2 bytes). CRC-16, channel 108,
250 kbps, PA high after init.

### Commands

| Value | Name | Direction | Role |
|------:|------|-----------|------|
| `1` | `CMD_GATE1_OPEN` | TX → RX | Start / keep timing (beam broken at gate 1) |
| `2` | `CMD_GATE1_CLOSED` | TX → RX | Gate 1 beam restored (single packet, not a burst) |
| `3` | `CMD_GATE2_CLOSED` | RX → TX | Finish crossed; TX shows complete (single packet) |
| `0xFF` | `CMD_PING` | TX → RX | Pairing attempt and idle heartbeat |

`CMD_GATE1_CLOSED` only clears `gate1_opened` on RX. It does not stop or restart
the clock. RX never sends or handles `CMD_GATE2_CLOSED` locally.

### Addresses and pipes

Both sketches define `const byte addresses[][6] = {"00001", "00002"};`

| Index | Address | Macro | Use |
|------:|---------|-------|-----|
| `[0]` | `"00001"` | `RADIO_RX_SEND_PIPE` (0) | RX → TX return (finish) |
| `[1]` | `"00002"` | `RADIO_TX_SEND_PIPE` (1) | TX → RX primary (gate 1, ping) |

Listen/write pairing that must stay matched:

- TX writes primary with `openWritingPipe(addresses[RADIO_TX_SEND_PIPE])` (`00002`).
- RX listens with `openReadingPipe(0, addresses[RADIO_TX_SEND_PIPE])` — **hardware pipe 0**, address `00002`.
- RX finish uses `sendToTransmitter` → pipe index `RADIO_RX_SEND_PIPE` (`00001`).
- TX return listen: `openReadingPipe(0, addresses[RADIO_RX_SEND_PIPE])` — hardware pipe 0, address `00001`.

### Radio constants

| Constant | Value | Meaning |
|----------|------:|---------|
| `RADIO_CHANNEL` | 108 | nRF24 channel |
| `RADIO_HEARTBEAT_MS` | 500 | TX ping interval when idle and beam restored |
| `RADIO_LINK_TIMEOUT_MS` | 2000 | RX “No TX signal” / menu “No link” window |
| `RADIO_GATE_REPEAT_MS` | 50 | TX re-sends `GATE1_OPEN` while beam held and `txTimerRunning` |
| `RADIO_DISPLAY_MS` | 10 | RX live-time LCD refresh |
| `RADIO_GATE_BURST_COUNT` | 3 | Leading `GATE1_OPEN` sends before the trailing send |
| `RADIO_POWER_SETTLE_MS` | 500 | Delay after driving `A0` high |
| `RADIO_PAIR_RETRY_MS` | 100 | TX pairing retry delay |
| `RADIO_PAIR_OK_MS` | 1500 | Pairing success splash |

### `initRadio` / send helpers

`initRadio`: `begin()` → PA min → 250 kbps → channel 108 → `setAutoAck(true)` →
`setRetries(5, 15)` → CRC-16 → fixed payload → PA high. In RF24 those retry
arguments are **delay in 250 µs steps**, then **retry count**: 5 × 250 µs =
1250 µs between attempts, and 15 retries. That is not “5 retries of 15 ms”.
Does **not** call `enableDynamicAck()`. RF24 `IRQ` is not wired on the PCB.

`sendGateOpenBurst` runs synchronously inside `Sense_Gate1` (four writes). The
first three use `requireAck=false` (one auto-ack transaction each: `TX_DS` or
`MAX_RT`, 15 retries at 1250 µs). The trailing write uses `requireAck=true`
and can loop 10 times with `delay(2)` between failures. That call does **not**
use the retry window; see the ack pitfalls for the stock-library timeout and
why a start edge still stalls the TX loop.

`sendPacketOnPipe(..., requireAck)`:

- `stopListening`, `openWritingPipe`, `flush_tx`
- Attempts: 10 if `requireAck`, else 1
- `radio.write(&pkt, sizeof(pkt), requireAck)` — the third RF24 argument is
  **`multicast`**, not “please ACK” (see pitfalls)

`sendGateOpenBurst`: three `CMD_GATE1_OPEN` with `requireAck=false`, then one
with `requireAck=true`. Combined with the multicast polarity, that is **not**
“three no-ACK then one ACK”.

## 3. Operating runbook (LCD + packets)

Power **RX first**, then TX. LCD **row 0 is the top line**, row 1 is the bottom
line. Idle `Ready` / `No TX signal` / `Align laser` print on the **bottom** row;
live time (`N.NNs`) prints on the **top** row.

Typical screens:

| Step | TX LCD | RX LCD | Radio |
|------|--------|--------|-------|
| Boot splash 3 s | `LASER TIMER TX` / `Created by CS` | `LASER TIMER RX` / `Created by CS` | none |
| Pairing | `Pairing...` / `Waiting for link` | same | TX calls `sendPacket(CMD_PING, true)`, then `delay(100)` only if that call returned false. One attempt is not 100 ms; see ack pitfalls |
| Link | `Link OK!` / `Connected`, held 1.5 s by `delay(RADIO_PAIR_OK_MS)` | success text is drawn, then replaced **before `loop()` returns** by the idle bottom row (`Ready`, `Align laser`, or `No TX signal`) | RX accepts **any** `magic==0xA5` packet |
| Idle | `Pass laser` art, or `Gate 1 crossed` / `Align laser` if D2 is already HIGH | bottom `Ready` (or `No TX signal` / `Align laser`) | TX `CMD_PING` every 500 ms **only if** beam restored and not running |
| Arm Stopwatch | unchanged | `Starting...` painted, then replaced on the next loop (live time if counting, otherwise idle). The 300 ms flag does not hold the text | RX `flush_rx()` (can drop an in-flight open) |
| Gate 1 break | `Timer counting` / `Waiting gate 2` | live `N.NNs` on row 0 | `sendGateOpenBurst`; repeats `GATE1_OPEN` every 50 ms while held |
| Gate 1 restore (run still live) | still counting | still counting | single `CMD_GATE1_CLOSED` |
| Gate 1 re-break during count | another burst + counting screen | clock **does not** restart (`gate2.timer_state` already `ON`) | extra `GATE1_OPEN` packets |
| Gate 2 break | after RX notify: `Timer complete!` (~1.5 s block) then idle art | frozen time, `Finished` 1.5 s, optional `x.xMPH`/`KPH` | `CMD_GATE2_CLOSED` |
| Next run | wait for a new gate-1 rising edge | **already armed** (`timer_state` stays `ENABLED`) | next `GATE1_OPEN` starts another count |
| RX power cycle | — | pairing, then idle **disarmed** | Speed/distance/buzzer reload from EEPROM; Stopwatch must be selected again |

Arming is **receiver-only** (Main → Stopwatch) and **RAM-only**. TX has no EEPROM
and no menu implementation (long-press is reserved and currently a no-op after
release). TX encoder CLK/DAT are `pinMode(INPUT)` but never polled. A gate-1
break before arming still latches TX on `Timer counting` and, after the beam
restores, stops heartbeats until a later `CMD_GATE2_CLOSED` or a TX power
cycle. See the TX branch notes.

The RX encoder long-press is accepted **before the first radio packet**
(`tickFirstPairing` returns early when `menuIsActive()` or `toastActive()`).
`PollRadio()` still completes pairing in the background; leaving the menu then
shows idle `Ready` if a valid packet arrived.

Speed on the finish LCD is **on by default** (`distance == ENABLED`, 40 yards)
until the Speed menu turns it off. Choosing a preset or custom distance does
**not** turn Speed back on if it was OFF.

Neither sketch calls `Serial`. D1 is the buzzer (`tone` at 2000 Hz) and D0 is
only the J9 expansion pad, so there is no debug log. Gate sensors are
`pinMode(INPUT)` with **no pull-up and no debounce** — a floating or glitchy
D2 is an immediate edge.

The align beep (450 ms) runs only while the receiver is **armed**. Disarmed,
`Sense_Gate2` is not called; `restoreIdleDisplay` can still print `Align laser`
from a raw pin read, with no beep. Arming while the beam is already broken
samples `gate2BeamWasBroken` and does not beep.

## 4. TX firmware architecture

**Entry:** `laser_timer_v2_tx.ino`
**Logic:** `src/functions_laser_timer_v2_tx.h`

### Pins / objects

| Resource | Pin / value |
|----------|-------------|
| Gate 1 sensor | D2 (`GATE_ACTIVATED == HIGH`) |
| Buzzer | D1, 2000 Hz; 450 ms on start, 700 ms on finish |
| Encoder button / CLK / DAT | D3 (`INPUT_PULLUP`) / D4 / D5 (`INPUT`, no pull-up) |
| nRF24 CE / CSN | D9 / D10 (`RF24 radio(9, 10)`) |
| nRF24 SPI | Nano hardware SPI: D11 MOSI, D12 MISO, D13 SCK |
| Radio power pin (firmware) | **A0** driven HIGH |
| LCD | I2C `0x27`, 16×2 |

### `setup()`

1. Gate / buzzer / `encoderInitTx`
2. `A0` HIGH + `RADIO_POWER_SETTLE_MS`
3. LCD init, custom chars, splash `"LASER TIMER TX"` (3 s)
4. Pairing screen → SPI → `initRadio` (halt forever on failure: `"Radio not found"`)
5. `openWritingPipe(addresses[RADIO_TX_SEND_PIPE])`
6. **`waitForPairing()`** — blocks until `sendPacket(CMD_PING, true)` returns true. `delay(RADIO_PAIR_RETRY_MS)` runs only after a false return, so 100 ms is the gap, not the attempt. See ack pitfalls for how long one call blocks and when a true return is still not a transmission
7. Seed `gateWasOpen` from the sensor; show gate-open (`Gate 1 crossed` / `Align laser`) or idle laser art

Unlike RX, TX does not `pinMode` CSN / D8 before `initRadio`. Encoder polling
starts only in `loop()`, so the TX button is dead until pairing returns.

### `loop()`

```
checkEncoderOpensMenu();   // long-press blocks until button release
Sense_Gate1();             // always PollTxRadio() first when radioReady
```

### `Sense_Gate1` branches

| Condition | Action |
|-----------|--------|
| Rising edge (beam breaks) | `sendGateOpenBurst`, `txTimerRunning = true`, counting screen, start beep |
| Falling edge (beam restores) | single `CMD_GATE1_CLOSED` (`requireAck=false`); idle art only if `!txTimerRunning` |
| Idle, beam restored, not running | `CMD_PING` every 500 ms |
| Beam held and running | `CMD_GATE1_OPEN` every 50 ms |
| Else if `txTimerRunning` | rewrite counting screen |
| Beam held and **not** running | no heartbeat, no burst (typical after pairing with D2 already HIGH) |

Heartbeat **does not** run while `txTimerRunning` is true, even after the beam
is restored. `PollTxRadio` clears the flag only when it reads
`CMD_GATE2_CLOSED`. A power cycle clears it too, because the flag is RAM-only.
The encoder long-press does not clear it.

TX latches a run on **every** gate-1 rising edge. It does not know whether the
receiver is armed. A break while RX is still disarmed (`Ready`, Stopwatch never
selected, or RX power-cycled) still shows `Timer counting` / `Waiting gate 2`.
After the beam restores, TX sends one `CMD_GATE1_CLOSED` and then nothing:
no heartbeats and no further gate packets. RX still records those packets in
`lastRadioRxMs` (the command is ignored only for starting the clock), so the
link looks fine until about 2 s after that last packet. If the finish beam
is clear, the bottom row then becomes `No TX signal` while TX is still on
`Timer counting` (a broken finish beam shows `Align laser` instead). The
encoder long-press does not cancel the run. Recovery is a TX power cycle, or arming
RX and completing a later crossing (a new rising edge, then gate 2) so
`CMD_GATE2_CLOSED` arrives.

The same TX latch matters across a receiver reboot. RX `setup()` sets
`rxAwaitingFirstLink` again and does not listen until after the splash. If TX
is already on `Timer counting` and the start beam is restored, TX sends no
heartbeat and no gate packet, so the receiver stays on `Pairing...`. Breaking
the start beam again makes TX repeat `CMD_GATE1_OPEN` every 50 ms; that packet
clears pairing, but the rebooted receiver is disarmed, so the clock still does
not start. A TX reboot is the other half of this: `txTimerRunning` is RAM-only,
so a finish packet from a run that started before the reboot is ignored.

### Blocking points (TX)

- Radio missing: row 0 becomes `Radio not found ` (16 characters). Row 1 is left
  on `Waiting for link`. `setup()` then halts in `while (true) delay(1000)`.
- `waitForPairing`: infinite until `sendPacket` returns true
- Pairing success `delay(RADIO_PAIR_OK_MS)` and boot splash `delay(3000)`
- Finish path: `while (millis() < completeUntil)` ~1500 ms inside `PollTxRadio`. The wait calls `handleTxBuzzer()` and does not read D2 or the encoder. When it returns, `Sense_Gate1` samples the gate once. If that level still differs from `gateWasOpen`, it is one edge: a break that is still broken starts a run late, and a restore that is still clear sends `CMD_GATE1_CLOSED`. A pulse that starts and ends inside the wait does not change `gateWasOpen` and is not seen. `completeUntil` is `millis() + 1500`. In the last 1.5 s before `millis()` overflows that comparison does not wait, so `printLaserImage()` runs in the same call. See addition deadlines.
- Long-press waits for button release with `while (... == LOW) delay(1)` **before** `Sense_Gate1` in the same loop. The 800 ms qualification still returns through `loop()` on every pass, so `Sense_Gate1` keeps sampling during that part of the hold. The blind wait starts only after `TX_ENCODER_LONG_PRESS_MS`. The gate is not read during the wait; the sample after release follows the same rule as the finish hold. `handleTxBuzzer()` is not called inside that wait, so `tone()` keeps running if `buzzerUntilMs` expires while the button is held. The beep stops on the next `Sense_Gate1`.

If the beam is still broken when the finish hold ends, `gateWasOpen` stays true
and `printLaserImage()` still runs, so the LCD shows `Pass laser` / `when ready`
while D2 is HIGH. The next start needs a falling edge, then a rising edge.

Idle art is those literal strings: row 0 is `Pass laser  ` (12 characters) plus
custom glyphs 0–3 (laser left / mid / right + antenna), which fills all 16
columns. Row 1 is `when ready  ` plus glyphs 4–6 (tripod): 12 + 3 = **15**
columns, so column 15 keeps whatever was last written there. Glyph 7
(`backArrow`) is created on both sketches and never printed. The RX sketch
creates glyphs 0–7 and never prints them.

## 5. RX firmware architecture (modular)

**Entry:** `laser_timer_v2_rx.ino`
**Core:** `functions_laser_timer_v2_rx.h`
**Modules:** `menu_rx`, `display_rx`, `encoder_rx`, `settings_rx`

### `setup()`

1. Gate `INPUT`, buzzer / CSN / `D8` `OUTPUT`, `A0` HIGH + `RADIO_POWER_SETTLE_MS`
2. `encoderInit`, `loadSettings`, `menuInit`
3. CSN and `D8` driven HIGH
4. LCD init, custom chars, splash `"LASER TIMER RX"` (3 s)
5. Pairing screen → SPI → `initRadio` (halt forever on failure: `"Radio not found"`)
6. `openReadingPipe(0, addresses[RADIO_TX_SEND_PIPE])` and `startListening()`

The receiver does not listen during the 3 s splash or radio init. TX pings sent
in that window are not stored. Power the receiver first, or wait until its LCD
shows `Pairing...` / `Waiting for link` before expecting a link.

### `loop()`

```
PollRadio()                      # drain TX→RX packets
tickFirstPairing()               # pairing splash until first valid packet
checkEncoderOpensMenu()          # long-press → menuRequestOpen + waitForEncoderRelease
if !menuIsActive():
     Timer() → Sense_Gate2 + Gate2_Timer_Action + idle line1
else if timer_state == ENABLED:
     Sense_Gate2() only          # sensor live; no live-time LCD updates
handleRxBuzzer()
menuTick()                       # may PollRadio again; encoder nav
toastTick() + restore menu/idle when toast ends
```

`menuIsActive()` is true when the screen is **not** `MS_Idle` and **not**
`MS_Splash`. Opening the menu from idle goes Idle → Main directly (`MS_Splash`
is used after re-pair success only). `showMenuSplash()` is unused.

`Sense_Gate2` runs only when `timer_state == ENABLED` (from `Timer()`, or alone
while the menu is active). Disarmed idle still refreshes row 1 through
`refreshLine1WhenIdle()` → `restoreIdleDisplay()`.

Menu open is **deferred**: `checkEncoderOpensMenu` only sets `menuOpenRequested`
and blocks in `waitForEncoderRelease()`. `menuTick()` later (same iteration)
enters Main. Until then `menuIsActive()` is still false, so one `Timer()` pass
can run after the long-press.

### Public APIs between modules

**`menu_rx.h`:** `menuInit`, `menuRequestOpen`, `menuIsActive`, `menuRefresh`,
`menuTick`. Screens: `MS_Idle`, `MS_Splash`, `MS_Main`, `MS_Distance`,
`MS_Custom`, `MS_Radio`, `MS_Buzzer`, `MS_RePairing`.

**`display_rx.h`:** `lcdPrintLine`, `lcdPrintMenuHeading`, `lcdPrintMenuItemLine`,
`showMenuSplash` (unused), `showToast`, `toastTick`, `toastActive`.
`LCD_COLS` 16, `MENU_TOAST_MS` 300.

**`encoder_rx.h`:** `encoderInit`, `pollEncoder`, `waitForEncoderRelease`.
Events: `EncNone`, `EncCW`, `EncCCW`, `EncPress`, `EncLongPress`.
Debounce: step 50 ms, button 50 ms, long-press 800 ms.
On a rising CLK edge, `DAT != CLK` → `EncCW`, else `EncCCW`.
`pollEncoder()` returns one event; a button press in the same poll overwrites
rotation.

**`settings_rx.h`:** `loadSettings`, `saveSettings`, globals `distance`,
`distance_in_yards`, `custom_distance_yards`,
`buzzer_align_enabled`, `buzzer_finish_enabled`, `use_meters`. EEPROM magic `0x52`
at address 0.

### Pairing

**Boot:** pairing screen → radio init → listen on `"00002"`.
RX `pinMode`s CSN (`D10`) and `D8` HIGH before `initRadio`.
`rxAwaitingFirstLink` stays true until **any** packet with `RADIO_MAGIC`.
PING is sufficient but not required. If the menu is not active, `PollRadio`
calls `showPairingSuccess()` and sets `pairingSuccessUntilMs` to now +
`RADIO_PAIR_OK_MS`. The same `loop()` then calls `refreshLine1WhenIdle()` →
`restoreIdleDisplay()`, which blanks row 0 and paints the idle bottom row
before `loop()` returns. TX is the side that actually holds `Link OK!`:
`waitForPairing()` uses `delay(RADIO_PAIR_OK_MS)`. First-link success returns
to **idle**, not the menu. If the menu is already open, the success paint and
the 1.5 s timer are both skipped.

While `rxAwaitingFirstLink` is true and the menu is idle, `tickFirstPairing()`
and `restoreIdleDisplay()` keep rewriting `Pairing...` / `Waiting for link`.
A broken finish beam does **not** show `Align laser` until the first valid
packet clears that flag. After the link, the same disarmed pin read can show
`Align laser` with no beep.

`tickFirstPairing()` returns immediately while `pairingSuccessUntilMs` is set.
Once `rxAwaitingFirstLink` is false it would not redraw `Pairing...` anyway.
When the timer expires it calls `restoreIdleDisplay()` directly, bypassing the
`finishedUntilMs` guard inside `refreshLine1WhenIdle()`. Whatever the receiver
is doing at that moment (1.5 s after the first valid packet):

- Still counting: row 0 is blanked, then `Gate2_Timer_Action` repaints on its
  10 ms cadence (usually the same `loop()`).
- Finished and the beam is restored: row 0 (frozen time and speed) is blanked
  and not repainted. Row 1 stays `Finished` until that window ends.
- Finished and the beam is still broken: `restoreIdleDisplay()` blanks row 0
  and writes `Align laser` on row 1. The beam check runs before the
  finished-window check. `loop()` then calls `Sense_Gate2()` (`Timer()` on the
  idle screen, or the armed-menu branch). While `finishedUntilMs` is still in
  the future, that call writes `Finished         ` back onto row 1. A finish
  on a later `millis()` than the first valid packet is still inside the finish
  window when the pairing timer expires — `RADIO_PAIR_OK_MS` and
  `RX_FINISHED_DISPLAY_MS` are both 1500 — so the screen shows a blank top row
  and `Finished` on the bottom. The two windows end on the same tick only when
  the start packet and the finish edge share that first packet’s `millis()`
  value. `Sense_Gate2` then treats the finish window as already over, and
  `Align laser` stays.

**Menu Re-pair (`MS_RePairing`):** shows pairing screen. `tickRePairing()` calls
`PollRadio()` then checks `radio.available()` for a second drain used to show
success. See pitfalls — that auto-exit is effectively unreachable. If a packet
were seen here, splash would then enter **Main** (`splashNextScreen = MS_Main`),
not idle. Cancel re-pair with a press.

### Stopwatch / timer states

Two layers of “enabled”:

| Variable | Type | Meaning |
|----------|------|---------|
| `timer_state` | `char` `ENABLED('E')` / `DISABLED('D')` | Armed for runs (menu **Stopwatch**). RAM only — not in EEPROM. |
| `gate2.timer_state` | `char` `ON('I')` / `OFF('O')` | Actively counting this pass |
| `gate2.able_state` | `char` | Written `DISABLED` on finish; **never read** |
| `gate1_opened` | `bool` | Written from radio cmds; **not used** for decisions |

Arm (Main → Stopwatch):

- `timer_state = ENABLED`
- Clears `finishedUntilMs`, seeds `gate2BeamWasBroken`, `clearLine1()`, **`radio.flush_rx()`**, toast `"Starting..."`, exits menu
- Does **not** reset `gate2.timer_state` / `startMillis`
- Does **not** keep `Starting...` on the LCD for 300 ms. The next `loop()` overwrites it: `Gate2_Timer_Action` paints the live time when a count is running (opening the menu left `lastDisplayMs` stale, so the 10 ms cadence fires), otherwise `restoreIdleDisplay()`. The toast **flag** still lasts 300 ms. When it expires during a count or a finish window, `restoreIdleDisplay()` blanks row 0.

Selecting Stopwatch again while a run is already counting therefore leaves the
clock running (and can drop a queued start packet via `flush_rx()`). The same
handler always rewrites `gate2BeamWasBroken` from D2. It does not stop the
count. A finish beam that is already broken is consumed by that sample:
`Sense_Gate2` will not call `stopTimerAtGate2` until the beam restores and
breaks again.

Start count: `PollRadio` on `CMD_GATE1_OPEN` while armed and `gate2.timer_state == OFF`
→ set ON, `startMillis = millis()`, and **sample** `gate2BeamWasBroken` from D2.
Further `GATE1_OPEN` while already `ON` only sets `gate1_opened = true`.

Finish is a **rising edge** on D2 (`beamBroken && !gate2BeamWasBroken`) while
counting. If the finish beam is already broken when the start packet arrives,
the clock starts but `stopTimerAtGate2` waits for restore then a new break.

Finish path (`stopTimerAtGate2`):

- Freeze LCD time on row 0 (`print(periodMillis, 2)` plus the 16-character pad
  `"s               "`), `gate2.timer_state = OFF`, optional `printSpeed()`
  overlay on the **same** row. Speed uses cursor column 9 if the value is
  < 10, otherwise column 8. Row 1 stays blank because `clearLine1()` wrote
  16 spaces when the count started. `Finished` is a later `setCursor(0, 1)`.
- `sendToTransmitter(CMD_GATE2_CLOSED, true)` **before** row 1 is written, then
  `resumeRxListening()` (reading pipe 0 on `"00002"`, `startListening()`).
  `"Finished"` is printed only after that send returns. `finishedUntilMs` is
  the `now` argument plus 1500 ms, and `now` was sampled at the start of
  `Sense_Gate2`, before the send. A long `requireAck=true` send (ack pitfalls)
  holds the frozen time on screen with the old row 1, then leaves less than
  1.5 s — sometimes none — before the next `Sense_Gate2` treats the window as
  over. Optional 700 ms finish beep starts after the send as well. The `+ 1500`
  sum is a separate failure from that send time: if it wraps, the same
  `Timer()` call drops the result. See addition deadlines.
- Then **zeros** `periodMillis` / `startMillis` (LCD already painted)
- **`timer_state` remains `ENABLED`**

`lcd.print(periodMillis, 2)` follows `Print::printFloat`: no leading spaces,
two digits after the decimal. The speed cursor does not follow that width.
`KPH` is the same length as `MPH`. The rows below are the sketch’s float32
result passed through that printer. Column 15 stays a pad space unless the
speed text fills it.

| Run | Speed text | Row 0 |
| --- | --- | --- |
| 40 yd / 5.00 s | `16.4MPH` at column 8 | `5.00s   16.4MPH` |
| 40 yd / 10.00 s | `8.2MPH` at column 9 | `10.00s   8.2MPH` |
| 40 yd / 10.00 s, meters | `13.2KPH` at column 8 | `10.00s  13.2KPH` |
| 40 yd / 100.00 s | `0.8MPH` at column 9 | `100.00s  0.8MPH` |
| 40 yd / 0.80 s | `102.3MPH` at column 8 | `0.80s   102.3MPH` |
| 99 yd / 10.00 s | `20.2MPH` at column 8 | `10.00s  20.2MPH` |

The 40 yd / 10.00 s row keeps three spaces because speed fell below 10 and the
cursor moved to column 9. The same run in meters mode stays ≥ 10, so the
cursor stays at column 8 and the gap shrinks to two spaces. At 100.00 s the
time is six characters, so even column 9 leaves two spaces. `printSpeed` does
not clip. From 100.0 through 999.9 the speed text is 8 characters and fills
columns 8–15 (`102.3MPH` on the 0.80 s row). A value ≥ 1000 keeps printing
past column 15. The menu preview’s `appendInt` is the formatter that stops at
two integer digits; this line is not.

`Print::printFloat` (the implementation `lcd.print(float, digits)` calls) adds
`0.5 / 10^digits` and then truncates. On AVR, `double` is float32. For 99 yd
in 10.00 s the yards formula is float32 `20.249998`, so one decimal digit is
`20.2`, not the decimal 20.3 that half-up rounding of 20.25 suggests. The same
run in meters mode is float32 `32.589214`, printed `32.6KPH` at column 8
(`10.00s  32.6KPH`). Do not “correct” the yards line to 20.3.

For `5.00` the pad starts at column 4, so four of its characters do not fit
on the row. The sketch has no wrap logic and does not `setCursor` to row 1 in
between, so those extra characters are not copied onto the bottom row.

While the start beam is still broken, TX keeps sending `CMD_GATE1_OPEN` every
50 ms until it has read `CMD_GATE2_CLOSED` and cleared `txTimerRunning`. Any of
those packets that arrive after the finish is a **new start**: `gate2.timer_state`
is already `OFF` and the receiver is still armed.

If the finish beam is still occupied when `finishedUntilMs` expires,
`restoreIdleDisplay()` switches row 1 from `Finished` to `Align laser`.
If it is clear, that call runs the link test. The test does not run during
the count or the result window, so a quiet transmitter is invisible until
then. See "Link test stays off until the result window ends".

Live seconds update only when the menu is inactive (`Gate2_Timer_Action`).
Opening the menu does not pause the run: `startMillis` is unchanged, so the
next paint includes the seconds the menu was open.

Align beep (450 ms) fires only on a **new** D2 rising edge while **armed** and
**not** counting. Disarmed, the same pin can still show `Align laser` with no
beep.

### RX menu map

- **Main:** Stopwatch, Speed, Radio, Buzzer, Back. Opens at index 0 (Stopwatch).
  Encoder does **not** wrap — `clampIndex` stops at the first and last items.
  Long-press from Main, Speed, Radio, or Buzzer exits to **idle**, not the
  parent screen. On the custom editor, long-press is ignored: `MS_Custom`
  returns before that shared exit, and `pressHandled` is already set, so the
  hold is consumed. Turning during the rest of that hold still changes the
  yards: this path does not call `waitForEncoderRelease()`, so later loops
  still count detents. The only exit is a short press, which always saves. On the
  re-pair screen, long-press matches a short press: cancel back to Radio on
  the Re-pair row. It does **not** go idle. **Back** on Speed/Radio/Buzzer
  returns to Main on that parent item.
- **Speed:** Speed ON/OFF; presets 40/10/5/2/1 yd (meters label is `(int)(yards * 0.9144f + 0.5f)`); Custom 1–99 yd; Units yards/meters; Back
- Preset rows do **not** use the `Speed Settings` heading. Row 0 is the
  distance label (`40 yd *` or `37m *`); row 1 is the `@5s` preview. Speed
  ON/OFF, Custom, Units, and Back keep the heading plus the `N/9` item line.
  Custom has no `@5s` preview; that formula runs only for the five preset
  indices.
- The label string includes a trailing `*` wherever `distance_in_yards`
  equals that row’s yard value. Preset rows paint that short label with
  `lcdPrintLine` on row 0, so `40 yd *` and `37m *` show the marker. Preset 40
  and the Custom **string** are both starred when both stored values are 40.
  The Custom row is an `lcdPrintMenuItemLine`: `7/9 ` leaves 12 columns for
  the label. Yards mode does not fit the marker (`Custom 5 yd *` is 13
  characters, `Custom 40 yd *` is 14). The LCD shows `7/9 Custom 5 yd ` (trailing
  space, no `*`) or `7/9 Custom 40 yd`. Meters mode fits: `Custom 9m *` (11)
  and `Custom 37m *` (12), so `7/9 Custom 37m *` keeps the marker.
  A 3-digit yard count does not fit in the 12 label columns. `Custom 100 yd *`
  is 15 characters, so the row is `7/9 Custom 100 y`. `Custom -40 yd *` is
  also 15 and becomes `7/9 Custom -40 y`. The editor row uses `lcdPrintLine`
  and still shows the full `Set: 100 yd` or `Set: -40 yd`.
- Preset rows show an **@5s speed preview** on the bottom row, with the `N/9`
  prefix and **no space** before the unit. `appendInt` formats `speedTenths / 10`
  (two digits once the integer part is ≥ 10, otherwise one digit — so 8 tenths
  renders as `0.8`). The tens place is one character (`'0' + value/10`), so an
  integer part ≥ 100 is not a decimal number. Preset previews stay below that
  (40 yd → 16). Then one decimal digit:
  - yards: tenths = `(yards * 90 + 11) / 22`, suffix `MPH@5s`.
  - meters: tenths = `(yards * 329184 + 25000) / 50000`, suffix `KPH@5s`.
  - The meter **label** is `(int)(yards * 0.9144f + 0.5f)`. 5 yd, 2 yd, and
    1 yd round to `5m`, `2m`, and `1m`, so the unit change does not change the
    number on those rows.

| Yards | Prefix | Yards preview | Meters label | Meters preview |
|------:|-----------:|---------------|--------------|----------------|
| 40 | 2/9 | `2/9 16.4MPH@5s` | `37m` | `2/9 26.3KPH@5s` |
| 10 | 3/9 | `3/9 4.1MPH@5s` | `9m` | `3/9 6.6KPH@5s` |
| 5 | 4/9 | `4/9 2.0MPH@5s` | `5m` | `4/9 3.3KPH@5s` |
| 2 | 5/9 | `5/9 0.8MPH@5s` | `2m` | `5/9 1.3KPH@5s` |
| 1 | 6/9 | `6/9 0.4MPH@5s` | `1m` | `6/9 0.7KPH@5s` |

- Preset `showToast` strings are always `"N yd set"` (second line empty), even
  in meters mode. Re-selecting the same distance uses that same first line plus
  `"unchanged"`. Both are painted over immediately; see the toast note below.
- Setting a preset or custom value does **not** set `distance = ENABLED`. If Speed
  is OFF, finish still skips `printSpeed()`.
- **Custom:** top `Set: N yd` or `Set: N m`; bottom `7/9 turn|press`. Encoder still steps **1 yard** when the label shows meters — the meter text is `(int)(yards * 0.9144f + 0.5f)`. The step refuses to pass 1 or 99. It does not rewrite a value that was loaded outside that range. CW adds one when the value is below 99, so 0 becomes 1 and -1 becomes 0. CCW subtracts one when the value is above 1, so 100 becomes 99 and 101 becomes 100. Press saves both `custom_distance_yards` and `distance_in_yards` (does not enable Speed), including when the value did not change and including a value still outside 1–99. There is no Back row and no long-press cancel.
- That rounding maps eight yard pairs onto one label, so one detent can leave `Set: N m` unchanged: 5–6 → `5 m`, 17–18 → `16 m`, 29–30 → `27 m`, 40–41 → `37 m`, 52–53 → `48 m`, 64–65 → `59 m`, 75–76 → `69 m`, 87–88 → `80 m`. The default 40 yd setting shares `37m` with 41 yd. The same cast outside that list: -1 and 0 both display `0 m` (`(int)` truncates toward zero after `+ 0.5f`), and 99 and 100 both display `91 m`. One CCW from a loaded 100 stores 99 while `Set: 91 m` stays put. One CW from a loaded -1 stores 0 while `Set: 0 m` stays put. `*` follows `distance_in_yards` exactly, so a saved custom of 41 yd is `Custom 37m` with no marker while the 40 yd preset still shows `37m *` on row 0. `printSpeed` uses the stored yards. At 5.00 s, 40 yd is 16.4 MPH / 26.3 KPH and 41 yd is 16.8 MPH / 27.0 KPH.
- **Radio:** Link OK / No link (from `lastRadioRxMs`), Re-pair, Back. Pressing
  Link OK / No link only re-renders. The label is sampled at render time, not
  on a timer: sitting on that row does not flip `Link OK` to `No link` when the
  2 s window expires. Press the row, or leave and come back, to sample again.
- **Buzzer:** Align ON/OFF (450 ms), Finish ON/OFF (700 ms), Back
- Short press selects. `showToast` runs for Speed, presets (`"N yd set"` /
  `"unchanged"`), units, buzzer, and custom (`"Custom set"`), then the same
  handler calls `renderCurrentMenu()` or `enterScreen()`, so that text is
  overwritten before `loop()` returns. **"Starting..."** is not redrawn by the
  select handler. The short-press event is raised on release, so
  `waitForEncoderRelease()` returns immediately and the text is still up at
  the end of that `loop()`. The **next** `loop()` calls `Timer()` before
  `toastTick()`. If a count is running, `Gate2_Timer_Action` overwrites row 0
  with the live time (the menu session left `lastDisplayMs` older than 10 ms).
  If not, `refreshLine1WhenIdle()` paints the pairing screen, `Align laser`,
  `Ready`, or `No TX signal`. The text does not remain for 300 ms.
  `toastActive()` is still true for that long and blocks in-menu encoder
  handling if the menu is reopened. Idle long-press (`checkEncoderOpensMenu`)
  does not consult `toastActive()`.
- `menuIsActive()` is false for `MS_Splash`, so `Timer()` can still run during the re-pair success splash.

Encoder CLK/DAT have no MCU pull-ups. Adding a menu item: extend the matching
`*MenuItem` enum and `get*ItemLabel` / `action*Select` in `menu_rx.cpp`, bump
the item count used by `lcdPrintMenuItemLine` (`index+1` / `count` must stay
single ASCII digits — current max is Speed’s 9 items). The `N/M ` prefix uses
4 columns, so the label has 12. Yards-mode Custom is longer than that and
loses the `*` (see above). Buzzer labels (`Align ON` / `Finish OFF`) and
`Units meters` still fit.

### RX pins

| Resource | Pin |
|----------|-----|
| Gate 2 | D2 (`GATE_ACTIVATED == HIGH`) |
| Buzzer | D1 |
| Encoder | D3 / D4 / D5 |
| nRF24 CE / CSN | D9 / D10 (`radio_cs_pin` also 10; held HIGH before `initRadio`) |
| nRF24 SPI | D11 MOSI, D12 MISO, D13 SCK |
| SD CS (held high only) | D8 — **no SD feature** |
| Radio power (firmware) | **A0** HIGH |
| LCD | I2C `0x27` |

## 6. EEPROM / settings

`SettingsBlock` at EEPROM address 0 (`settings_rx.cpp`), written with
`EEPROM.put` / read with `EEPROM.get`. Field order:

`uint8 magic` (`0x52`), `char distance`, `int16 distance_in_yards`,
`int16 custom_distance_yards`, `uint8 buzzer_align`, `uint8 buzzer_finish`,
`uint8 use_meters`.

`SettingsBlock` is **not** packed (`RadioPacket` is). With `int16_t` 2-byte
aligned, the fields sit at offsets 0, 1, 2, 4, 6, 7, 8 and the struct is padded
to **10 bytes**. `EEPROM.put` writes the tail byte. `saveSettings()` does not
clear it, so the byte can be stack garbage. Load ignores it. A layout change
needs a new magic — do not treat an old image as 9 bytes.

`timer_state` is **not** in this block. After a power cycle the receiver is
disarmed (`DISABLED`) until Stopwatch is selected again.

If magic ≠ `0x52`, compile-time defaults are kept (no write until the user
changes a setting):

| Field | Default |
|-------|---------|
| `distance` | `ENABLED` (`'E'`) — print speed on finish |
| `distance_in_yards` | 40 |
| `custom_distance_yards` | 40 |
| `buzzer_align` / `buzzer_finish` | true |
| `use_meters` | false |

`loadSettings()` copies the block when magic matches. There is **no checksum
and no range clamp** — a coincidental `0x52` in blank EEPROM, or a layout
change without a new magic, can load garbage.

`distance` is copied as a raw `char`. The three flag bytes are normalized
with `!= 0`. The Speed row prints `Speed ON` only when the byte is exactly
`ENABLED` (`'E'`). Any other value, including `DISABLED` (`'D'`) and a
corrupted byte, prints `Speed OFF`. The toggle writes `'E'` when the byte is
not already `'E'`, and `'D'` when it is, then saves. Yards are not snapped on
load, and `printSpeed` uses the stored yards as-is. Opening Custom copies
that value onto the knob. CW adds one only while the knob is below 99. CCW
subtracts one only while it is above 1. A loaded 0 reaches 1 on one CW click,
and a loaded 100 reaches 99 on one CCW click. A loaded -1 or 101 is still
outside 1–99 after one click toward the range (-1 → 0, 101 → 100). A short
press saves the number on screen, including a value the knob has not moved.

`saveSettings()` on every toggle / preset / custom / units change. Distance is
**always stored in yards**; meters is display-only. Custom confirm writes both
`custom_distance_yards` and `distance_in_yards`. TX has no EEPROM.

`printSpeed()` (finish LCD) uses `periodMillis` in **seconds** (despite the name):

- meters: `(yards * 0.9144 / 1000) / periodMillis * 3600` → `KPH`
- yards: `(yards / periodMillis) * (3600 / 1760)` → `MPH`

Example: 40 yd in 5.00 s → `16.4MPH` (or `26.3KPH` with units meters).
`printSpeed` does not insert a space before the unit. Cursor column is 9 if
speed < 10, else 8. The time field is not fixed-width, so that gap changes at
10.00 s and 100.00 s; the layouts are in the finish path above. There is no
divide-by-zero guard if start and finish share the same `millis()` tick.
`periodMillis` is then 0. `Print::printFloat` in ArduinoCore-avr 1.8.6 prints
`nan` and `inf` before it applies a minus sign, so both `+inf` and `-inf`
render as `inf`. The cursor test is the raw comparison `avg_speed < 10`.
`+inf < 10` is false (column 8). `-inf < 10` is true (column 9). A NaN
comparison is false (column 8). Every finite negative speed is also `< 10`,
so those rows start at column 9 and the minus sign counts toward the 7
visible characters in columns 9–15.

| Yards | Time | Printed speed | Cursor | Row 0 |
| --- | --- | --- | --- | --- |
| 40 | 0 s | `inf` (`+inf`) | 8 | `0.00s   infMPH` |
| 0 | 5.00 s | `0.0` | 9 | `5.00s    0.0MPH` |
| 0 | 0 s | `nan` | 8 | `0.00s   nanMPH` |
| -1 | 10.00 s | `-0.2` | 9 | `10.00s   -0.2MPH` |
| -40 | 5.00 s | `-16.4` | 9 | `5.00s    -16.4MP` |
| -40 | 0 s | `inf` (`-inf`) | 9 | `0.00s    infMPH` |

The -40 yd / 5.00 s text is `-16.4MPH` (8 characters) from column 9, so column
15 is `P` and `H` is past the visible row. Meters for that run is `-26.3KPH`
and ends the same way (`5.00s    -26.3KP`). `-1` yd / 10.00 s in meters is
`-0.3KPH`, which fills columns 9–15 (`10.00s   -0.3KPH`). Speed ON still calls
`printSpeed` when the stored yard count is 0. The unit suffix is `KPH` when
`use_meters` is set; the cursor column does not change.

## 7. Pitfalls and constraints (source-verified)

### Ack polarity / dynamic ACK

`requireAck` is passed as RF24 `write()`’s third argument (`multicast`): `true`
means **no ACK requested**. `enableDynamicAck()` is never called.
`initRadio()` only calls `begin()`, then the speed / channel / ACK / retry /
CRC / payload / PA settings above. RF24’s own `write()` comment says to call
`enableDynamicAck()` before using `multicast`. `begin()` does not do that: on
v1.4.9 through v1.6.2 it writes `FEATURE` to 0 when that register reads
non-zero, which clears `EN_DYN_ACK`. Power-on default is already clear.

The sketches do not pin RF24 and do not `#undef FAILURE_HANDLING`. Stock
`RF24_config.h` **defines** `FAILURE_HANDLING` in v1.4.9, v1.4.11, v1.5.0,
v1.6.0, v1.6.1, and v1.6.2. What `write()` does when neither `TX_DS` nor
`MAX_RT` becomes set:

| Stock library | `write()` if those flags never set |
| --- | --- |
| v1.4.9–v1.5.0 | Returns **false** after one wait of about 95 ms (`millis() - timer > 95`). |
| v1.6.0–v1.6.2 | `errHandler()` waits about 95 ms, flushes, and retries once. The second timeout calls `errNotify()` (sets `failureDetected`) and returns 0. `write()` then returns **true** when `TX_DF` is still clear. The sketches never read `failureDetected`. |

`sendPacketOnPipe` with `requireAck=true` loops that up to 10 times and
`delay(2)` after every failure, including the last. On v1.4.9–v1.5.0 one such
call is about 1 s (10 × ~95 ms, plus the 2 ms gaps) and returns false. On
v1.6.0–v1.6.2 the first `write()` already returns true after about 190 ms, so
the 10-attempt loop does not run.

Undefining `FAILURE_HANDLING` removes that escape. v1.4/v1.5 then spin inside
`write()` until a flag is set. v1.6 returns without waiting, and still returns
true when `TX_DF` is clear.

Auto-ack writes (`requireAck=false`) are a different path: `multicast` is
false, so the part runs the retry state machine. Those return on `TX_DS` or
`MAX_RT` (15 retries, 1250 µs spacing, plus air time), not on the 95 ms timer,
as long as the flags do get set.

Operational effects:

- TX `waitForPairing()` uses `sendPacket(CMD_PING, true)`. A true return is
  **not** an ACK from the receiver. On stock v1.6 it is also what `write()`
  returns after two timeouts when `TX_DF` never sets, so true is not proof of
  `TX_DS` either. Confirm that the RX LCD left pairing. On stock v1.4.9–v1.5.0
  the same call returns false after about 1 s when the flags never set, and
  the 100 ms retry delay runs only then. TX can sit on `Pairing...`
  indefinitely. The attempt period is not 100 ms.
- `sendGateOpenBurst` is named as “no-ack then acked”; the flags are inverted
  relative to that name. The return value is ignored. When the trailing
  `requireAck=true` write never sees `TX_DS` or `MAX_RT`, that one call is
  about 1 s on stock v1.4.9–v1.5.0 and about 190 ms on stock v1.6 (where it
  then returns true). The TX loop does not sample D2 or the encoder during it.
- Idle heartbeat and `CMD_GATE1_CLOSED` use `requireAck=false` (ACK requested,
  1 attempt, retry window). Finish uses `requireAck=true` (multicast, up to
  10 attempts). `stopTimerAtGate2` paints the time and speed **first**, then
  blocks in that send, then paints `Finished`. `finishedUntilMs` is assigned
  after the send, from the beam-edge `millis()` plus 1500, so the visible
  `Finished` row is whatever remains. On stock v1.4.9–v1.5.0 a no-flag finish
  send is about 1 s, leaving roughly half a second. On stock v1.6 it is about
  190 ms, and the true return still does not mean the transmitter saw the packet.

- `firmware/common/radio_protocol_v2.h` (and both sketch copies), `sendPacketOnPipe`
- TMRh20/RF24 `RF24.cpp` `write` / `errHandler` and `RF24_config.h`, v1.4.9 through v1.6.2

### `flush_rx` on Stopwatch arm

Arming Stopwatch calls `radio.flush_rx()`, which can drop an in-flight
`CMD_GATE1_OPEN`. Re-selecting Stopwatch while already counting does not reset
`gate2.timer_state`.

- `menu_rx.cpp` `actionMainSelect` / `MM_Stopwatch`

### `timer_state` stays ENABLED after finish — and is lost on reboot

`stopTimerAtGate2` never clears global `timer_state`. After a finished run the
unit remains armed until power-cycle, which reloads compile-time/`EEPROM`
settings and leaves `timer_state` at `DISABLED`.

- `functions_laser_timer_v2_rx.h` `stopTimerAtGate2`, `PollRadio`
- `settings_rx.cpp` (no `timer_state` field)

### Poll radio double-drain (re-pair)

`loop` always calls `PollRadio()` first (drains FIFO). `tickRePairing` calls
`PollRadio()` again, then `if (radio.available())` for the Link-OK UI. Packets
are already consumed; cancel re-pair with a press. Open menus also call
`PollRadio()` again in `menuTick`.

`MS_Splash` is not menu-active (`menuIsActive()` is false for it). If the
second drain ever succeeded, `loop()` would keep running `Timer()` /
`refreshLine1WhenIdle()` during the splash. While the receiver is idle, that
replaces `Link OK!` with the idle bottom row until `splashUntilMs`, then
`enterScreen(MS_Main)`. While a count is already running,
`refreshLine1WhenIdle()` returns early and `Gate2_Timer_Action` overwrites row
0 with the live time; row 1 can keep `Connected` until the menu is painted.
A long-press during that window is handled by `checkEncoderOpensMenu` (the splash does not
count as active): it sets `menuOpenRequested` and blocks until release.
`menuTick` returns before consuming the flag while the screen is `MS_Splash`.
The flag stays set through `enterScreen(MS_Main)` and fires the next time the
screen is `MS_Idle`, which reopens Main immediately.

- `laser_timer_v2_rx.ino` `loop`, `menu_rx.cpp` `tickRePairing` / `menuTick`

### A0 vs A7 power enable

Firmware drives **A0** HIGH. PCB maps Nano **A7** to `/3V3_EN`. Nano A7 is
analog-input-only. Board `+5V`/`+3V3` are not the Nano 5 V / 3.3 V pins. See
`docs/hardware-production.md`.

### `waitForEncoderRelease` blocking

```c
while (digitalRead(encoderButton) == LOW) { delay(1); }
```

Blocks the sketch in `delay(1)` until release. Used after menu open, selects,
custom confirm, and re-pair cancel. `PollRadio()` and `Sense_Gate2()` do not
run during the wait. Finish is a software edge (`beamBroken &&
!gate2BeamWasBroken`), so a beam that breaks and clears before the button is
up is missed. A beam that is still broken when the loop resumes is seen as a
new edge. Radio bytes are not read until the wait ends; the next `PollRadio()`
drains whatever `radio.available()` still reports. TX uses the same release
wait in `checkEncoderOpensMenu` **before** `Sense_Gate1`. The pin is not
read during the wait; `Sense_Gate1` samples it once the button is up (same
level rule as the finish hold). The wait does not call `handleTxBuzzer()`.

The receiver stalls the same way. `checkEncoderOpensMenu()` waits for release
**before** `handleRxBuzzer()`, and a menu select, custom confirm, or re-pair
cancel waits inside `menuTick()` **after** that call. Either wait blocks the
loop in `delay(1)`, so `tone()` keeps running past `buzzerUntilMs` until the
button is up and a later `handleRxBuzzer()` reaches `noTone()`. Opening the
menu while armed does not suppress the align beep: `Sense_Gate2()` still
calls `startRxBuzzer()` on a new edge.

The wait does not call `pollEncoder()`, so detents during the hold are not
counted. The next `pollEncoder()` emits at most one step, and only when CLK
is HIGH and differs from `lastStateCLK` (one deferred rising edge). Direction
is still `DAT != CLK` at that read. The 50 ms step debounce still applies: a
rising edge inside that window is dropped, and `lastStateCLK` updates anyway.

Menu open uses this path. `checkEncoderOpensMenu()` waits, then the same
`loop()`’s `menuTick()` paints Main at index 0 (`1/5 Stopwatch`) and returns
before it polls. The deferred step is handled on the **next** `loop()`.
`EncCW` moves to `2/5 Speed`. `EncCCW` is clamped and stays on Stopwatch.
Re-pair cancel by long-press does the same from the Re-pair row: the next
loop can step to Back (`EncCW`) or the link row (`EncCCW`). A short press
does not defer a step. `EncPress` is raised on release, so
`waitForEncoderRelease()` returns immediately and that poll has already
stored `lastStateCLK`.

`MS_Custom` long-press does not call `waitForEncoderRelease()`. The event is
consumed, and later loops still poll, so turning during the rest of the hold
changes `customEditYards` one detent at a time. Nothing is saved until a
short press.

`loop()` calls `PollRadio()` before `checkEncoderOpensMenu()`. The 800 ms
that qualifies `EncLongPress` still runs that full loop, including
`Sense_Gate2()` when the receiver is armed. The release wait is the part that
stalls. It does not call `stopListening()`. A radio that was already listening
keeps storing payloads. RF24 v1.4.9 through v1.6.2 document a 3-level RX FIFO
in `rxFifoFull()`: an incoming payload is rejected once all three levels are
occupied. This sketch does not call `radio.read()` during the wait.

On the loop that enters the wait, `PollRadio()` has already returned.
`menuTick()` then paints Main and returns without a second `PollRadio()`.
Payloads received during the hold are first read on the **next** `loop()`.
The release loop still runs `Timer()` → `Sense_Gate2()` before that read,
using the pre-hold `gate2BeamWasBroken`, and only when `timer_state` is
`ENABLED`:

- Count already `ON`, finish beam clear before the hold and still broken at
  release: `stopTimerAtGate2` runs, then `menuTick()` paints Main over both
  rows. `finishedUntilMs` is stamped from the sample **after** the wait, so
  the hold is not subtracted from the 1.5 s. The send after that sample still
  is. On the next loop, `PollRadio()` runs first. If it reads a queued
  `CMD_GATE1_OPEN`, that start clears `finishedUntilMs` and the `Finished`
  reprint does not run; row 0 stays the menu heading and row 1 is cleared.
  With no queued start, `Sense_Gate2()` reprints `Finished` on row 1 while
  the window is open and the beam stays broken. Row 0 stays the heading.
- Count not `ON`, same beam edge: align path. `Align laser` is drawn, the
  beep is requested, and the menu paint in that same loop covers the text.
  The beep still runs.
- A beam that breaks and clears inside the wait is not an edge.

A `CMD_GATE1_OPEN` that arrives during the wait does not start the clock
until the next loop's `PollRadio()`, which then samples D2 again and can
overwrite the align sample. Three stored payloads fill the FIFO. Idle
heartbeats are one payload every 500 ms while the beam is restored and
`txTimerRunning` is clear, so three of them fill it and a later start burst
is rejected. If that beam restores before a later repeat is read, the
receiver never starts, and the transmitter is already latched on
`Timer counting` with nothing left to send. A beam that stays broken repeats
`GATE1_OPEN` every 50 ms; once `PollRadio()` drains the FIFO, a later repeat
still starts the clock. A burst that lands in an empty FIFO leaves `OPEN`
payloads in the three levels, so that start is still applied even though
further repeats were rejected.

`sendToTransmitter` is a different stall. It calls `stopListening()` for the
write, so payloads are not stored during the finish send. Repeats that fall
only inside that send are gone. `resumeRxListening()` runs before `Finished`
is painted. A menu that was already open calls `PollRadio()` again in that
same `menuTick()`. When the menu is not open, the next read is the next
`loop()`.

- `encoder_rx.cpp` `waitForEncoderRelease`, `pollEncoder`
- `menu_rx.cpp` `handleEncoderNav`, `menuTick`
- `laser_timer_v2_rx.ino` `loop`
- `functions_laser_timer_v2_tx.h` `checkEncoderOpensMenu`
- TMRh20/RF24 `RF24.h` `rxFifoFull`, v1.4.9 through v1.6.2

### Encoder event overwrite

`pollEncoder()` can emit only one event per call. If CLK steps and the button
fires in the same poll, the button (`EncPress` / `EncLongPress`) overwrites the
rotation.

- `encoder_rx.cpp` `pollEncoder`

### RX `Link OK!` does not stay up

`showPairingSuccess()` runs inside `PollRadio()`. On a normal boot the receiver
is disarmed and not in the menu, so the rest of that `loop()` calls
`refreshLine1WhenIdle()` and replaces both rows with the idle display. The
1.5 s value only delays a later `restoreIdleDisplay()` from `tickFirstPairing()`.
See the pairing section for what that expiry does to a result screen.

- `functions_laser_timer_v2_rx.h` `PollRadio`, `tickFirstPairing`, `restoreIdleDisplay`
- `laser_timer_v2_rx.ino` `loop`

### Direct `lcd.print` widths

Menu lines go through `lcdPrintLine`, which pads a short string out to 16
columns. The pad count stops at 16, but `lcd.print(text)` writes the whole C
string, so the helper does not clip. `lcdPrintMenuItemLine` does clip: it
copies into a 16-column buffer first. Current headings, preset labels, and
`@5s` previews are 15 characters or shorter. A longer string passed to
`lcdPrintLine` is not stopped at column 15. Several status writes do not use
the helper:

| Literal | Chars | Notes |
|---------|------:|-------|
| `Ready            ` | 17 | RX idle linked |
| `Align laser      ` | 17 | RX and TX |
| `Finished         ` | 17 | RX result row 1 |
| `No TX signal   ` | 15 | Does not write column 15 |
| TX idle row 1 (`when ready  ` + glyphs 4–6) | 15 | Does not write column 15 |

The time pad is also 16 characters starting mid-row (see the finish path). Pad
or clear the row when changing these strings; do not expect the extra character
of a 17-character literal to clear the other row.

`No TX signal   ` is the 15-character line that shows up in normal use.
`updateLinkDisplay()` prints it at column 0 of row 1 and does not clear that
row first. `restoreIdleDisplay()` has already written 16 spaces on row 0 only.
Column 15 keeps the previous row-1 character, and every later no-link refresh
writes those same 15 characters again.

Menu rows that already fill 16 columns leave a non-space there. Leaving to
idle while the link test fails (long-press from Main, Speed, Radio, or Buzzer,
or **Back** on Main) keeps that character on the end of the message:

| Previous row 1 | Column 15 | What stays on screen |
| --- | --- | --- |
| `7/9 Custom 40 yd` | `d` | `No TX signal   d` |
| `8/9 Units meters` | `s` | `No TX signal   s` |
| `7/9 Custom 37m *` | `*` | `No TX signal   *` |

Two-digit yards custom labels are clipped to `Custom NN yd` before the `*`,
so column 15 is `d` whether or not that distance is selected. `Custom 100 yd *`
and `Custom -40 yd *` clip to a final `y`. A one-digit yards row such as
`7/9 Custom 5 yd ` already ends in a space, and `lcdPrintLine` pads shorter
rows out to 16. `Ready            ` and `Align laser      ` are 17 characters,
so either one writes a space over column 15 when the link returns or the
finish beam is broken.

TX idle row 1 is also 15 columns. The writes that precede `printLaserImage()`
(`Waiting gate 2  `, `Align laser      `, `Connected       `, and the 16-space
complete line) already store a space in that column.

- `functions_laser_timer_v2_rx.h` `updateLinkDisplay`, `Sense_Gate2`, `stopTimerAtGate2`
- `functions_laser_timer_v2_tx.h` `showTxGateOpenScreen`

### TX deaf window after gate 1 restore

The falling-edge branch sends one `CMD_GATE1_CLOSED` and does not call
`resumeTxListening()`. `sendPacketOnPipe` has already stopped listening. The
next `loop()` starts with `PollTxRadio()`, which listens again, so the gap is
that one transmit. RX sends `CMD_GATE2_CLOSED` once. If the whole finish burst
lands in the gap, `txTimerRunning` stays set. With the beam restored, TX then
sends no heartbeats and no further gate packets, so nothing prompts another
listen-cycle except the next start edge. RX will not resend finish until
another count completes.

- `functions_laser_timer_v2_tx.h` `Sense_Gate1`, `PollTxRadio`

### TX finish hold

`PollTxRadio` busy-waits ~1.5 s on `CMD_GATE2_CLOSED`. The wait services the
buzzer only. D2 is sampled once `Sense_Gate1` continues. A level that still
differs from `gateWasOpen` becomes one edge at that sample; a pulse contained
inside the wait is not seen. Heartbeats also pause while `txTimerRunning` is
set (from gate-1 break until finish, including while waiting at gate 2).

- `functions_laser_timer_v2_tx.h` `PollTxRadio`, `Sense_Gate1`

### Link test stays off until the result window ends

`refreshLine1WhenIdle()` returns immediately while `gate2.timer_state == ON`
and while `finishedUntilMs` is still in the future. `updateLinkDisplay()`
returns immediately while the count is on. Row 1 during a run stays the 16
spaces from `clearLine1()`. A missing transmitter is not drawn until the
result window ends.

On expiry, `Sense_Gate2()` calls `restoreIdleDisplay()`. A finish beam that
is still broken takes the `Align laser` path and does not run the link test.
A clear finish beam calls `updateLinkDisplay()`, which treats the link as up
only when `lastRadioRxMs != 0` and `millis() - lastRadioRxMs <= 2000`.

The transmitter sends no heartbeat and no gate repeat while `txTimerRunning`
is set, and the complete hold inside `PollTxRadio()` sends nothing either.
When that hold returns, `Sense_Gate1()` continues in the same call with
`txTimerRunning` already clear:

- Start beam clear: the heartbeat branch sends `CMD_PING`. The receiver
  deadline is the pre-send finish sample plus 1500 ms. The transmitter hold
  is 1500 ms from when `PollTxRadio` reads the finish packet, which is later
  than that sample. If the last packet is already older than 2 s at expiry,
  row 1 is `No TX signal` until a later `PollRadio()` reads the ping, then
  `Ready`. The last packet after a restored start beam is the single
  `CMD_GATE1_CLOSED`. Age at expiry is that packet's age at the finish
  sample, plus the 1500 ms window, so the no-link line appears when the beam
  was restored more than 500 ms before the finish sample. A finish send that runs past the deadline
  only makes the packet older. `Finished` is 17 characters, so this path
  leaves a space in column 15 (the menu path above is the one that leaves a
  letter).
- Start beam still HIGH: the 50 ms `GATE1_OPEN` repeat requires
  `txTimerRunning`, and the heartbeat requires a clear beam. Nothing goes out
  until a falling edge sends `CMD_GATE1_CLOSED`. A repeat from just before the
  hold is still inside the 2 s window at expiry, so row 1 can show `Ready`
  first. `No TX signal` follows once that repeat is 2 s old, and it stays
  until the beam restores.

- `functions_laser_timer_v2_rx.h` `refreshLine1WhenIdle`, `updateLinkDisplay`, `Sense_Gate2`, `clearLine1`
- `functions_laser_timer_v2_tx.h` `PollTxRadio`, `Sense_Gate1`

### Three copies of the protocol header

Identical today. Sketches include the local copy only — edits must be
triplicated or the build must share one file.

### Menu open while armed

When `menuIsActive()` and `timer_state == ENABLED`, `Sense_Gate2` still runs but
`Gate2_Timer_Action` does not — finish can still fire; live seconds do not
update. The run is not paused: menu code never writes `startMillis`, so closing
the menu paints the full elapsed time, including the seconds the menu was open.
A finish while the menu is still open uses that same start time.
`Sense_Gate2` and `stopTimerAtGate2` write the LCD directly. `Align laser`
paints over the menu on a new non-counting edge and stays covered until the
next encoder event calls `renderCurrentMenu()`. The finish edge also paints
the frozen time on row 0 and `Finished` on row 1 over the menu. Menu state
itself stays on the open screen. The align beep still starts on that new edge when
`buzzer_align_enabled` is true; the menu only skips the live-time updater.

While the finish window is open and D2 stays HIGH, `Sense_Gate2` writes
`Finished         ` on row 1 on every call, not only on that edge. `loop()`
makes the call before `menuTick`. An encoder event can redraw the menu later
in the same iteration; the next iteration with no encoder event paints
`Finished` over row 1 again. The reprint leaves row 0 alone, so a heading
drawn there stays. It stops when the beam restores (that falling edge skips
`restoreIdleDisplay` while `finishedUntilMs` is set) or when the window
expires at the start of `Sense_Gate2`.

A `CMD_GATE1_OPEN` that **starts** the count also calls `clearLine1()` inside
`PollRadio`, which runs before `menuTick`. If that loop has no encoder event,
row 1 becomes 16 spaces and stays blank; row 0 keeps the menu heading. The
clock is running with no digits on screen. The next encoder event redraws the
menu on top of the blank, so the run is hidden again until the menu closes.

Leaving mid-run (`Back` on Main, or long-press from Main / Speed / Radio /
Buzzer) calls `restoreIdleDisplay()`. While `gate2.timer_state == ON` that
function blanks row 0 and returns. It does not clear row 1, and this loop
already skipped `Gate2_Timer_Action`. The next loop paints the live time on
row 0. Row 1 keeps whatever was last written: 16 spaces if `clearLine1` was
the last write, or a menu item such as `2/5 Speed` if the menu was redrawn
after the start. `Gate2_Timer_Action` only writes row 0. While the count is
on, a beam that was already sampled does not reprint row 1 either. Row 1
changes again at finish (`Finished`) or when a non-counting path prints
`Align laser`.

- `laser_timer_v2_rx.ino` `loop`, `functions_laser_timer_v2_rx.h` `Sense_Gate2`, `PollRadio`, `restoreIdleDisplay`
- `menu_rx.cpp` `handleEncoderNav` (`EncLongPress`), `actionMainSelect` (`MM_Back`)

### Confirmation toasts are redrawn immediately

Every select path except Stopwatch calls `showToast` and then
`renderCurrentMenu()` or `enterScreen()` in the same function. The strings
(`Speed ON`, `40 yd set`, `unchanged`, `Units: meters`, `Align beep ON`,
`Custom set`, and the matching OFF strings) do not remain on the LCD.
`toastActive()` still blocks in-menu encoder handling for 300 ms.
`"Starting..."` is left on screen by the Stopwatch handler. The next `loop()`
removes it before `toastTick()` expires the flag. `Timer()` runs first:

- count already `ON`: `Gate2_Timer_Action` prints the live seconds on row 0.
  The menu session skipped that updater, so `lastDisplayMs` is older than
  10 ms and this tick paints.
- a `CMD_GATE1_OPEN` in the arming loop, or at the top of the next one, sets
  `lastDisplayMs = 0`. The time replaces `Starting...` once `millis()` is
  10 ms past that packet.
- not counting: `refreshLine1WhenIdle()` → `restoreIdleDisplay()` paints the
  pairing screen if no valid packet has arrived yet, `Align laser` if the
  finish beam is broken, otherwise `Ready` or `No TX signal`.

The on-screen text is therefore gone within one display tick. The flag is
not. Expiry is not inside `showToast`. `loop()` remembers whether a toast was
active, calls `toastTick()`, and if the window just ended:

- menu still open → `menuRefresh()` (a second draw, 300 ms after the select
  handler already covered the toast)
- menu idle → `restoreIdleDisplay()`, which runs **after** `Timer()` in that
  `loop()`

If a count is running, expiry blanks row 0 and returns. Live seconds were
painted earlier in the same `loop()` and stay blank until the next 10 ms
display tick. If a finish is still inside its 1.5 s window, the same call
blanks the frozen time on row 0. A restored beam leaves row 1 on `Finished`;
a beam that is still broken becomes `Align laser` immediately. A bench run
that starts and finishes within 300 ms of Stopwatch can lose its result this
way, separate from the 1.5 s pairing-success timer.

- `menu_rx.cpp` `actionMainSelect`, `actionDistanceSelect`, `handleEncoderNav`
- `laser_timer_v2_rx.ino` `loop`
- `display_rx.cpp` `toastTick`
- `functions_laser_timer_v2_rx.h` `restoreIdleDisplay`

### Re-pair long-press returns to Radio

`MS_RePairing` treats `EncLongPress` like `EncPress`: `enterScreen(MS_Radio, RM_RePair)`.
Main, Speed, Radio, and Buzzer use long-press to exit to idle. `MS_Custom`
does not: that case `return`s before the shared `EncLongPress` handler, so the
event is consumed and the editor stays open. Leave it with a short press,
which saves.

- `menu_rx.cpp` `menuTick`, `handleEncoderNav`

### Finish while the start beam is still broken

RX will accept a new `CMD_GATE1_OPEN` as soon as `gate2.timer_state` is `OFF`.
TX emits that command every 50 ms while D2 is HIGH and `txTimerRunning` is
still set. `txTimerRunning` clears only inside `PollTxRadio` after
`CMD_GATE2_CLOSED` is read. A finish with gate 1 still occupied can therefore
start another RX count immediately, and TX can stay on `Timer counting` until
a later finish packet lands. After TX does accept the finish, it shows
`Pass laser` even if D2 is still HIGH.

- `functions_laser_timer_v2_tx.h` `Sense_Gate1`, `PollTxRadio`
- `functions_laser_timer_v2_rx.h` `stopTimerAtGate2`, `PollRadio`

### Floating gate input

Both sketches use `pinMode(gate_pin, INPUT)` and a raw `digitalRead`. There is
no pull-up and no debounce. An open J5 harness or a noisy beam module is a
start or finish edge.

- `laser_timer_v2_rx.ino` `setup`, `laser_timer_v2_tx.ino` `setup`

### Gate 2 already broken at start

On `CMD_GATE1_OPEN`, RX samples `gate2BeamWasBroken` from D2. Finish requires a
later rising edge. A misaligned or occupied finish gate starts the clock and
then appears “stuck running” until the beam restores and breaks again.

- `functions_laser_timer_v2_rx.h` `PollRadio` / `Sense_Gate2`

### Addition deadlines and `millis()` overflow

`millis()` is a 32-bit unsigned count. It wraps about 49.7 days after reset
(`2^32` milliseconds). The sketches use two different tests.

Subtraction (`now - start >= interval`) stays correct across that wrap. That
is the encoder step, the 50 ms button debounce, the 800 ms long-press
qualification, the 10 ms live-time cadence, the 500 ms heartbeat, the 50 ms
gate repeat, the 2 s link test (`millis() - lastRadioRxMs`), and the running
clock (`now - startMillis`). A count that crosses the wrap still shows the
elapsed seconds. Leave these as subtraction.

Addition stores `millis() + duration` and compares with `<` or `>=`. `delay()`
is not in this set: the 3 s boot splash, the TX `Link OK!` hold, and the
pairing retry gap are `delay()` calls.

| Deadline | Set | Test | Duration |
| --- | --- | --- | --- |
| `buzzerUntilMs` | `startRxBuzzer` / `startTxBuzzer` | `!= 0 && millis() < buzzerUntilMs` | 450 ms align, 700 ms finish |
| `toastUntilMs` | `showToast` | `!= 0 && millis() < toastUntilMs` | 300 ms |
| `finishedUntilMs` | `stopTimerAtGate2` (`now + 1500`; `now` is the pre-send `Sense_Gate2` sample) | `!= 0 && millis() < finishedUntilMs` keeps it; `>=` expires it | 1500 ms |
| `pairingSuccessUntilMs` | `PollRadio` on the first valid packet | `!= 0`, then `millis() >= pairingSuccessUntilMs` | 1500 ms |
| `splashUntilMs` | `tickRePairing` | `millis() >= splashUntilMs` | 1500 ms |
| `completeUntil` | local in `PollTxRadio` | `while (millis() < completeUntil)` | 1500 ms |

A sum of exactly 0 is inactive wherever the test requires `!= 0`.
`splashUntilMs` and `completeUntil` have no zero guard; a wrapped 0 still
fails `<` and passes `>=`.

**Armed in the last `duration` ms before the wrap.** The sum modulo `2^32` is
smaller than the current `millis()`, so `<` is false and `>=` is true on the
next test.

- TX: the finish `while` does not run. `printLaserImage()` replaces
  `Timer complete!` in that same `PollTxRadio` call. The 700 ms finish beep is
  its own deadline. Armed more than 700 ms and up to 1500 ms before the wrap,
  the hold is skipped and the beep still runs: `handleTxBuzzer()` at the end of
  `Sense_Gate1` sees an unwrapped `buzzerUntilMs`. Inside the last 700 ms
  (including a sum of exactly 0) that deadline wraps too,
  and the call takes the `noTone` branch. The 450 ms start beep fails only in
  its own last 450 ms.
- RX, menu closed: `Timer()` calls `refreshLine1WhenIdle()` after
  `stopTimerAtGate2`. The keep test fails, so `restoreIdleDisplay()` blanks
  row 0 and, while D2 stays HIGH, writes `Align laser` before `loop()`
  returns. The frozen time and `Finished` do not remain. The finish send can
  change this. The deadline is the pre-send `now + 1500`, and the keep test
  uses `millis()` after the send. A send that is still on the high side of the
  clock makes a wrapped deadline look expired. A send that crosses the wrap
  leaves both numbers small, and the rest of the 1.5 s then counts: a 1000 ms
  send that starts 100 ms before the wrap leaves about 500 ms of `Finished`.
- RX, menu open: `Timer()` is not called, so that same-loop wipe does not run.
  The next `Sense_Gate2` takes the expiry branch, `restoreIdleDisplay()`
  returns immediately because the menu is active, and the `Finished` reprint
  stops because the variable is now 0. The painted time stays until the next
  menu draw.
- A wrapped toast never reports `toastActive()`, so it does not block encoder
  input and does not take the toast-expiry blank. `Starting...` is still
  replaced on the next loop by `Timer()` or `restoreIdleDisplay()`.
- A wrapped `pairingSuccessUntilMs` expires in the `tickFirstPairing()` call
  later in that same `loop()`, which calls `restoreIdleDisplay()`. If that
  packet also started the clock, the blank row 0 is repainted by
  `Gate2_Timer_Action` in the same loop (`lastDisplayMs` was set to 0). The
  later 1.5 s pairing-expiry blank does not happen.
- A wrapped re-pair `splashUntilMs` would enter Main on the next `menuTick`
  instead of holding 1.5 s. The second drain that sets it is the one the
  re-pair note already treats as unreachable.

**Checker skipped across the wrap.** If the stored deadline is still below
`2^32` and nothing tests it before `millis()` wraps, the comparison is true
again (`small < large`). The interval stays open until `millis()` reaches that
stored value, about 49.7 days later. Checks that run every `loop()` expire on
time. `waitForEncoderRelease()` and the TX long-press release wait are the
stalls that skip them. The TX complete `while` is its own checker: an
unwrapped deadline exits the loop before the wrap, and a wrapped one never
enters. That hold does not stick for 49.7 days.

- `finishedUntilMs` left open: `refreshLine1WhenIdle()` keeps returning, and a
  beam that stays broken reprints `Finished` on every `Sense_Gate2`. Clearing
  the beam does not restore idle; that edge calls `restoreIdleDisplay()` only
  when `finishedUntilMs == 0`. The next armed `CMD_GATE1_OPEN` writes 0, and
  so does a power cycle.
- `buzzerUntilMs` left open: `handleRxBuzzer` / `handleTxBuzzer` keep calling
  `tone()` until the stored deadline. `noTone()` does not run at the original
  end of the beep.
- `toastUntilMs` left open: `handleEncoderNav` drops every event, including
  the long-press that leaves the menu. An idle long-press still opens the menu
  (`checkEncoderOpensMenu` ignores the flag) and then cannot leave it.
- `pairingSuccessUntilMs` left open: `tickFirstPairing()` returns immediately
  on every call. When `millis()` later reaches the stored value it calls
  `restoreIdleDisplay()` once and blanks row 0.

The 800 ms qualification still uses subtraction, so it completes across the
wrap. Only the release wait after it skips `handleTxBuzzer()`.

- `display_rx.cpp` `showToast`, `toastTick`, `toastActive`
- `functions_laser_timer_v2_rx.h` `startRxBuzzer`, `handleRxBuzzer`, `stopTimerAtGate2`, `Sense_Gate2`, `refreshLine1WhenIdle`, `tickFirstPairing`
- `functions_laser_timer_v2_tx.h` `startTxBuzzer`, `handleTxBuzzer`, `PollTxRadio`, `Sense_Gate1`
- `menu_rx.cpp` `tickRePairing`, `menuTick`, `handleEncoderNav`
- `encoder_rx.cpp` `waitForEncoderRelease`

### Other notes

- TX encoder long-press blocks on release; rotation is unused; menu stub only
- Macros `OPENED` / `CLOSED` are unused
- RX `D8` is driven high as `sd_cs_pin`; no SD code and no SD part on the BoM
- Align beep only on a **new** beam-break while not counting
- Custom distance encoder always steps yards, even when the LCD shows meters. Eight yard pairs inside 1–99 share one rounded meter label (40 yd and 41 yd both read `37 m`). Outside that range, -1 and 0 both read `0 m`, and 99 and 100 both read `91 m`. CW moves a value only while it is below 99; CCW moves it only while it is above 1. Long-press does not leave that screen; short press always saves
- Speed ON/OFF is independent of the stored yard value
- Timeouts stored as `millis() + duration` are not wrap-safe. The subtraction intervals (clock, link, heartbeat, gate repeat, encoder qualification) are. See the addition-deadline note.

## 8. Build / flash assumptions

No PlatformIO, Makefile, or library version pins exist in-tree.

| Item | Assumption |
|------|------------|
| Board | ATmega328P (Arduino Nano v3.x on the shared PCB) |
| IDE | Arduino IDE; open the sketch **folder** as the project root |
| Libraries | `RF24` (TMRh20), `SPI`, `Wire`, `LiquidCrystal_I2C`, `EEPROM` (RX). No version pin. Stock `FAILURE_HANDLING` is on in v1.4.9–v1.6.2; `write(multicast=true)` timing differs across that range (ack pitfalls) |
| Debug | No `Serial` output. Status is the LCD text in the runbook. |
| LCD | I2C `0x27`, 16×2; constructed in each `.ino` |
| Radio | nRF24L01+PA+LNA, CE=9, CSN=10, SPI D11/D12/D13, channel 108, 250 kbps, CRC-16, 2-byte payload |
| Gate polarity | Beam broken = `HIGH` on D2 |

Buzzer on `D1` shares the Nano hardware UART TX line — disconnect or expect
flaky USB uploads while the buzzer is loaded.

Both sketches construct `LiquidCrystal_I2C lcd(0x27, 16, 2)` and then call
`init()`, `backlight()`, and `begin(16, 2)`, plus `createChar`, `setCursor`,
`print`, and `clear`. The I2C LCD library has to provide that 3-argument
constructor and those methods, including `init()`. The tree does not pin a
library version.

## 9. Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `Radio not found` with `Waiting for link` still on row 1 | `radio.begin()` failed and `setup()` halted. Only row 0 is overwritten. Wiring, CE/CSN 9/10, SPI D11–D13, or 3.3 V radio power (`docs/hardware-production.md`). Board `+3V3` is U2, not the Nano 3.3 V pin. Probe TP3 (`+3V3`) against TP4 (GND). |
| No serial output | Expected. v2 never calls `Serial`. D1 is the buzzer. |
| TX stuck on `Pairing...` | `sendPacket(CMD_PING, true)` keeps returning false. On stock RF24 v1.4.9–v1.5.0, a call that never sees `TX_DS` or `MAX_RT` takes about 1 s, not 100 ms, and still returns false. Power RX first; check channel 108 and antennas. A true return is still not an RX ACK. |
| TX `Link OK!` while RX stays on `Pairing...` | Stock RF24 v1.6.0–v1.6.2 can return true from `write()` after two ~95 ms timeouts when neither `TX_DS` nor `MAX_RT` is set. `enableDynamicAck()` is never called. Trust the RX screen, not the TX splash. |
| RX does not hold `Link OK!` | Expected. Idle restore runs in the same `loop()` as the first valid packet. TX is the unit that holds `Link OK!` for 1.5 s. |
| Result time vanishes just after a very fast first run | The first valid packet was less than 1.5 s before `pairingSuccessUntilMs` expired during the result. `restoreIdleDisplay()` blanks row 0. If the finish window is still open, the same `loop()`’s `Sense_Gate2()` writes `Finished` back on row 1 when the beam is still broken. `Align laser` remains in that case only when start and finish shared the first packet’s `millis()` and both 1.5 s windows end together. |
| RX stays on pairing | No packet with `magic==0xA5` received. Confirm TX is transmitting on `"00002"`. RX starts listening only after the 3 s splash and `initRadio`. If TX is already on `Timer counting` with the start beam restored, it sends no heartbeat; break the start beam again, or power-cycle TX. |
| `Align laser` missing while pairing | Expected until the first valid packet. `restoreIdleDisplay()` keeps the pairing screen while `rxAwaitingFirstLink` is true. |
| RX `No TX signal` | No valid packet within 2 s; TX heartbeats only when idle **and** beam restored. Occupied start beam after pairing also suppresses pings. Same symptom after a disarmed gate-1 break: TX stays on `Timer counting` and sends nothing once the beam restores. The link test is also skipped during a count and during `Finished`; see the next row. |
| `No TX signal` just after a finished run | Expected when the finish beam is clear and the last packet is older than 2 s at result expiry. A start beam restored more than 500 ms before the finish does that: TX sends nothing through the run and the 1.5 s complete hold, then one ping if the beam is clear. Row 1 is `No TX signal` until that ping arrives. If the start beam is still broken, repeats stop when `txTimerRunning` clears, so the line can remain until that beam restores. A finish beam that is still broken shows `Align laser` instead. |
| `No TX signal` ends with `d`, `s`, or `*` | The no-link literal is 15 characters and does not clear column 15. The menu row just left filled it: `7/9 Custom 40 yd` leaves `d`, `8/9 Units meters` leaves `s`, and a selected `7/9 Custom 37m *` leaves `*`. `Ready` or `Align laser` writes over it. |
| RX `Align laser` | Gate 2 pin is `HIGH` while not counting; realign or check polarity. After `Finished`, this is expected if the beam is still occupied. |
| `Align laser` but no beep | Receiver is disarmed (`Sense_Gate2` is not running), or the beam was already broken when Stopwatch was armed, so it was not a new edge. |
| TX `Gate 1 crossed` / `Align laser` while idle | Start beam is occupied (`gateWasOpen` true); restore then re-break to start. |
| LCD blank / garbage | Backpack not `0x27`, or J3 harness not `+5V / SCL / SDA / GND`. |
| Sketch fails in `LiquidCrystal_I2C` | Each `.ino` constructs `lcd(0x27, 16, 2)` and calls `init()`, `backlight()`, and `begin(16, 2)`. Use a library that provides that constructor and `init()`. |
| Encoder turns ignored | CLK/DAT have no MCU pull-ups; J4 is `+5V / SW / CLK / DAT / GND`. A press in the same poll overwrites a step. Menu does not wrap past the last item. |
| Timing never starts | Arm **Stopwatch** before breaking gate 1. Arming also `flush_rx()`. After any RX reboot, re-arm — EEPROM does not store armed state. |
| Clock starts but never finishes | Finish needs a **new** D2 rising edge while counting. If the beam was already broken at `GATE1_OPEN`, restore then re-break. |
| Clock does not restart mid-run | Expected: extra `GATE1_OPEN` while `gate2.timer_state == ON` is ignored for timing. Same if Stopwatch is selected again during a live run. |
| Speed line on first finish without menu | Expected: Speed defaults ON at 40 yd. |
| Distance set but no speed on finish | Speed toggle is independent; turn Speed ON. Custom confirm does not enable it. |
| Custom meters knob seems stuck | Eight yard pairs share one rounded label, so one detent leaves the text unchanged. Default 40 yd and 41 yd both show `37 m`. Speed still uses yards: 40 yd / 5.00 s is 16.4 MPH (26.3 KPH); 41 yd / 5.00 s is 16.8 MPH (27.0 KPH). |
| Menu works before `Link OK` | Expected: long-press is allowed before the first packet. |
| No speed line | Enable Speed and set distance; `printSpeed` runs only when `distance == ENABLED`. |
| Flaky upload / serial | Buzzer shares `D1` / Nano TX. |
| Re-pair never auto-exits | Packet drain before `tickRePairing` sees `radio.available()`; leave with a press. |
| Second run starts without menu | Expected: `timer_state` stays `ENABLED` until power-cycle. |
| Clock restarts at the finish line | Start beam still broken. TX repeats `GATE1_OPEN` every 50 ms until it reads `CMD_GATE2_CLOSED`, and RX is still armed. |
| TX shows `Pass laser` while the start beam is broken | Expected immediately after the 1.5 s complete screen. `printLaserImage()` does not read D2. Restore the beam, then break it again. |
| Random starts or finishes | D2 is a floating input with no debounce. Check the J5 harness and that the sensor idles LOW. |
| Setting change shows no toast, knob dead briefly | Expected. Select handlers redraw the menu over the toast; in-menu encoder input is ignored for 300 ms. |
| `Starting...` disappears at once | Expected. The next loop paints the live time if a count is running, otherwise the idle or pairing screen. The 300 ms flag does not hold the text. |
| Top row blanks about 300 ms after Stopwatch | Toast expiry calls `restoreIdleDisplay()` after `Timer()` has already painted. During a count it clears row 0 until the next 10 ms tick. During `Finished` the frozen time stays cleared. A beam that is still broken also replaces row 1 with `Align laser`. |
| Custom long-press does not leave the editor | Expected. The editor returns before the idle-exit handler. Turning during the rest of the hold still changes yards. Short press saves, even if the value did not change. There is no cancel. |
| Finish missed while the encoder is held after a click | `waitForEncoderRelease()` does not sample D2. A beam that breaks and clears before release is not an edge anymore. A beam still broken at release still counts. |
| Meters preset looks like the yard number | 5 yd, 2 yd, and 1 yd round to `5m`, `2m`, and `1m`. The stored value is still yards. |
| TX beep lasts until the encoder is released | The long-press wait does not call `handleTxBuzzer()`, so `tone()` runs past `buzzerUntilMs`. |
| RX beep lasts until the encoder is released | Menu open waits in `checkEncoderOpensMenu()` before `handleRxBuzzer()`. A select, custom confirm, or re-pair cancel waits inside `menuTick()` after it. `tone()` runs past `buzzerUntilMs` until the next loop can call `noTone()`. An armed menu still starts the align beep. |
| Re-pair long-press returns to Radio | Expected. On that screen long-press cancels like a short press. It does not exit to idle. |
| Menu row replaced by `Align laser` or `Finished` | Menu was open while armed. `Sense_Gate2` paints the LCD. `Align laser` stays covered until the next encoder event. `Finished` is rewritten on row 1 every loop while the beam stays broken and the 1.5 s window is open, so an encoder redraw of that row lasts until the next loop. The finish still counts. |
| TX never shows complete | RX must send `CMD_GATE2_CLOSED` on `"00001"`; TX only handles it while `txTimerRunning`. A finish burst that arrives during the single `CMD_GATE1_CLOSED` transmit is missed, and neither side retries it. A gate-1 break while RX is disarmed latches the same screen. A TX reboot clears `txTimerRunning`, so a finish from the earlier run is ignored. Power-cycle TX, or arm RX and complete a new crossing. |
| Bottom row keeps a menu item during the run | The menu was closed, or redrawn, while a count was already going. Exit blanks only row 0. Time returns on the next loop; row 1 stays until `Finished`. |
| Time jumps forward when the menu closes | Expected. The menu hides the live digits and does not change `startMillis`. The next paint includes the seconds the menu was open. A finish taken with the menu still open uses that same start. |
| Custom row has no `*` in yards mode | Expected. `7/9 ` leaves 12 columns; `Custom 40 yd *` is 14 and `Custom 5 yd *` is 13, so the marker is clipped (`7/9 Custom 40 yd`, `7/9 Custom 5 yd `). Preset row 0 still shows `*`. Meters mode keeps it (`7/9 Custom 37m *`). |
| Radio row stays `Link OK` after TX is off | The menu samples `lastRadioRxMs` only when it renders. Press that row to refresh. |
| Next TX start ignored | The start beam is still broken when the 1.5 s complete hold, or a TX long-press wait, ends, so `gateWasOpen` stays true. Restore the beam, then break it. A break that begins and ends inside that wait is not sampled. A break that is still present when the wait ends is handled on that later read. |
| Menu opens on Speed | The knob moved while the long-press that opens the menu was still held. Detents inside `waitForEncoderRelease()` are not counted. The next loop applies at most one rising CLK edge. `EncCW` steps Stopwatch to Speed; `EncCCW` stays on Stopwatch. |
| Re-pair long-press leaves the Re-pair row | Same deferred step. `EncCW` steps to Back; `EncCCW` steps to the link row. A short press does not defer a step. |
| Finish line looks tighter after 10 s | Expected when the time field grows and speed stays at column 8. 40 yd / 10.00 s in meters mode is `10.00s  13.2KPH`. The same run in yards is 8.2 MPH at column 9, so the gap stays three spaces (`10.00s   8.2MPH`). |
| 99 yd in 10.00 s prints `20.2MPH` | Expected. float32 value is 20.249998; `Print::printFloat` adds 0.05 and truncates. It is not 20.3. Meters for that run is `32.6KPH`. |
| Time shows, then a pause, then a short `Finished` | `CMD_GATE2_CLOSED` is sent before `Finished` is drawn. `finishedUntilMs` counts from the beam edge, so a ~1 s send (stock RF24 v1.4.9–v1.5.0, flags never set) uses most of the 1.5 s window. |
| Stopwatch selected again and the finish beam does nothing | The arm handler re-samples D2 and leaves the clock running. A beam that is already HIGH is not a new edge. Restore it, then break it again. |
| Stored yards outside 1–99 | EEPROM load does not clamp. CW adds one only below 99, and CCW subtracts one only above 1. One click toward the range turns 0 into 1 and 100 into 99. One click from -1 or 101 is still outside 1–99. A short press saves the number on screen. `printSpeed` uses the stored yards either way. The Custom menu row keeps 12 label columns: `7/9 Custom 100 y`, `7/9 Custom -40 y`. The editor still shows `Set: 100 yd` / `Set: -40 yd`. |
| Meters editor looks stuck on `0 m` or `91 m` | -1 and 0 both display `0 m`. 99 and 100 both display `91 m`. The first click that crosses -1 → 0 or 100 → 99 changes the yards a short press will save and leaves the meter text as it is. |
| Finish shows `0.0`, `nan`, or `inf` | Stored yards are 0 or negative, or the start and finish share a `millis()` tick. 0 yd / 5.00 s is `5.00s    0.0MPH`. Same-tick finish at 0 yd is `0.00s   nanMPH`. Same-tick finish at 40 yd is `0.00s   infMPH` (column 8). Same-tick finish at -40 yd is `0.00s    infMPH` (column 9; the text is still `inf`). -40 yd / 5.00 s is `-16.4MPH` from column 9, so the visible row ends `5.00s    -16.4MP`. |
| Armed unit misses a short start; TX stays on `Timer counting` | Menu-open release wait leaves the radio listening and does not call `radio.read()`. Three payloads fill the RX FIFO and a later one is rejected. Three idle heartbeats (500 ms apart) do that. A start whose beam restores before a later repeat is read never starts the clock. A beam that stays broken is retried every 50 ms after the FIFO is drained. |
| Finish time vanishes as the menu opens | The finish beam broke during the menu-open hold and was still broken at release, while a count was already running. That loop paints the result, then paints Main over it. The next loop writes `Finished` on row 1 again while the beam stays broken and the 1.5 s window is open. The hold is not part of that 1.5 s; the finish send is. |
| Unit left on for about 49.7 days: `Timer complete!` or `Finished` vanishes at once, a beep never starts, or a beep / `Finished` screen / menu lock continues | An addition deadline (`millis() + duration`) was armed in the last duration milliseconds before `millis()` wraps, or a button-hold skipped its check across the wrap so the interval reads as active until `millis()` reaches that stored value again. Heartbeats, the link timeout, and the running clock use subtraction and are unaffected. Power-cycle clears a stuck RAM deadline. A new armed start also clears a stuck `finishedUntilMs`. |

## 10. Change checklist

When changing the radio contract or pin map:

1. Edit all three `radio_protocol_v2.h` copies in the same commit (or switch sketches to a single include).
2. Keep TX write / RX listen addresses matched (`"00002"` primary, `"00001"` return).
3. Re-test: power RX first, pairing screens on both units, menu-before-link, Stopwatch arm, gate-1 start, gate-2 finish (including finish-beam-already-broken and start-beam-still-broken), TX complete UI (idle art while D2 still HIGH), a second run without re-arming, and a receiver power-cycle (must re-arm).
4. If GPIO or harness pinouts change, update both sketches and `docs/hardware-production.md`.
5. If `SettingsBlock` layout changes, bump magic off `0x52` and add a migration — load does not version fields. Adding persistent arming requires a new field; today `timer_state` is RAM-only. TX will still latch `txTimerRunning` on a gate-1 edge if that field stays local to RX.
6. Menu item labels drawn with `lcdPrintMenuItemLine` have 12 columns after `N/M `. Re-check yards-mode Custom (`Custom 40 yd *` is 14 and currently loses the `*`; `Custom 100 yd *` is 15 and becomes `7/9 Custom 100 y`) before lengthening a label.
7. If `yardsToDisplayMeters` changes, re-check the eight yard pairs that share one meter label. Today 40 yd and 41 yd both display as `37 m`. Outside 1–99, -1 and 0 both display as `0 m`, and 99 and 100 both display as `91 m`. The knob does not clamp a loaded value: 0 and 100 enter 1–99 in one click toward the range; -1 and 101 do not. Finish speed still uses the stored yards.
8. Finish speed is drawn at column 8 or 9, not after the time string. Re-check the 5.00 s, 10.00 s, and 100.00 s rows, and a speed ≥ 100, if `printSpeed` or the time pad changes. `lcdPrintLine` does not clip; `lcdPrintMenuItemLine` does. 99 yd / 10.00 s is float32 `20.2MPH`, not 20.3. Non-positive yards change the cursor test: 0 yd / 5.00 s is `0.0` at column 9, a same-tick 0 yd finish is `nan` at column 8, and every finite negative speed also starts at column 9.
9. `requireAck=true` is RF24 `multicast`, and `enableDynamicAck()` is not called. Re-test pairing and the finish send on the RF24 version you flash. Stock v1.4.9–v1.5.0 returns false after ~95 ms per `write()` when no `TX_DS`/`MAX_RT` flag appears (about 1 s per `sendPacket`). Stock v1.6.0–v1.6.2 can return true after two such waits. `Finished` is timestamped before that send returns.
10. The menu-open release wait runs after `PollRadio()` and leaves the radio in its current mode. RF24's RX FIFO is 3 levels; a fourth payload is rejected until the next loop reads. The finish send is the opposite: `stopListening()` for the write, so those payloads are not stored.
11. New timeouts must use unsigned subtraction (`now - start >= ms`). `toastUntilMs`, both buzzers, `finishedUntilMs`, `pairingSuccessUntilMs`, `splashUntilMs`, and TX `completeUntil` are `millis() + duration`. Armed in the last duration milliseconds before `millis()` overflows, they look already expired. A check skipped across that overflow (encoder release wait) leaves them active for about 49.7 days. The live clock, link timeout, heartbeat, and gate repeat already use subtraction.
12. `No TX signal   ` is 15 characters and does not clear row 1 column 15. A full-width menu row (`7/9 Custom 40 yd`, `8/9 Units meters`, selected `7/9 Custom 37m *`) leaves its last character there until `Ready` or `Align laser` (both 17) overwrites it. The link test does not run while `gate2.timer_state == ON` or while the 1.5 s result window is open.

Hardware pin map and fab artifacts: [`hardware-production.md`](hardware-production.md).
