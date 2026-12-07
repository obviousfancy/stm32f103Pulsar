# STM32F103C8T6 Pulsar USB v0.2

Versión sin CH343P: el USB-C va al USB nativo del STM32 (PA11/PA12).
Mismo formato Pulsar, 17.78 x 43.18 mm. La v0.1 sigue en `../STM32F103Pulsar/`.

**Estado: rutada y sin errores de DRC. No hay prototipo: nada se ha probado en hardware.**

> **VIN: de 4.15 V a 6.0 V como máximo.** 7-12 V destruyen el regulador.
> **Corriente total en 3V3: hasta 0.3 A** (menos con calor o VIN = 6 V).
> Cálculos, análisis térmico y verificación contra JLCPCB: [CALCULOS.md](CALCULOS.md).

## Antes de usarla
La tarjeta llega **sin bootloader USB**. El STM32F103 solo trae en ROM un bootloader por UART.
Con el chip vacío, el PC mostrará "dispositivo USB no reconocido", porque R11 anuncia un
dispositivo que todavía no responde.

## Cambios respecto a v0.1
- Fuera: CH343P (U2), C15, C16, C17 y R10.
- USB-C → USBLC6 → PA11 (D-) / PA12 (D+).
- U4 girado 180° y sus dos canales intercambiados, para que el par baje recto.
- R11 (1.5 kOhm, D+ a 3V3) se queda: el STM32F103 la necesita.
- Se rerutaron USB, alimentación, BOOT0 y PA0.
- Ninguna vía de las piezas de la cara superior queda en un pad (ver DFM).
- Cargo de piezas extendidas: de 11 a 10 (de unos 33 a unos 30 USD).

## Programación

### 1. Grabar el bootloader (una sola vez)
**Opción A, SWD (ST-Link) en J7:** 1 3V3, 2 SWDIO, 3 SWCLK, 4 GND.
SWO y NRST están en los pads J8 de la cara inferior (NRST también en J4.13 y J5.13).

**Opción B, UART con un adaptador USB-serie externo de 3.3 V:**

| Adaptador | Tarjeta |
|---|---|
| TX | J5.14 `RX` (PA10) |
| RX | J5.15 `TX` (PA9) |
| GND | GND |

Alimentar la tarjeta, mantener BOOT, pulsar y soltar RESET, soltar BOOT. Grabar con
STM32CubeProgrammer o stm32flash. BOOT1 (PB2) está fijo a GND por R6.

### 2. Programar por USB
Depende del bootloader elegido. Ninguno está incluido ni probado en esta tarjeta.

| Bootloader | Tipo | Repositorio |
|---|---|---|
| dapboot | DFU | https://github.com/devanlai/dapboot |
| STM32duino-bootloader | DFU | https://github.com/Spongman/STM32duino-bootloader |
| STM32_HID_Bootloader | HID | https://github.com/dmkng/STM32_HID_Bootloader |

Al elegirlo o compilarlo:
- Botón: SW3 en **PB5**, activo en bajo, necesita pull-up interno.
- LED: D4 en **PC13**, activo en bajo.
- No usar binarios que tomen **PC14** como botón: aquí es el cristal de 32 kHz.
- STM32_HID_Bootloader entra forzando BOOT1, que aquí está fijo a GND: habría que
  modificarlo para que use PB5.
- La aplicación debe compilarse con el desplazamiento de flash que indique el bootloader.

## Cómo lo hace UNIT Electronics
Revisión de sus repositorios públicos (diciembre de 2026):
- No se encontró un bootloader USB propio para las Pulsar.
- Los esquemas de las Pulsar ESP32-C6, H2, C5 y RP2350A llevan USB-C directo al USB nativo
  del chip, con resistencias de 22 Ohm y sin puente USB-UART. Usan el bootloader de fábrica
  en ROM de Espressif o de Raspberry Pi (BOOTSEL/UF2).
- El repositorio de la S3 no tiene esquema propio: no se verificó.
- Los `Complete.bin` de H2 y S3 incluyen el bootloader estándar de segunda etapa de ESP, en flash.
- En el paquete PY32 la carga es por SWD (pyOCD) o UART (AirISP).
- No se puede saber qué traen grabado de fábrica las placas vendidas.

El STM32F103 no tiene USB en su ROM, así que para comportarse igual hay que grabarle uno.

Fuentes:
- https://github.com/UNIT-Electronics-MX/unit_pulsar_esp32_c6
- https://github.com/UNIT-Electronics-MX/unit_pulsar_esp32_c5
- https://github.com/UNIT-Electronics-MX/unit_pulsar_esp32_h2
- https://github.com/UNIT-Electronics-MX/unit_pulsar_esp32_s3
- https://github.com/UNIT-Electronics-MX/unit_pulsar_rp2350a
- https://github.com/earlephilhower/arduino-pico/blob/master/boards.txt
- ST AN4879: https://www.st.com/resource/en/application_note/an4879-usb-hardware-design-guidelines-for-stm32-microcontrollers-stmicroelectronics.pdf

