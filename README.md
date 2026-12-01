# aula-s75pro-clock

**English** | [Português](README.pt-BR.md)

Set the TFT screen clock of the **AULA S75 Pro** keyboard from Linux, without
the official software (which is Windows-only).

The script reads your computer's local time and writes it to the keyboard
using the same HID commands the official software sends. The protocol, found
by capturing USB traffic, is documented in [PROTOCOL.md](PROTOCOL.md).

> Unofficial project, not affiliated with AULA. Use at your own risk.

## Requirements

- Linux with Python 3 (standard library only)
- Keyboard connected **with the USB cable** (2.4G and Bluetooth modes do not
  accept these commands)

## Installation

```bash
git clone https://github.com/Recapi/aula-s75pro-clock.git
cd aula-s75pro-clock

# allow running without sudo
sudo cp udev/70-aula-s75pro.rules /etc/udev/rules.d/
sudo udevadm control --reload && sudo udevadm trigger

# put the command on your PATH
install -m 755 aula-clock ~/.local/bin/
```

After installing the udev rule, unplug and replug the keyboard cable.

## Usage

```bash
aula-clock           # write the computer's current time to the keyboard
aula-clock --dry-run # only print the packets, send nothing
```

Expected output:

```
Keyboard clock set to 2026-12-01 18:16:50 (/dev/hidraw8).
```

## Tested on

- AULA S75 Pro, factory firmware (Dec 2026), Ubuntu 26.04, kernel 7.0

## License

MIT
