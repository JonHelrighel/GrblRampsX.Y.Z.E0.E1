# GRBL de 5 eixos para RAMPS 1.4

GRBL 0.9j para Arduino Mega 2560 com RAMPS 1.4 que também move os motores ligados em E0 e E1. Eles viram os eixos A e B e recebem G-code como os outros.

*English: GRBL 0.9j for Arduino Mega 2560 and RAMPS 1.4, with the E0 and E1 drivers working as extra axes A and B.*

```gcode
G1 A10 F80        ; move o motor do E0
G1 X5 A10 F80     ; move X e A juntos
G1 B20 F200       ; move o motor do E1
```

Parti do [grblForRAMPS](https://github.com/vladbarcelo/grblForRAMPS), que só usa os eixos X, Y e Z. Uso este firmware na minha [máquina pick and place](https://github.com/JonHelrighel/Pick-and-place-smd).

## Gravação

Abra esta pasta no VS Code com a extensão PlatformIO e clique em Upload, ou use o terminal:

```bash
pio run --target upload
```

A comunicação é a 115200 bps. O firmware ocupa 12% da memória do Mega.

## Configuração

Cada eixo tem quatro ajustes. Para ver os valores atuais, envie `$$`.

| Ajuste | X | Y | Z | A (E0) | B (E1) |
|---|---|---|---|---|---|
| Passos por mm | `$100` | `$101` | `$102` | `$103` | `$104` |
| Velocidade máxima, mm/min | `$110` | `$111` | `$112` | `$113` | `$114` |
| Aceleração, mm/s² | `$120` | `$121` | `$122` | `$123` | `$124` |
| Curso, mm | `$130` | `$131` | `$132` | `$133` | `$134` |

Os valores de fábrica são de uma máquina com fuso de 1,25 mm por volta (2560 passos por mm). Ajuste para a sua antes de mover os motores.

Os eixos A e B não têm fim de curso. O curso deles começa em 100000 mm, para o limite por software não travar o movimento.

Quem já usava outra versão do GRBL deve enviar `$RST=$` depois de gravar, para carregar os valores dos eixos novos.

## O que mudou no GRBL

| Arquivo | Mudança |
|---|---|
| `nuts_bolts.h` | Número de eixos de 3 para 5 |
| `cpu_map/cpu_map_atmega2560_ramps14.h`, `ramps.h` | Pinos de E0 e E1 |
| `gcode.c`, `gcode.h` | Letras A e B no G-code |
| `stepper.c` | Geração dos pulsos de A e B |
| `settings.c`, `report.c`, `defaults/` | Ajustes e valores iniciais de A e B |

O primeiro commit tem o código original, e os seguintes têm cada mudança em separado.

## Arquivos

```
grbl/             código do firmware
doc/              histórico e scripts do GRBL original
platformio.ini    projeto do PlatformIO
```

## Autores e licença

O GRBL é de Simen Svale Skogsrud e Sungeun K. Jeon. A adaptação para a RAMPS é de ArSi e Per Ivar Nerseth, publicada por [vladbarcelo](https://github.com/vladbarcelo/grblForRAMPS). Os eixos A e B são meus, João Emiliano Helrighel Freitas ([@JonHelrighel](https://github.com/JonHelrighel)).

Licença [GPLv3](COPYING).