## Verificación (KiCad 10.0.8)
- ERC: 0 errores, 0 avisos.
- DRC: 0 errores, 0 sin conectar, 0 diferencias con el esquemático, 36 avisos
  (30 de separación entre agujero y almena, 6 de serigrafía).

## DFM
| Punto | Valor |
|---|---|
| Capas | 4 (In1 GND, In2 3V3 y señales, GND en F.Cu y B.Cu) |
| Pista mínima / separación | 0.127 / 0.1 mm (JLCPCB avanzado) |
| Taladro mínimo | 0.2 mm (JLCPCB cobra recargo) |
| Almenas | taladros 1.0 mm; 0.27 mm entre agujero y almena (regla: 0.5 mm) |
| Vía en pad | ningún centro de vía en un pad; en el pad 6 de J3 el taladro invade 0.07 mm |
| Serigrafía | texto de 1.0 mm de alto y 0.15-0.17 mm de trazo |
| Bordes cortos (V-cut) | relleno de cobre a 0.5 mm; pad más cercano (J7) a 0.43 mm |

## DFA
- Todo en la cara superior excepto J3 (SPI, opcional). Sin J3, componentes en una sola cara.
- Montaje a tope: retrabajo difícil. La placa suelta no lleva fiduciales; los lleva el panel.
- Con J3 soldado o pines en J7 la placa no asienta plana como módulo de almenas.
- J8 son pads destapados en la cara inferior: la placa que la reciba no debe tener cobre expuesto debajo.
- Referencias ocultas en la serigrafía; usar F.Fab.
- Los rótulos junto al USB-C (`SCK`, `3V3`, `MISO`, `MOSI`) van girados, entre las almenas y las ranuras.

## USB full-speed: simulado, no medido
| Tramo | D+ | D- |
|---|---|---|
| USB-C a USBLC6 (según orientación del cable) | 2.3-3.5 mm | 2.3-5.2 mm |
| USBLC6 a STM32 | 10.9 mm | 9.9 mm |
| USBLC6 a J5 | 13.7 mm | 8.9 mm |
| USBLC6 a R11 | 4.1 mm | - |

- Desfase del USB-C al micro: 1 mm como máximo.
- Par principal sin vías y sin pistas en la capa de tierra debajo.
- Sin impedancia controlada (pistas de 0.127 mm, no calculadas para 90 Ohm).
- Sin resistencias serie: AN4879 indica que el STM32F103 no las necesita.
- J5.4 y J5.5 comparten D+/D- con el USB-C. No usarlos como GPIO ni colgarles cables
  largos mientras se use USB.
- R11 es fija y no hay detección de VBUS. Para forzar otra enumeración, poner PA12 en bajo unos ms.
- Simulación en LTspice (8 casos por sentido): ojo de al menos 3.04 V y 80.8 de 83.3 ns, jitter de 1.2 ns como máximo.
  Detalle y límites del modelo en CALCULOS.md, 6.1.

![Diagrama de ojo simulado](img/usb_ojo.png)

## Alimentación
USB-C → fusible 500 mA → diodo → AP2112K-3.3. VIN entra por su propio diodo.
El pin VBUS (J4.12, rotulado `VBUS`) es VBUS después del fusible y antes del diodo. **No inyectar tensión por ese pin**: con el USB
puesto empujaría corriente hacia el PC (el fusible no bloquea el sentido). Para alimentar desde fuera usar VIN.

- Camino USB al fusible: mínimo 0.207 mm. Camino VIN: mínimo 0.167 mm.
- Caídas de tensión menores de 0.1 V. El límite es térmico, no de las pistas (ver CALCULOS.md).

## Otras limitaciones
- C10 y C11 (VDDA) a unos 4.5-5.5 mm de sus pines; C12 (NRST) a 6.4 mm (12 mm de pista), movido para hacer sitio a R12.
- Y1 (8 MHz, HCI C22435075, CL 8 pF, con C1 y C2 de 10 pF y R12 de 1 kΩ en serie con OSC_OUT): potencia simulada de
  185 µW con 100 Ω y 236 µW con 200 Ω (máximo 300 µW). Arranque simulado hasta 273 Ω en el peor caso. Su hoja no da la
  resistencia interna a 8 MHz: **medir arranque y corriente en el prototipo** (CALCULOS.md, 3.3).
