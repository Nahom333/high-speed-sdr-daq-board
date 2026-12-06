# High-Speed SDR Data Acquisition Board (Cyclone IV FPGA + ADS4222 ADC)

A 4-layer board that samples a radio signal directly: RF input → transformer front end → 65 MSPS, 12-bit ADC → FPGA → USB to a PC.

Personal design project (July 2026), designed in Altium Designer. The design is complete and fully routed. It has not been fabricated, but I laid it out to a real manufacturer's (JLCPCB) published capabilities and stack-up data, as if it were going to production.

![3D view of the board](images/board_3d.jpg)

**Full schematics (no Altium needed): [Schematics.pdf](Schematics.pdf)**

## Signal chain
| Block | Part | What it does |
|---|---|---|
| RF input | SMA connector | Antenna or signal generator input |
| Front end | 2 × Mini-Circuits ADT1-6T+ transformers | Turn the single-ended input into the differential signal the ADC needs |
| ADC | TI ADS4222 | 12-bit, 65 MSPS, sends data out over LVDS |
| Clock | 65 MHz oscillator | Sampling clock for the ADC |
| FPGA | Intel Cyclone IV E (EP4CE10E22C8N) | Receives the LVDS data from the ADC |
| USB | Silicon Labs CP2102N + USB-C | Sends data to the PC, and powers the board |
| Power | TPS62130 buck + TPS79518 / TPS79525 LDOs | Makes the FPGA and ADC supply rails from USB 5 V |
| Programming | JTAG header | Loads the FPGA |

## PCB design
- 4 layers: top signal, ground plane, power plane, bottom signal
- Controlled impedance worked out from the manufacturer's stack-up: 100 Ω differential for LVDS (0.122 mm traces, 0.2 mm gap), 50 Ω for the RF input, 90 Ω differential for USB
- LVDS pairs length-matched; the RF section sits next to the SMA, away from the FPGA and the switching regulator
- 100% routed (332 of 332 connections); design rule check shows no clearance, short-circuit or unrouted-net errors

![Top layer](images/layout_top.jpg)
![Stack-up and impedance profiles](images/stackup_impedance.jpg)
![FPGA schematic sheet](images/schematic_fpga.jpg)

## Files
- `Schematics.pdf` - all 4 schematic sheets, readable in the browser

To open the full design, open `HS_LVDS_DAQ_CycloneIV_ADS4222.PrjPcb` in Altium Designer.
- `Overview.SchDoc`, `Power_Tree.SchDoc`, `FPGA.SchDoc`, `ADC.SchDoc` - schematic sheets
- `PCB_Board_.PcbDoc` - board layout
- `*.PcbLib`, `*.SchLib` - extra footprint and symbol libraries used in the project
- `images/` - screenshots
