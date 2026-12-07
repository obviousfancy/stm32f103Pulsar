# Cálculos y análisis: STM32F103C8T6 Pulsar USB v0.2 (USB nativo)

Fecha: 5 de diciembre de 2026. **Todo es cálculo y revisión del diseño: no hay prototipo ni mediciones.**

## 0. Veredicto: ¿se puede fabricar?

| Aspecto | Resultado |
|---|---|
| ERC / DRC en KiCad 10.0.8 | 0 errores. 36 avisos: 30 por las almenas y 6 de serigrafía |
| Fabricar la PCB (JLCPCB 4 capas) | **Condicional**: todo cumple salvo 0.27 mm entre almena y agujero interior; se deja así, como en UNIT (ver 7.1) |
| Montaje en JLCPCB | **Condicional**: panel de 4 unidades hecho y sin errores; falta que JLCPCB lo acepte (ver 7.2) |
| Eléctrico, dentro de límites | Correcto por cálculo (VIN 4.15-6.0 V, hasta 0.3 A en 3V3) |
| Térmico | Es el límite real de la placa (ver 4) |
| Cristal de 8 MHz | Con R12 (1 kΩ) la potencia simulada queda bajo el máximo. **El arranque sigue sin garantía**: la hoja no da la resistencia del cristal (ver 3.3) |
| USB full-speed | Simulado: ojo abierto (ver 6.1) |
| Funcionamiento | **Sin probar.** Pedir pocas unidades (5) y validar antes de un lote |

## 1. Cómo funciona

```
USB-C (VBUS) -> F1 -> D1 --+--> VSYS -> U3 (AP2112K) -> 3V3 -> FB1 -> VDDA
VIN (J4.15) -----> D2 -----+
```

- **Alimentación.** D1 y D2 suman USB y VIN: manda la tensión más alta y ninguna fuente alimenta a la otra.
- **Pin VBUS (J4.12).** Es VBUS después del fusible y antes de D1. Solo hay 5 V ahí con USB; con VIN no. No inyectar tensión por ese pin: no tiene diodo, así que con el cable puesto la fuente externa empujaría corriente hacia el PC. El fusible limita la corriente, pero no el sentido. Para alimentar desde fuera usar VIN (J4.15), que sí tiene diodo.
- **EN (J4.3).** R7 mantiene encendido el regulador; llevar EN a GND apaga 3V3.
- **Arranque.** R5 deja BOOT0 en bajo (arranca el programa). Con SW2 pulsado y un reset (SW1) entra al bootloader de ROM. R6 deja BOOT1 en bajo.
- **USB y programación.** USB-C -> USBLC6 -> PA11/PA12. La ROM del STM32F103 **no** tiene bootloader USB: hay que grabar uno una vez por SWD (J7, o los pads J8) o UART (J5.14/J5.15).
- **R11** anuncia un dispositivo full-speed en cuanto hay 3V3.

## 2. Límites de uso

| Condición | Ambiente 25 °C | Ambiente 40 °C | Quién limita |
|---|---|---|---|
| Alimentada por USB | 0.30 A | 0.27 A | Fusible F1 (se desclasifica con el calor de la placa) |
| VIN = 5.0 V | 0.39 A | 0.33 A | Temperatura de U3 (Tj <= 125 °C) |
| VIN = 6.0 V | 0.23 A | 0.19 A | Temperatura de U3 |

- Corriente **total** de 3V3 en uso continuo. El micro puede consumir hasta 50 mA: para cargas externas quedan unos 0.25 A por USB.
- **VIN: mínimo 4.15 V, máximo 6.0 V** (máximo absoluto del AP2112K: 6.5 V). **7, 9 o 12 V lo destruyen**: no hay protección contra sobretensión.
- VIN sí aguanta polaridad invertida (D2, hasta 40 V). El camino VIN no tiene fusible: ante un corto protege el regulador.
- Con 0.3 A la placa sube unos 40 °C sobre el ambiente (unos 67 °C a 25 °C): quema al tacto.

## 3. Cálculos por componente

