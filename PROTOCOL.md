# AULA S75 Pro clock protocol

Found by capturing, with `usbmon`, the official software (Windows, running in a
VM with the keyboard passed through over USB) while it synced the time.

## Device

| Field | Value |
|---|---|
| USB VID:PID | `0c45:800a` (SONiX) |
| HID name | `SONiX AULA-S75Pro` |
| Interface | 3 (vendor-defined, usage page `0xFF13`) |
| Transport | HID **Feature report**, report id `0`, 64 bytes |

On the wire this is a `SET_REPORT` (`bmRequestType=0x21`, `bRequest=0x09`,
`wValue=0x0300`, `wIndex=3`, `wLength=64`), followed by a `GET_REPORT`
(`0xA1 0x01`) to read the reply. On Linux: `HIDIOCSFEATURE` / `HIDIOCGFEATURE`
on the `/dev/hidrawN` node of interface 3.

## Sequence to set the time

Bytes not listed are `00`.

| # | Packet (64 bytes) | Reply | Likely purpose |
|---|---|---|---|
| 1 | `04 18` | `04 18 00 01` | open session |
| 2 | `04 28 00 00 00 00 00 00 01` | `04 28 00 01 00 00 00 00 01` | prepare |
| 3 | `00 01 5A YY MM DD hh mm ss 00 WD` … `AA 55` (bytes 62-63) | echo of the packet | **date and time** |
| 4 | `04 02` | `04 02 00 01` | commit / close |

Fields of packet 3 (plain binary, not BCD):

| Byte | Field | Example (2026-12-01 18:15:14, Tuesday) |
|---|---|---|
| 0-2 | fixed header | `00 01 5A` |
| 3 | year − 2000 | `1A` (26) |
| 4 | month | `0C` (12) |
| 5 | day | `01` |
| 6 | hour (0-23) | `12` (18) |
| 7 | minute | `0F` (15) |
| 8 | second | `0E` (14) |
| 9 | unknown (always `00`) | `00` |
| 10 | day of week | `02` (Tuesday) |
| 62-63 | fixed trailer | `AA 55` |

The software sends Windows' **local time**, with no time zone information.

## Not confirmed

- Sunday as `0`: only Tuesday (`2`) was observed in the capture. Sunday=0
  follows C's `tm_wday` convention.
- A command to **read** the time: the official software only writes it, never
  reads it back.
- GIF/image upload to the screen: not analyzed yet.