- Bajo Y2 (32.768 kHz) ya no hay pistas, vías ni masa en la cara superior.
- Los modelos 3D están en los footprints de la PCB; "Update footprints from library" los quitaría.

## Pedido en JLCPCB
Archivos en `../copper-out/fab/`: `STM32F103PulsarUSB-JLCPCB.zip`, BOM y CPL.

- 44 posiciones; 14 piezas básicas, 3 preferidas, 10 extendidas (unos 30 USD de cargo).
- 27 de 27 códigos LCSC con existencias para 5 placas (consulta del 5 de diciembre de 2026).
- Quitar J4 y J5 del BOM (son las almenas) y J7 del BOM y CPL (se suelda a mano). J8 ya va fuera.
- Revisar en la vista previa la orientación de cada pieza, en especial U1, U3, U4, J1 y los botones.
- Marcar **Castellated Holes** y acabado **ENIG** (HASL no sirve para almenas).
- Montaje: solo servicio **Standard** (Economic no admite almenas), con el panel de abajo.
- **Almenas: se dejan como las de UNIT** (0.27 mm entre almena y agujero interior; JLCPCB publica 0.45-0.6 mm).
  Preguntarlo antes de pagar; pueden rechazarlas. Ver CALCULOS.md, 7.1.
- Archivos exportados con KiCad 10.0.8. Tras cualquier cambio: rellenar zonas, repetir DRC y volver a exportar.

## Panel de montaje (`../panel/`)
- 4 unidades en fila, 91.12 x 70.18 mm. Archivos: `STM32F103PulsarUSB-panel-JLCPCB.zip`, `STM32F103PulsarUSB-panel-BOM-JLCPCB.csv`,
  `STM32F103PulsarUSB-panel-CPL-JLCPCB.csv` (176 posiciones, designaciones con sufijo `_1` a `_4`).
- Bordes largos (almenas): fresado de 2 mm. Bordes cortos: V-cut a los rieles de 13.5 mm. El fresado entra 3.3 mm por cada
  borde corto para que el V-cut no pase junto a los agujeros de montaje. Rieles laterales de 5 mm.
- 3 fiduciales de 1 mm por cara y 4 agujeros de utillaje de 2 mm. Líneas rotuladas `V-CUT` en la capa de contorno.
- DRC del panel: 0 errores. El número de taladros es 4 veces el de la placa suelta, más los 4 de utillaje.
- Al pedir: indicar que ya viene panelizado (un diseño, 4 unidades) y que combina fresado y V-cut. Montaje **Standard**.
- Separar con herramienta de V-cut o con cuidado: J1 queda a ras de una línea y J7 casi a ras de la otra.
- J4, J5 (cobre) no van en el BOM del panel; J7 no tiene código LCSC (soldarlo a mano o desmarcarlo).
- Es una copia de la placa: si la placa cambia, hay que regenerar el panel.
- Sin probar en fábrica: JLCPCB no lo ha revisado todavía.

## Conectores
- J7 SWD (tira de 1x4, 2.54 mm): 1 3V3, 2 SWDIO, 3 SWCLK, 4 GND. Pin 1 cuadrado.
- J8, pads para soldar en la cara inferior, con las seis señales. Vistos desde atrás:

  | | izquierda | derecha |
  |---|---|---|
  | fila 1 | 3V3 (cuadrado) | SWDIO |
  | fila 2 | SWCLK | SWO |
  | fila 3 | NRST | GND |
- J2 Qwiic vertical: I2C1 PB6/PB7, pull-ups 2.2 kOhm.
- J3 SPI (JST SH vertical, C160392): SCK, MOSI, MISO, CS, 3V3, GND.

## LEDs y botones
- D3 encendido (verde, 0402); D4 usuario (PC13, activo en bajo).
- SW1 RESET, SW2 BOOT.
- SW3 USUARIO en PB5, activo en bajo: activar el pull-up interno.

## Pinout
| Pin | J4 (izquierda) | J5 (derecha) |
|---|---|---|
| 1 | SCK / PA5 | MISO / PA6 |
| 2 | 3V3 | MOSI / PA7 |
| 3 | EN | CS / PA4 |
| 4 | A0 / PA0 | D+ / PA12 |
| 5 | A1 / PA1 | D- / PA11 |
| 6 | A2 / PA2 | D7 / PB15 |
| 7 | A3 / PA3 | D6 / PB14 |
| 8 | SDA / PB7 | D5 / PB13 |
| 9 | SCL / PB6 | D4 / PB12 |
| 10 | A6 / PB0 | D3 / PB11 |
| 11 | A7 / PB1 | D2 / PB10 |
| 12 | VBUS | GND |
| 13 | NRST | NRST |
| 14 | GND | RX / PA10 |
| 15 | VIN | TX / PA9 |