### 3.1 Alimentación

| Ref | Pieza | Cálculo | Resultado |
|---|---|---|---|
| F1 | Fusible rearmable 0.5 A / 6 V, Ri 0.1-0.85 Ω | Retención: 0.50 A a 25 °C, 0.40 a 40, 0.33 a 60, 0.29 a 70. Caída a 0.3 A: 30-255 mV | Cumple hasta 0.3 A continuos |
| D1, D2 | B5819WS 40 V / 1 A, 250 mW, 400 °C/W | P = Vf·I: 0.3 A: 0.38 V·0.3 = 0.11 W (+46 °C); 0.5 A: 0.45·0.5 = 0.23 W (+90 °C) | Cumple. Fuga inversa: VIN sin conectar puede marcar tensión con USB |
| U3 | AP2112K-3.3, 600 mA, θJA 184 °C/W | Caída 125 mV típ. (200 máx.) a 0.3 A; 400 mV máx. a 0.6 A. VIN mín. = 3.3 + 0.4 + 0.45 | VIN >= 4.15 V; límite térmico en 4 |
| R7 | 100 kΩ VSYS -> EN | V_EN = VSYS·3 MΩ/(3 MΩ + 0.1 MΩ) = 0.97·VSYS (>1.5 V). EN a GND: 46 µA | Cumple |
| C13 | 10 µF 25 V X5R | Mínimo del regulador 1 µF; con 5 V de polarización quedan unos 5-6 µF | Cumple |
| C14 | 10 µF 25 V X5R | Mínimo 1 µF | Cumple |
| C18 | 100 nF en VBUS | VBUS total nominal = C13 + C18 = 10.1 µF; USB admite 10 µF. Efectivo con polarización: unos 6 µF | Aceptable, en el borde nominal |
| FB1 | Ferrita 600 Ω a 100 MHz, 0.45 Ω, 200 mA | Caída con unos mA de VDDA: < 3 mV | Cumple |
| C10, C11 | 1 µF + 10 nF en VDDA | Valores de ST para VDDA | Cumple; a 4.5-5.5 mm del pin |

### 3.2 Microcontrolador, reset y arranque

| Ref | Pieza | Cálculo | Resultado |
|---|---|---|---|
| U1 | STM32F103C8T6, 72 MHz | 50 mA máx. con periféricos: 0.17 W (~+9 °C sobre la placa) | Cumple |
| C5 | 4.7 µF 16 V | Depósito de VDD que pide ST | Cumple |
| C6-C9 | 4 x 100 nF | Uno por VDD (24, 36, 48) y VBAT (1) | Cumple |
| C12, SW1 | 100 nF en NRST | τ = 40 kΩ (30-50) · 100 nF = 4 ms | Valor correcto. Quedó a 6.4 mm del pin (12 mm de pista) para hacer sitio a R12 |
| R5, SW2 | 10 kΩ BOOT0 a GND | Pulsado: 3.3 V / 10 kΩ = 0.33 mA, 1.1 mW | Cumple |
| R6 | 10 kΩ PB2 a GND | BOOT1 = 0 | Cumple |

### 3.3 Cristales

CL = C1·C2/(C1+C2) + C_parásita. Según ST AN2867: gm_crit = 4·ESR·(2πf)²·(C0+CL)² y margen = gm del micro / gm_crit (>= 5).

| Ref | Pieza | Carga | Arranque (AN2867) | Potencia en el cristal |
|---|---|---|---|---|
| Y1, C1, C2, R12 | 8 MHz HCI 0132M4-8.000F08DTNJL (C22435075), CL 8 pF, ESR 100 Ω (dato de LCSC), 10 pF C0G, R12 1 kΩ en serie con OSC_OUT | 5 + ~3 = 8 pF | gm_crit 0.12 mA/V; margen ~200 | Simulada: 185 µW con 100 Ω (100 típ. / 300 máx.). Ver abajo |
| Y2, C3, C4 | 32.768 kHz, CL 7 pF, ESR 70 kΩ máx., 6.8 pF C0G | 3.4 + 3.6 = 7 pF | gm_crit 0.76 µA/V; margen 6.6 | Calculada ~0.2 µW de 1 µW |

