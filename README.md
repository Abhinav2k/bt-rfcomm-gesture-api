# Bluetooth RFCOMM Gesture Telemetry API

Protocol specification and event schema for passively receiving raw physical touch-gesture telemetry (`SingleTap`, `DoubleTap`, `TripleTap`, `Hold`) from TWS audio devices over Bluetooth Classic RFCOMM on Windows — including gestures that Windows normally drops or ignores (`VoiceAssistant`, unassigned single taps, and local toggles).

## Why this exists

On Windows 10/11, standard audio endpoints do not expose a HID keyboard interface:
- **AVRCP media commands** (`Next`, `Previous`, `Play/Pause`) bypass `WH_KEYBOARD_LL`, `WM_INPUT`, and `HSHELL_APPCOMMAND`, routing directly into WinRT `SystemMediaTransportControls` (SMTC).
- **HFP assistant triggers** (`AT+BVRA=1` on UUID `0000111e-...`) are consumed by the kernel `bthhfenum.sys` / `BTAGService` stack, while `Windows.ApplicationModel.ConversationalAgent` is gated (`UnauthorizedAccessException` for unpackaged desktop apps).
- **Vendor telemetry RFCOMM channels** remain readable from standard user-mode applications via `Windows.Devices.Bluetooth.Rfcomm.RfcommDeviceService` + `StreamSocket` **without** requiring administrator rights, driver modification, or disabling Hands-Free Telephony.

## Discovered RFCOMM Endpoints

| Service Name / Role | RFCOMM Service UUID | Behavior on Connect & Gesture |
| :--- | :--- | :--- |
| `oppointeraction` (OPOv1 Telemetry) | `0000079a-d102-11e1-9b23-00025b00a5a5` | Connects without handshake; passively streams `0xAA ... 0x04 0x02 ... 0xF1` touch-gesture frames in real time |
| `FastPair_RFCOMM` (GFPS) | `df21fe2c-2515-4fdb-8886-f12c4d67927c` | Connects and emits Fast Pair frames (e.g. battery status `03-03-00-03-<L>-<R>-<Case>`) |
| `WATCH` | `99999999-9999-9999-9999-999999999999` | Accepts socket connection; silent during tested touch gestures |
| Hands-Free AG (`HFP`) | `0000111e-0000-1000-8000-00805f9b34fb` | Claimed exclusively by Windows `BthHFEnum` / `BTAGService` |

## Key Finding: OS-Ignored Triggers

Because Windows has no native driver for `0000079a-d102-11e1-9b23-00025b00a5a5`, gestures mapped to phone-only or unassigned actions still broadcast full side/tap/action packets to the PC without triggering unwanted Windows media actions:
- **Triple-Tap Left** (mapped to Voice Assistant `0x03`) → Emits a unique frame (`F1-01-01-03-03-02-...`) with zero OS side effects.
- **Single-Tap Left / Right** (`0x01`) → Emit distinct `Left` (`01`) vs `Right` (`02`) frames with zero OS side effects when single-tap playback is inactive.
- **Double-Tap Left** (Game Mode `0x11`) → Emits gesture frame + `05-00` state frame with zero Windows media side effects.

## Contents

- [SPEC.md](SPEC.md) — Wire framing, `0xF1` gesture byte layout, decoding rules, and integration contract
- [schemas/gesture-event.schema.json](schemas/gesture-event.schema.json) — JSON Schema for normalized gesture events
- [examples/captured-frames.md](examples/captured-frames.md) — Verified raw hex captures and OS correlation logs
