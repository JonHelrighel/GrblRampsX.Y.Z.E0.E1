# Grbl-RampsX-Y-Z-E0-E1

EN: I adapted user perival's code to use all axes on the RAMPS board with GRBL; the E0 and E1 axes are now treated as the A and B axes.


PT: Adaptei o código do usuário perival para utilizar todos os eixos da placa RAMPS com o GRBL; os eixos E0 e E1 agora são tratados como os eixos A e B.


## O que é isso

Fork do [grblForRAMPS](https://github.com/vladbarcelo/grblForRAMPS) (GRBL
0.9j portado por ArSi e estendido por Per Ivar pra Arduino Mega 2560 +
RAMPS 1.4) que adiciona os dois slots de driver que a placa tem e que o
GRBL nunca usava: **E0** e **E1**. Eles passam a ser eixos de movimento de
verdade, comandáveis por G-code:

```gcode
G1 A10 F80        ; move só o motor do E0
G1 X5 A10 F80     ; move X e A juntos
G1 B20 F200       ; move só o motor do E1
```

- **E0 → eixo A**
- **E1 → eixo B**

## Código

O firmware fica em [`/grbl`](./grbl) — abra
[`grbl/README.md`](./grbl/README.md) pra ver a documentação técnica
completa: mapeamento de pinos, tabela dos comandos `$` novos (`$103`,
`$104`, `$113`, `$114`, etc.), e o histórico de bugs encontrados e
corrigidos durante a adaptação.

## Histórico

Este repositório preserva o código original do Per Ivar sem modificação
no primeiro commit, e cada commit seguinte documenta uma etapa da
adaptação pra 5 eixos — dá pra acompanhar exatamente o que mudou e por quê
em `git log`.