**Cristal de 8 MHz, simulación (LTspice).** Inversor de 25 mA/V limitado a 1 mA y a las líneas de 3.3 V, 5 pF de pin y pista por lado, C0 + parásita de 5 pF (peor caso) o 3 pF (típico). "ESR admitida" es la resistencia negativa simulada: por encima no arranca.

| Variante | Potencia con 100 Ω | Potencia con 150 Ω | Máximo del cristal | ESR admitida (peor / típico) | Cambio necesario |
|---|---|---|---|---|---|
| **Actual: 8 pF + 10 pF + R12 1 kΩ** | **185 µW** | **221 µW** | 300 µW | 273 / 740 Ω | - |
| Sin R12 (diseño anterior) | 262 µW | 331 µW | 300 µW | 275 / 750 Ω | Sustituido |
| 8 pF + 8.2 pF, sin R12 | 221 µW | 278 µW | 300 µW | 197 / 540 Ω | Descartado |
| Anterior: 12 pF + 15 pF | 335 µW | 442 µW | 100 µW | 533 / 1400 Ω | Descartado |

- Con R12 la potencia queda bajo el máximo en todo lo simulado: 119 / 185 / 221 / 236 µW con 50 / 100 / 150 / 200 Ω.
- Margen de arranque en el peor caso: 273 Ω de resistencia negativa frente a 100 Ω de cristal, 2.7 veces (7.4 en el caso típico).
- Colocación: pin 6 a R12 4.8 mm, R12 a Y1 1.8 mm, R12 a C2 1.1 mm, pin 5 a Y1 4.0 mm.
- La hoja de HCI **no especifica la ESR a 8 MHz** (su tabla empieza en 12 MHz). Otros cristales de 8 MHz en 3225 figuran en LCSC con 180 a 800 Ω; por encima de 275 Ω el oscilador no arrancaría en el peor caso.
- El modelo supone que la señal llega casi a las líneas de alimentación; el valor real puede ser distinto. **Hay que medirlo** (corriente en el cristal, AN2867) y probar el arranque en frío y en caliente.
- JLCPCB tenía unas 1000 unidades de C22435075 el 5 de diciembre de 2026.

**Cristal de 32 kHz.** En la cara superior, entre los dos pads de Y2, no queda cobre: ni plano de masa, ni pistas, ni vías. Para lograrlo Y2 bajó 0.2 mm y C1 y C4 0.15 mm; OSC32_IN quedó en 3.4 mm.

### 3.4 USB

| Ref | Pieza | Cálculo | Resultado |
|---|---|---|---|
| J1 | USB-C 2.0, 5 A | Corriente usada <= 0.5 A | Cumple |
| R1, R2 | 5.1 kΩ 1 % en CC1/CC2 | Rd del estándar; V(CC) = 0.42 / 0.94 / 1.69 V según la fuente ofrezca por defecto / 1.5 A / 3 A | Cumple. La placa no lee CC |
| U4 | USBLC6-2SC6 | Vrwm 5.25 V = VBUS máximo; pocos pF por línea | Cumple para full-speed |
| R11 | 1.5 kΩ D+ a 3V3 | USB 2.0: 1.5 kΩ ±5 %. Como GPIO en bajo: 2.2 mA | Cumple |

### 3.5 Entradas y salidas

