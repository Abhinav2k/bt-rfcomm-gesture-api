# Wire Protocol & API Specification

## 1. Transport Connection

- **Profile:** Bluetooth Classic RFCOMM (SPP-style stream)
- **Target Service UUID:** `0000079a-d102-11e1-9b23-00025b00a5a5`
- **Windows API:** `BluetoothDevice.GetRfcommServicesForIdAsync(RfcommServiceId.FromUuid(...))` → `StreamSocket.ConnectAsync(service.ConnectionHostName, service.ConnectionServiceName)`
- **Authentication / Handshake:** **None required for passive read-only telemetry.** Connecting and awaiting `InputStream.ReadAsync` immediately receives initial link state and subsequent physical tap notifications.

## 2. Common Frame Envelope (`OPOv1`)

Every observed packet on `0000079a-d102-11e1-9b23-00025b00a5a5` begins with magic byte `0xAA`:

| Byte Offset | Field | Value / Formula | Description |
| :--- | :--- | :--- | :--- |
| `0` | `magic` | `0xAA` | Frame start marker |
| `1` | `frameLen` | `totalBytes - 2` | Remaining byte count after bytes `0..1` |
| `2..3` | `reserved` | `0x00 0x00` | Observed constant zero |
| `4` | `category` | `0x00`, `0x04` | Event/command category (`0x04` for control/gesture notifications) |
| `5` | `subCommand` | `0x02`, `0x05` | Sub-type (`0x02` for asynchronous state/gesture push) |
| `6` | `sequence` | `0x00`, `0x02` | Sequence / direction byte (`0x00` on async `0x04 0x02` events) |
| `7` | `payloadLen` | `frameLen - 7` | Length of payload starting at byte `9` |
| `8` | `flag` | `0x00` | Observed separator/flag byte |
| `9..end` | `payload` | `payloadLen` bytes | Event-specific payload |

## 3. Touch Gesture Notification (`0x04 0x02` + `0xF1`)

When a physical tap or hold is recognized on either earbud, the firmware emits an `0x04 0x02` packet whose payload begins with `0xF1` (minimum 15 total bytes):

| Byte Offset | Field | Type | Observed Values |
| :--- | :--- | :--- | :--- |
| `0..8` | Header | `bytes[9]` | `AA [total-2] 00 00 04 02 00 [total-9] 00` |
| `9` | `eventType` | `uint8` | `0xF1` — Physical touch gesture notification |
| `10` | `side` | `uint8` | `0x01` = Left earbud, `0x02` = Right earbud |
| `11` | `reserved1` | `uint8` | `0x01` (observed constant) |
| `12` | `gesture` | `uint8` | `0x01` = SingleTap, `0x02` = DoubleTap, `0x03` = TripleTap, `0x06` = Hold |
| `13` | `actionCode` | `uint8` | Configured action ID (see Action Table below) |
| `14` | `reserved2` | `uint8` | `0x02` (observed constant) |
| `15..end` | `interTapGaps` | `uint16_le[]` | `(n - 1)` little-endian 16-bit timing intervals between taps for `n`-tap gestures (`0` items for SingleTap/Hold, `1` item for DoubleTap, `2` items for TripleTap) |

### Observed Action Codes (`b[13]`)

| Code | Meaning | Also Triggered Windows OS Event? |
| :--- | :--- | :--- |
| `0x01` | Single tap (unassigned / inactive Play-Pause) | No (`SMTC` did not fire) |
| `0x03` | Voice Assistant | **No** (OS-ignored; ideal custom trigger) |
| `0x05` | Previous Track | Yes (`SMTC_BUTTON: Previous`) |
| `0x06` | Next Track | Yes (`SMTC_BUTTON: Next`) |
| `0x0B` | Volume Up | Yes (Volume / Audio endpoint change) |
| `0x0C` | Volume Down | Yes (Volume / Audio endpoint change) |
| `0x11` | Game Mode Toggle | No (followed ~1 ms later by state frame `04 02 00 02 00 05 00`) |

## 4. Other Observed Telemetry Frames

### Initial Connection Greeting (`0x00 0x05`)
```text
AA 0C 00 00 00 05 02 05 00 00 00 00 00 00
```
Sent immediately upon opening the RFCOMM socket on `0000079a-d102-11e1-9b23-00025b00a5a5`.

### State Change Push (`0x04 0x02 ... 0x05 0x00`)
```text
AA 09 00 00 04 02 00 02 00 05 00
```
Observed 1 ms after `Left | DoubleTap | GameMode (0x11)`.

### Fast Pair RFCOMM (`df21fe2c-2515-4fdb-8886-f12c4d67927c`)
On connect, emits Google Fast Pair stream packets, including model/address/battery reporting:
- `03-01-00-03-<model-id-3B>` (Group `0x03` Device Info, Code `0x01` Model ID)
- `03-02-00-06-<ble-addr-6B>` (Group `0x03` Device Info, Code `0x02` Active BLE Address)
- `03-03-00-03-<L>-<R>-<Case>` (Group `0x03` Device Info, Code `0x03` Battery: e.g. `64-64-FF` -> Left=`0x64` 100%, Right=`0x64` 100%, Case=`0xFF` unknown)

## 5. Stream Parsing & Trigger Contract

Because RFCOMM is a byte stream (multiple frames may coalesce or split across `ReadAsync` calls):

1. Buffer incoming bytes from the RFCOMM `InputStream`.
2. Scan for `buf[0] == 0xAA` and ensure `buf.Length >= 2`.
3. Compute `totalLen = 2 + buf[1]`. Wait until `buf.Length >= totalLen`.
4. Extract frame `f = buf[0..totalLen]` and advance buffer.
5. Match gesture event if:
   - `f.Length >= 15`
   - `f[4] == 0x04 && f[5] == 0x02 && f[9] == 0xF1`
6. Emit normalized event conforming to [schemas/gesture-event.schema.json](schemas/gesture-event.schema.json).
7. Reconnect automatically when the Bluetooth device disconnects or reconnects (`DeviceWatcher` monitoring `BluetoothDevice`).
