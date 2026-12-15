# Captured Raw Frames & OS Behavior

All frames below were captured live over Windows 11 Bluetooth Classic RFCOMM without any prior handshake or driver modification.

## 1. Gesture Frames (`0000079a-d102-11e1-9b23-00025b00a5a5`)

| Gesture Performed | Raw Hex (`oppointeraction`) | Decoded Fields | Windows OS Layer Result |
| :--- | :--- | :--- | :--- |
| **Single Tap (Left)** | `AA-0D-00-00-04-02-00-06-00-F1-01-01-01-01-02` | `Left`, `SingleTap (0x01)`, `Action 0x01`, gaps=`[]` | No SMTC / HID / Keyboard event |
| **Single Tap (Right)** | `AA-0D-00-00-04-02-00-06-00-F1-02-01-01-01-02` | `Right`, `SingleTap (0x01)`, `Action 0x01`, gaps=`[]` | No SMTC / HID / Keyboard event |
| **Double Tap (Left)** | `AA-0F-00-00-04-02-00-08-00-F1-01-01-02-11-02-6D-00` | `Left`, `DoubleTap (0x02)`, `GameMode (0x11)`, gaps=`[109]` | Followed 1 ms later by `AA-09-00-00-04-02-00-02-00-05-00`; no SMTC event |
| **Double Tap (Right)** | `AA-0F-00-00-04-02-00-08-00-F1-02-01-02-06-02-67-00` | `Right`, `DoubleTap (0x02)`, `Next (0x06)`, gaps=`[103]` | Fired `[SMTC_BUTTON] Next (6)` |
| **Triple Tap (Left)** | `AA-11-00-00-04-02-00-0A-00-F1-01-01-03-03-02-37-00-6D-00` | `Left`, `TripleTap (0x03)`, `VoiceAssistant (0x03)`, gaps=`[55, 109]` | No SMTC / HID / Keyboard event |
| **Triple Tap (Right)** | `AA-11-00-00-04-02-00-0A-00-F1-02-01-03-05-02-34-00-33-00` | `Right`, `TripleTap (0x03)`, `Previous (0x05)`, gaps=`[52, 51]` | Fired `[SMTC_BUTTON] Previous (7)` |
| **Hold (Left)** | `AA-0D-00-00-04-02-00-06-00-F1-01-01-06-0C-02` | `Left`, `Hold (0x06)`, `VolDown (0x0C)`, gaps=`[]` | Volume Down via Windows audio stack |
| **Hold (Right)** | `AA-0D-00-00-04-02-00-06-00-F1-02-01-06-0B-02` | `Right`, `Hold (0x06)`, `VolUp (0x0B)`, gaps=`[]` | Volume Up via Windows audio stack |

## 2. Initial Handshake / State Frames

- **`oppointeraction` on connect:**
  `AA-0C-00-00-00-05-02-05-00-00-00-00-00-00`
- **`FastPair_RFCOMM` (`df21fe2c-2515-4fdb-8886-f12c4d67927c`) on connect (device-specific IDs redacted):**
  - `03-01-00-03-XX-XX-XX` (3-byte Model ID)
  - `03-02-00-06-XX-XX-XX-XX-XX-XX` (6-byte BLE address)
  - `03-03-00-03-64-64-FF` (Battery: Left 100%, Right 100%, Case unknown)