| Ref | Pieza | Cálculo | Resultado |
|---|---|---|---|
| R3, R4 | 2.2 kΩ en SDA/SCL | I = 1.5 mA, 4.9 mW. t_subida = 0.847·R·C = 186 ns con 100 pF (límite 300 ns); C máx. 161 pF a 400 kHz | Cumple. Con varios módulos Qwiic sus pull-ups quedan en paralelo: dos módulos de 2.2 kΩ dan 730 Ω (4.5 mA > 3 mA): quitar los de los módulos |
| R8, D3 | 2.2 kΩ + LED verde 0402 XL-1005UGC (C965793); la ficha da Vf 3 V a 25 mA | (3.3 - 3.0)/2.2 kΩ = 0.14 mA. A tan poca corriente Vf baja y circula algo más; no tengo su curva | Brillo tenue, sin comprobar. Si no basta: R8 = 1 kΩ |
| R9, D4 | 2.2 kΩ + LED rojo en PC13 (activo en bajo) | (3.3 - Vf)/2.2 kΩ = 0.4-0.7 mA | Cumple el límite de 3 mA de PC13 |
| SW3 | Botón en PB5 a GND | Pull-up interno 30-50 kΩ: ~0.1 mA | Activar el pull-up en el firmware |
| J2 | Qwiic vertical | Contactos 1 A; la corriente cuenta para el total de 3V3 | Cumple |
| J3 | SPI JST SH vertical (cara inferior, opcional) | 1 A por contacto | Cumple |
| J4, J5 | Almenas 2 x 15, paso 2.54, filas a 15.24 mm | Ver 7.1 | Pendiente de confirmar |
| J7 | SWD 1 x 4 a 2.54 mm (3V3, SWDIO, SWCLK, GND) | Taladro 1.0 mm, pad 1.7 mm: anillo 0.35 mm | Cumple; soldar a mano |
| J8 | 6 pads de 1.4 mm en la cara inferior: 3V3, SWDIO, SWCLK, SWO, NRST, GND | Rejilla 2 x 3 a 2.2 mm (0.8 mm entre pads); sin pasta ni componente | Para soldar cables. Pin 1 (3V3) cuadrado |

**Niveles:** PA0-PA7, PB0, PB1, PB5 y PC13-PC15 **no toleran 5 V** (A0-A3, A6, A7, SPI y el botón).

## 4. Análisis térmico

Modelo 2D en estado estable (celdas de 0.5 mm) con el cobre real de la placa (F.Cu 74 %, In1.Cu 89 %, In2.Cu 69 %, B.Cu 80 %), FR4, y h = 12 W/m²K en ambas caras. Unión de U3 = placa bajo U3 + P·θJC (96 °C/W). Como contraste, θJA de la hoja (184 °C/W, placa de ensayo). No incluye el calor que sacan el cable USB y los pines soldados. Incertidumbre estimada: ±25 %.

| Caso (carga en 3V3) | P en U3 | P total | Placa máx. | Unión U3 (modelo) | Unión U3 (θJA) | Tj peor a 25 °C |
|---|---|---|---|---|---|---|
| USB reposo | 0.10 W | 0.28 W | +17 °C | +26 °C | +18 °C | 51 °C |
| USB 0.3 A | 0.37 W | 0.68 W | +42 °C | +77 °C | +68 °C | 102 °C |
| USB 0.4 A | 0.47 W | 0.84 W | +53 °C | +97 °C | +86 °C | 122 °C |
| VIN 5 V 0.3 A | 0.40 W | 0.68 W | +42 °C | +80 °C | +73 °C | 104 °C |
| VIN 5 V 0.4 A | 0.52 W | 0.84 W | +53 °C | +102 °C | +95 °C | 127 °C |
| VIN 6 V 0.2 A | 0.47 W | 0.70 W | +44 °C | +89 °C | +87 °C | 114 °C |
| VIN 6 V 0.3 A | 0.70 W | 0.97 W | +62 °C | +128 °C | +128 °C | 153 °C |

- Límites de U3: 150 °C máximo, apagado térmico ~160 °C. Se toma 125 °C como objetivo.
- **Fusible:** a 0.3 A la zona de F1 sube ~38 °C. A 25 °C de ambiente está a ~63 °C y retiene ~0.32 A; a 40 °C el equilibrio baja a ~0.27 A.
- Para más corriente: VIN lo más cercana a 4.2-5 V, o alimentar la carga con un regulador externo.

![Mapa térmico, VIN 5 V y 0.3 A](img/mapa_termico_vin5v_03a.png)

