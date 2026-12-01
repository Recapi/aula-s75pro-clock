# Protocolo de hora do AULA S75 Pro

Descoberto capturando com `usbmon` o software oficial (Windows, rodando numa VM
com o teclado repassado por USB) enquanto ele sincronizava a hora.

## Dispositivo

| Campo | Valor |
|---|---|
| USB VID:PID | `0c45:800a` (SONiX) |
| Nome HID | `SONiX AULA-S75Pro` |
| Interface | 3 (vendor, usage page `0xFF13`) |
| Transporte | HID **Feature report**, report id `0`, 64 bytes |

Em USB isso é um `SET_REPORT` (`bmRequestType=0x21`, `bRequest=0x09`,
`wValue=0x0300`, `wIndex=3`, `wLength=64`), seguido de um `GET_REPORT`
(`0xA1 0x01`) para ler a resposta. No Linux: `HIDIOCSFEATURE` / `HIDIOCGFEATURE`
no `/dev/hidrawN` da interface 3.

## Sequência para acertar a hora

Os bytes não listados são `00`.

| # | Pacote (64 bytes) | Resposta | Função provável |
|---|---|---|---|
| 1 | `04 18` | `04 18 00 01` | abrir sessão |
| 2 | `04 28 00 00 00 00 00 00 01` | `04 28 00 01 00 00 00 00 01` | preparar |
| 3 | `00 01 5A AA MM DD hh mm ss 00 DS` … `AA 55` (bytes 62-63) | eco do pacote | **data e hora** |
| 4 | `04 02` | `04 02 00 01` | confirmar / encerrar |

Campos do pacote 3 (todos em binário, não BCD):

| Byte | Campo | Exemplo (01/12/2026 18:15:14, terça) |
|---|---|---|
| 0-2 | cabeçalho fixo | `00 01 5A` |
| 3 | ano − 2000 | `1A` (26) |
| 4 | mês | `0C` (12) |
| 5 | dia | `01` |
| 6 | hora (0-23) | `12` (18) |
| 7 | minuto | `0F` (15) |
| 8 | segundo | `0E` (14) |
| 9 | ? (sempre `00`) | `00` |
| 10 | dia da semana | `02` (terça) |
| 62-63 | rodapé fixo | `AA 55` |

O software manda a **hora local** do Windows, sem fuso horário.

## Não confirmado

- Domingo como `0`: só terça-feira (`2`) foi observada na captura. Domingo=0
  segue a convenção `tm_wday` do C.
- Comando de **leitura** da hora: o software não lê a hora do teclado, só escreve.
- Upload de GIF/imagem para a tela: ainda não analisado.
