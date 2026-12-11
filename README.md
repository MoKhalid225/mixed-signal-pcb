# Mixed Signal Board

A 4-layer, **80 × 47.5 mm** controller board designed in Altium Designer 24. An STM32F407 runs 10/100 Ethernet, a 24-bit ADC, an I2S stereo audio DAC, a brushed-DC motor H-bridge and a USB-UART, with an on-board STM32F103 acting as its USB debug probe. The layout keeps the motor power, fast digital and quiet analog sections apart on one compact board.

![3D view, top](docs/images/pcb_3d_top.png)

## Key specs

| | |
|---|---|
| Board | 80.0 × 47.5 mm, 4 layers, 152 parts on both sides |
| Main MCU | STM32F407VGT6, Cortex-M4F, 168 MHz |
| Interfaces | 10/100 Ethernet (RMII), I2S line out, 4-channel 24-bit ADC, USB-UART, USB debug, DC motor |
| Power | 12 V in, 3.3 V LDO for logic, 12 V direct to the motor bridge |
| DRC | 0 electrical violations (clearance, short, unrouted, width) |

## Block diagram

```mermaid
flowchart LR
    IN["12 V in"] --> LDO["3.3 V LDO"]
    LDO --> MCU["STM32F407"]
    MCU -- RMII --> PHY["DP83826 PHY"] --> RJ45["RJ45 + magnetics"]
    MCU -- I2S --> DAC["PCM5102A DAC"] --> OUT["Line out L/R"]
    MCU -- I2C --> ADC["ADS122C04 ADC"] --> AIN["Analog in"]
    MCU -- UART --> CH340["CH340C"] --> USB1["USB"]
    MCU -- PWM --> DRV["DRV8701E + MOSFET bridge"] --> MOT["Motor"]
    IN --> DRV
    DBG["STM32F103 debug probe"] -- SWD --> MCU
    USB2["USB (debug)"] --> DBG
```

## Design choices

| Block | Part | Why |
|---|---|---|
| MCU | STM32F407VGT6 | Built-in Ethernet MAC (RMII), I2S with its own audio PLL, and enough timers, I2C and UARTs for every block at once |
| Debug | STM32F103C8T6 | Acts as an on-board SWD probe (drives the F407's SWDIO, SWCLK and NRST) over its own native USB port, so no external programmer is needed |
| Ethernet | TI DP83826 + RJ45 with magnetics | Small 5 × 5 mm RMII PHY, industrial temperature range; integrated magnetics save a transformer |
| Audio DAC | TI PCM5102A | 3.3 V only, set up by pins (no I2C/SPI), ground-centred 2.1 Vrms output, so no DC-blocking caps; runs from the F407's I2S2 + MCLK |
| ADC | TI ADS122C04 | 24-bit delta-sigma with 4 inputs on 2 I2C pins, its own ferrite-filtered supply |
| Motor | TI DRV8701E + Diodes DMHT6016LFJ | Gate driver with current sense and chopping; four 60 V MOSFETs in one 5 × 4.5 mm package make a compact full bridge |
| USB-UART | WCH CH340C | Internal oscillator, no crystal |
| Power | LD1117S33 LDO, Schottky input diode | Simple, low-noise 3.3 V rail; each sensitive block (ADC, DAC, PHY, MCU VDDA) gets its own ferrite bead |

## PCB layout

| Layer | Use | Copper |
|---|---|---|
| 1 Top | Signals + GND pour | 0.5 oz |
| 2 GND | Solid ground plane | 1 oz |
| 3 PWR | Split plane: 3.3 V / 12 V | 1 oz |
| 4 Bottom | Signals + GND pour | 0.5 oz |

- **One solid ground plane, no split.** Analog, digital and motor currents are kept apart by placement, so their return paths don't cross.
- **Zoned placement.** Ethernet along one edge with its isolation area kept clear, the motor stage in its own corner, ADC and DAC together in a quiet corner near the MCU.
- **Rules first.** Seven net classes (analog, motor gate, motor power, power, clocks, high speed, digital) set the clearances and widths before routing; 100 Ω Ethernet and 90 Ω USB pairs are impedance controlled.
- **Kelvin current sense.** The motor return is a wide track, with the sense lines taken right at the shunt pads.
- **Shrunk from 80 × 55 mm to 80 × 47.5 mm** (13.6 % less area) by regrouping the motor stage and moving the lower mounting holes.

| Top | Bottom |
|---|---|
| ![Top](docs/images/pcb_top.png) | ![Bottom](docs/images/pcb_bottom.png) |

![Routing, all copper layers](docs/images/pcb_2d_routing.png)

<details>
<summary>3D bottom view</summary>

![3D view, bottom](docs/images/pcb_3d_bottom.png)

</details>

<details>
<summary>Schematic sheets</summary>

| Sheet | |
|---|---|
| Power input | ![](docs/images/sch_power_input.png) |
| STM32F407 | ![](docs/images/sch_stm32f407.png) |
| STM32F103 (debug probe) | ![](docs/images/sch_stm32f103.png) |
| Ethernet PHY | ![](docs/images/sch_ethernet_phy.png) |
| Audio DAC | ![](docs/images/sch_audio_dac.png) |
| ADC | ![](docs/images/sch_adc.png) |
| Motor driver | ![](docs/images/sch_motor_driver.png) |
| USB to UART | ![](docs/images/sch_usb_uart.png) |

</details>

## Status and open issues

Layout is complete and electrically DRC clean. Before fabrication:

- Connect the DRV8701E thermal pad (U3 pin 25) to GND in the schematic.
- Decide where EARTH (RJ45 shield network) connects: mounting holes or a single point to GND.
- Tie STM32F407 PDR_ON (pin 99) to VDD.
- Move the 50 mΩ motor shunt (R16) from 0603 to 1206 or larger (about 0.36 W at the chop limit).
- Use C0G instead of X7R for the audio filter caps (C69, C70) and align the crystal load-cap values with their part numbers.
- Clean up library silkscreen so DRC no longer hits its 500-violation cap on silk-to-mask warnings, and relax the Ethernet length-match tolerance.
- Set the core thickness in the layer stack.

## Files

| File | Content |
|---|---|
| `Mixed Signal Board.PrjPcb` | Altium project |
| `MainPCB.PcbDoc` | 4-layer layout |
| `*.SchDoc` | 8 schematic sheets (power, F407, F103, Ethernet, audio DAC, ADC, motor driver, USB-UART) |
| `docs/images/` | Screenshots used in this README |