Mapa con VIN 5 V y 0.3 A (cara superior). La escala es relativa: azul ≈ +33 °C, rojo ≈ +42 °C sobre el ambiente. El punto caliente es U3 (recuadro blanco central).

## 5. Pistas de alimentación

Resistencia con 35 µm externas y 15.2 µm internas. El aumento de temperatura se da con dos curvas a 0.3 / 0.5 A: IPC-2221 interna (muy conservadora) e IPC-2221 externa (más cercana a IPC-2152).

| Camino | Largo | R | Caída a 0.3 A | Tramo más fino | ΔT conservador | ΔT estimado |
|---|---|---|---|---|---|---|
| VIN -> D2 | 33.9 mm | 126 mΩ | 38 mV | 0.167 mm externa (1.1 mm) y 0.207 mm interna (7.1 mm) | 23 / 73 °C | 5 / 15 °C |
| USB -> F1 | 14.6-18.3 mm | 40-51 mΩ | 15 mV | 0.207 mm interna (0.9 mm) | 23 / 73 °C | 5 / 15 °C |
| F1 -> D1 | 28.9 mm | 82 mΩ | 25 mV | 0.30 mm | 12 / 40 °C | < 10 °C |
| D1 -> U3 | 3.2 mm | 4 mΩ | 1 mV | 0.40 mm externa | < 2 °C | < 2 °C |

Las caídas son despreciables y hasta 0.3-0.4 A las pistas son suficientes. No se pudieron ensanchar los tramos finos sin romper separaciones. Las vías (0.2 mm, ~1 A cada una) no limitan.

## 6. USB full-speed (12 Mbps)

| Tramo | D+ | D- |
|---|---|---|
| USB-C -> USBLC6 (según orientación del cable) | 2.3-3.5 mm | 2.3-5.2 mm |
| USBLC6 -> STM32 | 10.9 mm | 9.9 mm |
| USBLC6 -> J5 | 13.7 mm | 8.9 mm |
| USBLC6 -> R11 | 4.1 mm | - |

Desfase del USB-C al micro: 1 mm como máximo. Los tramos hacia J5 son derivaciones: no colgar cables largos ahí al usar USB.

Impedancia estimada: ~80 Ω simple y ~125 Ω diferencial (objetivo 90 Ω). Con menos de 3 cm y flancos de 4-20 ns (reflexiones en ~0.2 ns) no se espera problema. Sin medir.

### 6.1 Simulación de la señal

LTspice, 64 bits seudoaleatorios, 8 casos por sentido: salida del transmisor 28 o 44 Ω, flanco de la fuente 1 o 22 ns, cable con retardo de 5 o 26 ns. Se muestra el peor caso de los 8, medido en el receptor.

| Sentido | Altura del ojo | Ancho por encima de 200 mV | Jitter pico a pico | Cruce D+/D- | Extremos |
|---|---|---|---|---|---|
| La placa transmite | 3.16 V | 80.8 ns | 1.18 ns | 1.65-1.68 V | -1.01 a 4.34 V |
| El PC transmite | 3.04 V | 80.8 ns | 1.12 ns | 1.63-1.70 V | -1.16 a 4.45 V |
| Referencia | > 0.2 V | 83.3 ns es el bit completo | - | 1.3-2.0 V | -1.0 a 4.6 V |

![Diagrama de ojo simulado](img/usb_ojo.png)

El ojo queda abierto con holgura. El mínimo baja hasta 0.16 V por debajo de -1.0 V en el peor caso; el modelo no incluye los diodos de protección, que recortan ese pico.

**Límites del modelo:** impedancia de pista estimada, sin acoplamiento entre D+ y D-, cable sin pérdidas; no se comprobaron los tiempos de subida ni la máscara oficial de USB-IF. No demuestra que un PC enumere la placa: eso solo se comprueba con un prototipo.

## 7. Verificación contra JLCPCB (4 capas, 1.6 mm)

