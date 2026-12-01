# aula-s75pro-clock

[English](README.md) | **Português**

Acerta o relógio da tela TFT do teclado **AULA S75 Pro** pelo Linux, sem o
software oficial (que só existe para Windows).

O script lê a hora local do computador e grava no teclado usando os mesmos
comandos HID que o software oficial envia. O protocolo, descoberto por captura
USB, está em [PROTOCOL.md](PROTOCOL.md) (em inglês).

> Projeto não oficial, sem relação com a AULA. Use por sua conta e risco.

## Requisitos

- Linux com Python 3 (só biblioteca padrão)
- Teclado ligado **pelo cabo USB** (2.4G e Bluetooth não aceitam estes comandos)

## Instalação

```bash
git clone https://github.com/Recapi/aula-s75pro-clock.git
cd aula-s75pro-clock

# permite rodar sem sudo
sudo cp udev/70-aula-s75pro.rules /etc/udev/rules.d/
sudo udevadm control --reload && sudo udevadm trigger

# coloca o comando no PATH
install -m 755 aula-hora ~/.local/bin/
```

Depois de instalar a regra udev, desconecte e reconecte o cabo do teclado.

## Uso

```bash
aula-hora            # grava a hora atual do computador no teclado
aula-hora --dry-run  # só mostra os pacotes, não envia nada (--teste também funciona)
```

Saída esperada:

```
Keyboard clock set to 2026-12-01 18:16:50 (/dev/hidraw8).
```

## Testado em

- AULA S75 Pro, firmware de fábrica (dez/2026), Ubuntu 26.04, kernel 7.0

## Licença

MIT
