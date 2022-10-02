This article summarizes the current analysis status of the address map for the data transfer.

## Basic messages

When controlling something, such as moving a fader, DT1 message(s) is broadcasted based on the address map defined on the document below. I have not tested the control of the scene feature yet.
- [m200i_manual_midi_e03.pdf](https://static.roland.com/assets/media/pdf/m200i_manual_midi_e03.pdf)

## Packed parameters
| Address | Data | Contents |
| --- | --- | --- |
| `20400000` - `20412f2D` | - | Packed parameters such as input/output board/patchbay/channels. |

## Sync-knob messages

| Address | Data | Direction | Contents |
| --- | --- | --- | --- |
| `61000100` | `7F` | M-200i -> iPad | Lightning device disconnects sync-knob. Suspected to indicate now accepting sync-knob. |
| `61000200` | `7F` | M-200i -> iPad | The knob is rotated left. |
| `61000200` | `01` | M-200i -> iPad | The knob is rotated right. |
| `61020000` | `01`/`00` | M-200i -> iPad | Up button is pressed/released. |
| `61020001` | `01`/`00` | M-200i -> iPad | Down button is pressed/released. |
| `61020002` | `01`/`00` | M-200i -> iPad | Left button is pressed/released. |
| `61020003` | `01`/`00` | M-200i -> iPad | Right button is pressed/released. |
| `61020006` | `01`/`00` | M-200i -> iPad | Function button is pressed/released. |

M-200i will send which button is pressed. Then, the iPad will send an associated control message.

When enabling sync-knob, these messages are sent.
```
iPad: RQ1 0x10 0x61000100 00000003
M-200i: DT1 0x10 0x61000100 7f 00 7f
iPad: DT1 0x10 0x61000000 00 00 00 00 01
M-200i: DT1 0x10 0x61000100 07
M-200i: DT1 0x10 0x61000000 01 00 00 00 00
iPad: DT1 0x10 00000000
iPad: DT1 0x10 0x61010020 02
iPad: DT1 0x10 0x61010021 02
iPad: DT1 0x10 0x61010022 02
iPad: DT1 0x10 0x61010023 02
iPad: DT1 0x10 0x61010024 02
iPad: DT1 0x10 0x61010025 02
iPad: DT1 0x10 0x61010026 02
iPad: DT1 0x10 0x61010027 02
iPad: DT1 0x10 0x61010028 02
iPad: DT1 0x10 0x61010029 02
iPad: DT1 0x10 0x6101002a 02
iPad: DT1 0x10 0x6101002b 02
iPad: DT1 0x10 0x6101002c 02
iPad: DT1 0x10 0x6101002d 02
iPad: DT1 0x10 0x6101002e 02
iPad: DT1 0x10 0x6101002f 02
iPad: DT1 0x10 0x61010030 02
iPad: DT1 0x10 0x61000000 00 02 00 00 7f
M-200i: DT1 0x10 0x61000000 01 02 00 00 00
iPad: DT1 0x10 0x61030200 01
iPad: DT1 0x10 0x61030201 01
iPad: DT1 0x10 0x61030202 01
iPad: DT1 0x10 0x61030203 01
iPad: DT1 0x10 0x61030204 01
iPad: DT1 0x10 0x61030205 01
iPad: DT1 0x10 0x61030206 01
iPad: DT1 0x10 0x61030207 01
```

When disabling sync-knob from iPad, these messages are sent.
```
iPad: DT1 0x10 0x61000000 00 00 00 00 00
M-200i: DT1 0x10 0x61000100 7f
M-200i: DT1 0x10 0x61000000 01 00 00 00 00
M-200i: DT1 0x10 0x61020108 01
```

When disabling sync-knob from M-200i, these messages are sent. Note that the first message is pressing `Function` button.
```
M-200i: DT1 0x10 0x61020006 01
M-200i: DT1 0x10 0x61000000 00 00 00 00 00
M-200i: DT1 0x10 0x61000100 7f
iPad: DT1 0x10 0x61000000 00 00 00 00 00
M-200i: DT1 0x10 0x61000000 01 00 00 00 7f
```

## Level indicator messages

| Start Address | Data | Direction | Contents |
| --- | --- | --- | --- |
| `10100000` | (66 bytes) | iPad -> M-200i | Suspected to request which level indicators are required. |
| `10100000` | all-00h | iPad -> M-200i | Sent at disconnection. Suspected to request no more level indicators are required. |
| `10100100` | (3_n_ bytes) | M-200i -> iPad | Each 3-byte consists a pair of a key and a value of the level indicator. Since the 7th bit of the data is always 0, there are 21 bits. Upper 8-bit is suspected to indicate the key. Lower 13-bit is suspected to indicate the value.

| Code in MIDI | Channel |
| --- | --- |
| `0A0000` | Oscilator, monitor |

| Code in MIDI | Digit | Level |
| --- | --- | --- |
| `77F` | 1023 | 0 dB |
| `777` | 1015 | -1 dB |
| `007` | 7 | Suspected -127 dB |
| `000` | 0 | -inf |

## To be analyzed more
- [ ] Check auxiliary data.
- [ ] Check sync-knob is enabled/disabled.
