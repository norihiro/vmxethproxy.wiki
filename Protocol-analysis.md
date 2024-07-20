## Device discovery

1. A server (M-200i) is listening a TCP port (`p1`).
2. A client (iPad) will start to listen a TCP port (`p2`).
3. The client will send a broadcast UDP packet `52h 44h 44h 50h 76h 31h p2 p2` (total 8-byte), where `p2 p2` is the listening TCP port in big-endian.
4. The server that received the UDP packet will connect to the TCP port and send these data, then disconnect soon. 2-byte `p1 p1` is the port number in big-endian that the server is listening. A string starting from the address 34h is the name of the device. You can change it. M-200i will send "M-200i" or "M-200i-_x_" where _x_ is a number from 1 to 99 based on the wireless ID (even if it's not connected through wireless LAN).
```
00000000  52 44 44 50 76 31 p1 p1  00 05 5f 68 03 09 00 00   RDDPv1.. .._h....
00000010  00 00 00 00 52 6f 6c 61  6e 64 00 00 00 00 00 00   ....Rola nd......
00000020  00 00 00 00 34 31 32 39  35 00 00 00 31 2c 30 35   ....4129 5...1,05
00000030  31 00 00 00 4d 2d 32 30  30 69 00 00 00 00 00 00   1...M-20 0i......
00000040  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00   ........ ........
00000050  00 00 00 00                                        ....
```
5. Finally, the client will connect to the TCP port on the server.

## Protocol in TCP socket

Once TCP socket is established, the socket sends messages consisting of multiple of 4-byte length.

| Byte sequence | Purpose |
| --- | --- |
| `00h 00h 00h 00h` | Heartbeat message that is sent every 1 second from each side. |
| `02h 00h ss ss 00h 00h 00h 00h ...` | MIDI packet. Big-endian 2-byte `ss ss` is a length that follows after `ss ss`. `...` is the payload. |

The payload of the MIDI packet has the format as below.

| Byte sequence | Description |
| --- | --- |
| `x4h mm mm mm` | MIDI sequence followed by more MIDI sequence. 3-byte `mm mm mm` is the MIDI data. `x` is unknown auxiliary data. The auxiliary data is identical in one MIDI sequence. |
| `x5h mm 00h 00h` | Last 1-byte of MIDI sequence. `x` is unknown auxiliary data. |
| `x6h mm mm 00h` | Last 2-byte of MIDI sequence. `x` is unknown auxiliary data. |
| `x7h mm mm mm` | Last 3-byte of MIDI sequence. `x` is unknown auxiliary data. |

The payload format looks same as USB-MIDI event packet described in [USB Device Class Definition for MIDI Devices](https://www.usb.org/sites/default/files/midi10.pdf).

## MIDI data

At first, Identity Request is sent from iPad and then Identity Reply will be sent from M-200i.
Then, Data Transfer messages (DT1 and RQ1) are sent between iPad and M-200i.

A Data Transfer message consists of a pair of an address and one-byte or more of data.
Part of the address map is disclosed by Roland. See the document below.
- [m200i_manual_midi_e03.pdf](https://static.roland.com/assets/media/pdf/m200i_manual_midi_e03.pdf)