| Parámetro | Límite publicado | En la placa | Estado |
|---|---|---|---|
| Pista / separación | 0.09 / 0.09 mm | 0.127 / 0.10 mm | Cumple |
| Vía (taladro / pad) | >= 0.15 / 0.25 mm | 0.20 / 0.45 mm | Cumple (recargo por taladro 0.2) |
| Anillo de agujeros metalizados | >= 0.15 (recomendado 0.20) | USB 0.20; almenas 0.25; J7 0.35 | Cumple |
| Ranura metalizada / NPTH | >= 0.35 / 0.50 mm | 0.60 / 0.65 mm | Cumple |
| Agujero a agujero, vías | >= 0.2 mm | >= 0.50 mm | Cumple |
| Agujero a agujero, pads | >= 0.45 mm | **0.27 mm en las 30 almenas**; resto >= 0.55 | **No cumple (7.1)** |
| Agujero de vía a pista | >= 0.20 mm | >= 0.216 mm | Cumple |
| Agujero metalizado a cobre | >= 0.28 externa / 0.30 interna | >= 0.31 mm | Cumple |
| NPTH a pista | >= 0.20 mm | >= 0.20 mm | Cumple, justo |
| Cobre al borde fresado | >= 0.20 mm | pistas y vías >= 0.87 mm; relleno 0.3 mm (salvo almenas) | Cumple |
| Cobre a la línea de V-cut (bordes cortos) | >= 0.40 mm | pads >= 0.43 mm (J7); relleno 0.50 mm | Cumple |
| Puente de máscara | >= 0.10 mm | >= 0.20 mm | Cumple |
| Texto de serigrafía | alto >= 1.0, trazo >= 0.15 mm | 1.0 / 0.15-0.17 | Cumple |
| Líneas de serigrafía de huellas | >= 0.15 mm | 0.10 (D3) y 0.12 (J7); resto >= 0.15 | Solo esas pueden salir débiles |
| Almenas: taladro y anillo | >= 0.5-0.6 y 0.25 mm | 1.0 y 0.25 mm | Cumple |
| Almenas: placa y esquinas | >= 10 x 10 mm; a 3 mm de la esquina | 17.78 x 43.18; 3.3 mm | Cumple |

En la cara inferior, el taladro de una vía de masa invade 0.07 mm el pad 6 de J3: puede absorber algo de estaño al montar J3.

### 7.1 Almenas: se dejan como las de UNIT

Cada pin tiene un agujero de 1.0 mm en el borde y otro de 1.0 mm a 1.27 mm hacia dentro: queda una pared de **0.27 mm**. JLCPCB publica 0.45 mm entre agujeros de pads, 0.5 mm en su tabla de almenas y 0.6 mm en su artículo de almenas.

**Decisión (5 de diciembre de 2026): mantener la geometría.** Riesgo que se acepta: que JLCPCB la rechace en la revisión de ingeniería o que alguna pared se rompa. Conviene preguntarlo antes de pagar y pedir pocas unidades.

**UNIT Electronics** usa la misma geometría: los modelos STEP de sus Pulsar C5, C6 y RP2350A muestran agujeros de borde de 1.0 mm, interiores de 1.016 mm y una pared de ~0.26 mm. En sus repositorios no se pudo confirmar dónde las fabrican.

**Alimentación en las Pulsar de UNIT** (esquemas revisados): USB y VIN llegan a +5V cada uno por un diodo Schottky, y el pin "VBUS" del borde va directo al VBUS del USB, también sin protección.

### 7.2 Pedido y montaje

