# CA-53W smart watch board: parts and pin assignments

Status: draft for schematic entry, 2026-12-04. Nothing here has been built or measured on a real watch yet.

Every value below comes from a datasheet, vendor page or published project file, read on 2026-12-04, unless it is marked **(inferred)** or **(to confirm)**. Sources are listed at the end.

## What this is

A replacement board for the Casio CA-53W-1 calculator watch (Casio module 3208), in the spirit of
[F91 Kepler](https://github.com/PegorK/F91_Kepler): Bluetooth and an OLED in the original case, keeping the
original keypad, side buttons, strap and piezo. Added on top of Kepler: a rechargeable battery, a custom
deeper plastic back plate, and sealed charge contacts so the watch can be waterproof.

## Features the watch must do (chosen by the owner 2026-12-04)

Phone over Bluetooth:
- Notifications (calls, texts, app alerts with sender name)
- Music control from the keypad
- Find phone / find watch
- Time, time zone, weather and calendar sync

Keypad (16 keys), beyond the calculator:
- Bluetooth keyboard / macros (acts as a wireless keypad for a PC or phone)
- Quick replies and short text entry
- Direct-launch keys (timer, stopwatch, alarm, flashlight, counter)
- Games
- BLE security work (sniff / relay). Built for the owner's own devices and learning; the radio is wired, the pentest firmware is the owner's to write.

Extra hardware on the board:
- Flashlight / backlight LED
- Environment sensors (temperature, pressure / altitude, compass)

Display behaviour:
- OLED, wakes on a button press (not always-on)

Almost every keypad and phone feature is firmware on the nRF54L15 and costs no extra parts. The flashlight LED,
the environment sensors and the display each add parts, folded into the parts list below.

## Mechanical (from published CA-53W projects, to confirm on a real watch)

| Item | Value | Source |
|---|---|---|
| Board outline | 25.6 x 27.6 mm, 2.5 mm corner radius, 0.6 mm relief on the lower 11.1 mm of the side-button edge | GoodWatch `goodwatch30.kicad_pcb` |
| Keypad contact | 9 pads, 1.5 mm pitch, 0.985 x 1.75 mm, row centre 2.6 mm above bottom edge, first pad 6.7 mm from left edge; 8 of the 9 pads used as a 4x4 matrix | GoodWatch |
| Original LCD contact (not used by this board) | 35 pads, 0.6 mm pitch, row centre 11.4 mm below top edge | GoodWatch |
| Holes | two 1.2 mm unplated at x = 1.6 and 23.9 mm, 13.8 mm above bottom edge; two 1.0 mm unplated at top edge | GoodWatch |
| Component height, display side | about 1.00 mm | Outatime Pro project log |
| Board thickness | 0.8 mm planned. Original thickness not found; Outatime Pro uses 0.6 mm | - |

GoodWatch has no licence file, so its files are used as a measurement reference only. Nothing is copied from them.

### Dimensions found in a CAD model (GoodWatch `measurements/`, a hobbyist FreeCAD caliper model, not Casio data)

| Item | Value | Note |
|---|---|---|
| LCD glass | 23.7 x 11.6 x 0.7 mm | original segment LCD, which this board replaces |
| Display window in the case front | opening 23.0 x 10.5 mm; an upper bound on what is visible | the replacement display must show through this |
| Component height limit, display side of board | about 0.65 mm | a chip antenna does not fit here; tall parts go on the rear |
| Caseback | stainless steel, 4 PH000 screws into plastic, rubber sealing ring | screw spacing and dish depth still not published |
| Piezo | disc glued to the caseback, met by a coil spring through a hole at the keypad end | disc diameter not published |
| Keypad matrix (GoodWatch, firmware-remappable) | rows: `7 8 9 /` / `4 5 6 *` / `1 2 3 -` / `0 . = +`; 8 of 9 strip pads used, leftmost pad unused | legends are the physical keys |
| Side buttons | two on one side: MODE/C, and recessed ADJ; leaf springs to the board edge at 3.8 mm and 11.3 mm above the bottom edge | pusher diameter not published |

Local CAD copies: `C:\Users\Admin\AppData\Local\Temp\claude\s\531028030823\scratchpad\cad\`.

Still not published anywhere online (need a real watch): caseback outline, screw-hole spacing, dish depth;
gasket and screw part numbers and sizes; piezo disc diameter; exact visible window size; crystal-to-PCB depth;
total internal cavity depth; key pitch.

## Parts

| Block | Part | Package | JLCPCB no. | JLCPCB stock 2026-12-04 |
|---|---|---|---|---|
| MCU + Bluetooth | Nordic nRF54L15-QFAA-R | QFN48 6x6, 0.4 mm pitch | C42458750 | 6,884 |
| Charger / power | Nordic nPM1304-QEAA | QFN32 5x5, 0.5 mm pitch | C49448846 (R7), C49449665 (R) | 0 (pre-order). CSP version C49449664: 1,414 |
| Display | 0.87" 128x32 OLED, SSD1316, I2C (buydisplay ER-OLED0.87-1) | 14-pin solder-type FPC, 0.62 mm pitch; panel 29.0 x 8.7 x 1.25 mm | bought separately, hand-soldered | - |
| Battery | 3.7 V LiPo pouch with built-in protection. Example: DNK351220, 50 mAh, 3.5 x 12 x 20 mm | 2 wires | bought separately | size is final only after the back plate depth is known |
| Antenna | Rainsun AN2051-245 chip antenna | 5.05 x 2.0 x 1.07 mm | C99727 | 40,421 |
| 32 MHz crystal | 2016 size, CL 8 pF, +-40 ppm | - | to pick | - |
| 32.768 kHz crystal | 2012 size, CL 9 pF, +-20 ppm | - | to pick | - |
| Buzzer | original Casio piezo on the back plate, via spring contact | - | reused | - |
| Keypad, side buttons | original Casio parts | - | reused | - |
| Charge cable | 2-pin magnetic pogo, e.g. Xinyangze YZR0158 class, 2.5 mm pitch | - | C3001863 | not checked |

Passives follow the two Nordic reference circuits:
- nRF54L15: "Circuit configuration 1 for QFN48 (QFAA)", reference layout v0.8 (DC/DC inductor 4.7 uH on DCC is mandatory).
- nPM1304: reference configuration with BUCK1 only, no thermistor.

## Power tree

```
charge pad (+) --> series Schottky diode --> nPM1304 VBUS (4.0-5.5 V)
charge pad (-) --> GND
LiPo (+)       --> nPM1304 VBAT
nPM1304 VSYS   --> PVDD (buck input), LSIN1
nPM1304 BUCK1  --> 1.8 V rail: nRF54L15 VDD, nPM1304 VDDIO, OLED VDD (logic), I2C pull-ups
nPM1304 LSOUT1 --> OLED VBAT (charge-pump supply, needs 3.5-4.2 V), switched off when the display sleeps
```

- VSET1 = 47 kOhm to GND gives BUCK1 = 1.8 V. This is the arrangement Nordic's application example names for an nRF host.
- VSET2 grounded: BUCK2 off.
- NTC tied to GND and DISABLENTC set in firmware (no thermistor).
- CC1 / CC2 unused (plain 5 V on two pads; input limit stays at the 100 mA default).
- Charge settings in firmware for the 50 mAh example cell: 10 mA (0.2C, the cell's recommended rate), termination 4.20 V. nPM1304 range is 4-100 mA in 0.5 mA steps.
- The series Schottky on the charge pad is **(inferred)** design: Nordic gives no number for battery-to-VBUS leakage and states VBUS has no reverse-polarity protection. The diode covers both, so the exposed pads are dead when no charger is attached.
- Ship mode is left by attaching the charger (VBUS above 3.9 V). SHPHLD goes to a test pad only, not to an nRF pin (Nordic advises against that connection).

## nRF54L15 pin assignments

Rules that shaped this (Nordic product specification):
- Only ports P0 and P1 can wake the chip or raise pin interrupts. P2 cannot. So every key and button line is on P0 or P1.
- I2C (TWIM) is available on P1 and P0 only, and SCL must be on a clock pin.
- PWM is available on P1 pins only.
- P1.00 / P1.01 are the 32.768 kHz crystal pins.

| Pin | Name | Net | Notes |
|---|---|---|---|
| 1 | P1.00 / XL1 | XL1 | 32.768 kHz crystal |
| 2 | P1.01 / XL2 | XL2 | 32.768 kHz crystal |
| 3 | P1.02 / NFC1 | spare | test pad |
| 4 | P1.03 / NFC2 | spare | test pad |
| 5 | P1.04 (clock pin) | I2C_SCL | OLED + nPM1304, pull-up to 1.8 V |
| 6 | P1.05 | I2C_SDA | OLED + nPM1304, pull-up to 1.8 V |
| 7 | P1.06 | BUZZER | PWM to piezo through a series resistor |
| 8 | P1.07 | KEY_COL0 | keypad strip |
| 9 | P1.08 | KEY_COL1 | keypad strip |
| 37 | P1.09 | KEY_COL2 | keypad strip |
| 38 | P1.10 | KEY_COL3 | keypad strip |
| 39 | P1.11 | KEY_ROW0 | keypad strip |
| 40 | P1.12 | KEY_ROW1 | keypad strip |
| 41 | P1.13 | KEY_ROW2 | keypad strip |
| 42 | P1.14 | KEY_ROW3 | keypad strip |
| 23 | P0.00 | BTN_UPPER | side button leaf contact |
| 24 | P0.01 | BTN_LOWER | side button leaf contact |
| 27 | P0.02 | PMIC_INT | from nPM1304 GPIO1 |
| 28 | P0.03 | spare | test pad |
| 29 | P0.04 | spare | test pad |
| 15 | P2.04 | OLED_RES# | display reset |
| 18 | P2.07 | DBG_RX / SWO | test pad |
| 19 | P2.08 | DBG_TX | test pad |
| 11-14, 16, 17, 20, 21 | P2.00-P2.03, P2.05, P2.06, P2.09, P2.10 | spare | unconnected |
| 25 | SWDIO | SWDIO | programming pad |
| 26 | SWDCLK | SWDCLK | programming pad |
| 30 | nRESET | nRESET | programming pad |
| 31 | ANT | RF | Nordic filter network, then a pi-network footprint, then the chip antenna |
| 32 | VSS_PA | radio ground | per Nordic layout notes |
| 34, 35 | XC1, XC2 | 32 MHz crystal | internal load capacitors |
| 33, 43 | DECRF, DECA | 0.9 V decoupling | tied together |
| 45 | DECD | 0.9 V decoupling | |
| 46 | DCC | 4.7 uH to DECD | |
| 10, 22, 36, 47, 48 | VDD | 1.8 V | |
| 44, pad | VSS | GND | |

Which of the 9 keypad pads is which row and column is **(to confirm)** with a multimeter on the real keypad. The ROW/COL nets are all on wake-capable pins, so they can be swapped in firmware.

Programming pads (rear side, for pogo pins): VDD, GND, SWDIO, SWDCLK, nRESET, DBG_TX, DBG_RX, SHPHLD. Programmer: J-Link, or an nRF54L15 DK through its "Debug out" header.

## nPM1304 pin assignments (QFN32)

| Pin | Name | Net |
|---|---|---|
| 1 | VOUT1 | 1.8 V rail (sense) |
| 3 | SW1 | 2.2 uH to 1.8 V rail |
| 2, 6 | PVSS1, PVSS2 | GND |
| 4 | PVDD | VSYS |
| 5, 32 | SW2, VOUT2 | BUCK2 unused **(to confirm unused-pin handling in the datasheet)** |
| 7 | GPIO0 | spare |
| 8 | GPIO1 | PMIC_INT |
| 9, 10, 11 | GPIO2-4 | spare |
| 12 | VDDIO | 1.8 V rail |
| 13, 14 | SDA, SCL | I2C_SDA, I2C_SCL (address 0x6B) |
| 15 | SHPHLD | test pad |
| 16 | VSET2 | GND |
| 17 | VSET1 | 47 kOhm to GND |
| 18 | NTC | GND |
| 19 | VBAT | LiPo + |
| 20 | VSYS | VSYS |
| 21 | VBUS | charge pad + through Schottky |
| 22 | VBUSOUT | decoupling capacitor only |
| 23, 24 | CC1, CC2 | GND |
| 25, 26, 27 | LED0-2 | unused **(to confirm)** |
| 28, 29 | LSIN1, LSOUT1 | VSYS in, OLED VBAT out |
| 30, 31 | LSIN2, LSOUT2 | unused **(to confirm)** |
| pad | AVSS | GND |

## OLED tail (ER-OLED0.87-1, 14 pins)

| Pin | Name | Net |
|---|---|---|
| 1, 2 | C2P, C2N | 1.0 uF flying capacitor |
| 3, 4 | C1P, C1N | 1.0 uF flying capacitor |
| 5 | VBAT | nPM1304 LSOUT1, 1.0 uF to GND |
| 6 | VBREF | not connected |
| 7 | VSS | GND |
| 8 | VDD | 1.8 V, 1.0 uF to GND |
| 9 | RES# | OLED_RES# |
| 10 | SCL | I2C_SCL |
| 11 | SDA | I2C_SDA |
| 12 | IREF | resistor to GND, value **(to confirm)** |
| 13 | VCOMH | 2.2 uF to GND |
| 14 | VCC | 2.2 uF to GND |

Capacitor values are from the SSD1316 controller datasheet's charge-pump example; which value sits on which pin is **(inferred)** from the figure and must be checked against the datasheet drawing. I2C address 0x3C **(inferred)**.

## Ordering notes (JLCPCB)

- Online editor: EasyEDA orders to JLCPCB from inside the editor. The nRF54L15 part page shows an EasyEDA library entry; the nPM1304 QFN32 one is not confirmed.
- Assembly tier: Nordic's reference circuit uses 0201 parts and this board has parts on both sides, so it needs JLCPCB **Standard** assembly (Economic is single-sided, 0402 minimum).
- Standard assembly needs boards of 70 x 70 mm or more, so this 25.6 x 27.6 mm board goes in a panel with edge rails (rails 5 mm or wider).
- 0.8 mm thickness is offered in both tiers.

## Cost and timeline (research 2026-12-04, estimates marked)

| | 2 watches | 5 watches |
|---|---|---|
| JLCPCB boards + Standard assembly + parts + UPS + 35% US tariff | ~$273 (est) | ~$324 (est) |
| CA-53W-1 watches at $39.95 | $79.90 | $199.75 |
| Displays + batteries + pogo cables | ~$29 (est) | ~$73 (est) |
| nRF54L15 DK programmer (once) | $39.00 | $39.00 |
| **Total, less back plate** | **~$421 (est)** | **~$636 (est)** |

- Per-board parts about $10 (nPM1304 QFN pre-order) or about $9.30 (CSP).
- JLCPCB pre-collects a **35% US tariff** on PCB and PCBA for individual buyers (their rate table, effective 2026-03-17).
- Timeline if all parts are in stock: about day 9 earliest, day 12-16 typical. With the zero-stock nPM1304 QFN pre-order: about day 30-45.

Key prices: nRF54L15 $4.61; nPM1304 QFN $4.22 (pre-order, 0 stock) / CSP $3.22 (1,414 stock) / DigiKey QFN $3.36 (429 stock);
AN2051 antenna $0.46; 32 MHz crystal from $0.07; 32.768 kHz crystal from $0.24; OLED panel $1.83 (buydisplay);
Adafruit 100 mAh LiPo $5.95; nRF54L15 DK $39.00; CA-53W-1 $39.95 (Walmart, in stock; Casio US sold out).

Sourcing changes: the pogo receptacle LCSC C3001863 is discontinued, use a 2-pin 2.54 mm magnetic pair (Amazon ~$6.80
or AliExpress ~$1). Order the watch from Walmart; Casio US is sold out and Amazon quotes Dec 23 - Jan 8.

## Open items

0. **Display fit (first to settle).** The 0.87" (29.0 x 8.7 mm) and 0.91" (30.0 x 11.5 mm) OLED panels are wider than the 25.6 mm module cavity and the 23.0 x 10.5 mm window, even though their active areas fit. The display must be re-chosen to a panel whose glass outline fits inside about 25 x 11 mm, or mounted by the custom front/back parts. Resolve once the watch is measured.
1. nPM1304 QFN32 is at zero stock at JLCPCB. Choices: pre-order it, consign a DigiKey unit ($3.36, 429 in stock), or switch to the in-stock CSP package (harder to inspect and rework).
2. Piezo loudness at 1.8 V direct drive is unknown **(inferred: quiet)**. Casio's original board is presumed to have used a 14 mH inductor; Outatime Pro uses a PAM8904 driver.
3. OLED VBAT needs 3.5 V or more, so the display is out of spec once the battery drops below about 3.5 V.
4. Antenna match on a board this small must be tuned; a pi-network footprint is kept for that. Keep-out for the AN2051 was not found.
5. Does the 29.0 x 8.7 mm OLED fit the CA-53W window and LCD seat? Needs the watch.
6. All **(to confirm)** rows above.

## Sources

- Nordic nRF54L15 product specification: https://docs.nordicsemi.com/r/bundle/ps_nrf54l15/
- Nordic nRF54L15 QFAA reference layout v0.8: https://www.nordicsemi.com/Products/nRF54L15/Reference-layout
- Nordic nPM1304 product specification: https://docs.nordicsemi.com/r/bundle/ps_npm1304/
- ER-OLED0.87-1 datasheet: https://download.mikroe.com/documents/datasheets/ER-OLED0.87-1_datasheet.pdf
- SSD1316 datasheet: https://luma-oled.readthedocs.io/en/latest/_downloads/3e339f2a68629753fa43c224189f1638/SSD1316.pdf
- DNK351220 cell: https://www.dnkpower.com/wp-content/uploads/2023/11/DNK351220-3.7V-50mAh-Lipo-Battery-Specification.pdf
- Rainsun AN2051-245: https://www.micros.com.pl/mediaserver/info-rf%20blu-ant2051-245.pdf
- GoodWatch (CA-53W board measurements): https://github.com/travisgoodspeed/goodwatch
- Outatime Pro (CA-53W, CC BY-SA 4.0): https://github.com/evyd13/outatime-pro
- F91 Kepler (MIT, Pegor 2022): https://github.com/PegorK/F91_Kepler
- JLCPCB assembly capabilities: https://jlcpcb.com/capabilities/pcb-assembly-capabilities