- Marcar **Castellated Holes** y acabado **ENIG** (HASL no se admite en almenas).
- El montaje **Economic no admite almenas**. El **Standard** sí y pide al menos 70 x 70 mm: usar el panel de `../panel/`.
- **Panel:** 4 unidades en fila, 91.12 x 70.18 mm. Bordes largos (almenas) fresados con 2 mm; bordes cortos con V-cut a los rieles de 13.5 mm. El fresado entra 3.3 mm por cada borde corto para que el V-cut no pase junto a los agujeros de montaje. 3 fiduciales de 1 mm por cara y 4 agujeros de utillaje de 2 mm. DRC del panel: 0 errores.
- Al pedir: indicar que el archivo ya viene panelizado (4 unidades, un solo diseño) y que combina fresado y V-cut. Las líneas van rotuladas `V-CUT` en la capa de contorno.
- Separar con herramienta de V-cut o con cuidado: J1 queda a ras de la línea superior y J7 casi a ras de la inferior; no doblar apoyando en ellos.
- En el panel, BOM y CPL llevan las designaciones con sufijo `_1` a `_4`.
- J3 va en la cara inferior: montarlo implica dos caras. Sin J3, una cara.
- J7 se suelda a mano. J8 son pads desnudos y ya está fuera del BOM. J4 y J5 son cobre, no piezas: desmarcarlos del BOM.
- Si la placa se suelda como módulo sobre otra, no debe haber cobre expuesto bajo J8: sus pads quedan destapados.
- 44 posiciones, 30 líneas de BOM, 14 básicas, 3 preferidas, 10 extendidas (~30 USD). Existencias comprobadas el 5 de diciembre de 2026.
- Revisar en la vista previa la orientación de U1, U3, U4, J1, J2, J3, los botones y la polaridad de D1-D4.
- Archivos exportados con KiCad 10.0.8. Tras cualquier cambio: rellenar zonas, repetir DRC y volver a exportar.

## 8. Qué se verificó y qué no

**Verificado:** ERC, DRC con paridad, medidas de la tabla 7 sobre el archivo de la placa, caminos de alimentación, longitudes USB, existencias, DRC y número de taladros del panel.

**Solo simulado (modelos propios):** señal USB y cristal de 8 MHz.

**No verificado:** nada en hardware; EMI y ESD; arranque, potencia y frecuencia reales de los cristales; temperaturas reales; ajuste mecánico del panel.

**Prueba del primer prototipo:** 3V3 sin carga y con 0.3 A; termómetro en U3 y F1 durante 10 min; reloj HSE en MCO y RTC; arranque del HSE repetido en frío y en caliente y corriente en Y1; enumeración USB con cable en las dos orientaciones; I2C a 400 kHz con un módulo Qwiic; VIN a 4.2 y 6.0 V.

## Fuentes

- JLCPCB, capacidades de PCB: https://jlcpcb.com/capabilities/pcb-capabilities
- JLCPCB, capacidades de montaje: https://jlcpcb.com/capabilities/pcb-assembly-capabilities
- JLCPCB, almenas: https://jlcpcb.com/blog/castellated-pcbs-introduction-and-design-requirements
- JLCPCB, panelizado: https://jlcpcb.com/help/article/pcb-panelization
- JLCPCB, V-cut: https://jlcpcb.com/blog/v-cut-panelization-standards
- JLCPCB, rieles y fiduciales: https://jlcpcb.com/help/article/how-to-add-edge-rails-fiducials-for-pcb-assembly-order
- AP2112K: https://datasheet.lcsc.com/datasheet/pdf/5b29baebdc4332b382a530ff21092301.pdf
- B5819WS: https://datasheet.lcsc.com/datasheet/pdf/971b15e3a97f69d3242d0be09da57662.pdf
- Fusible: https://datasheet.lcsc.com/datasheet/pdf/828ea1364ab569d31fa1abd643133b81.pdf
- STM32F103x8: https://datasheet.lcsc.com/datasheet/pdf/ac66debd4c13334db1d28037926f8881.pdf
- Cristal 8 MHz: https://datasheet.lcsc.com/datasheet/pdf/73818efdf9021d899362e0c06902dfd4.pdf
- ST AN2867 (osciladores): https://www.st.com/resource/en/application_note/an2867-guidelines-for-oscillator-design-on-stm8afals-and-stm32-mcusmpus-stmicroelectronics.pdf
- Pulsar de UNIT Electronics: https://github.com/UNIT-Electronics-MX
- Cristal 32 kHz: https://datasheet.lcsc.com/datasheet/pdf/01dfa0f4259dba8a3f226f0ebcc7a103.pdf
