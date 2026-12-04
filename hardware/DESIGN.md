# CA-53W smart watch board: design

Status: parts chosen, pre-schematic. Revised 2026-12-04 for the owner's requirements: **full color, great battery,
hackable, create games, run whatever**. Nothing has been built or test-fitted in a real watch yet.

Every value below comes from a datasheet, vendor page or published project file, read on 2026-12-04, unless it is
marked **(inferred)**, **(estimate)** or **(to confirm)**. Sources are listed at the end.

## What this is

A replacement board for the Casio CA-53W-1 calculator watch (Casio module 3208), in the spirit of
[F91 Kepler](https://github.com/PegorK/F91_Kepler): Bluetooth and an OLED in the original case. It keeps the original
keypad, side buttons, strap and piezo. Beyond Kepler, it adds:
- a full-color AMOLED;
- a large rechargeable battery;
- native USB and charging through sealed pads on a custom deeper plastic back plate, so the watch can be waterproof
  and reprogrammed without opening it;
- 16 MB of storage for games and apps.

## Owner requirements (2026-12-04)

- **Board:** significantly capable; full color; great battery; hackable; create games; run whatever.

**Phone over Bluetooth**
- Notifications
- Music control
- Find phone / find watch
- Time, weather and calendar sync

**Keypad, beyond the calculator**
- Bluetooth keyboard / macros
- Quick replies and text entry
- Direct-launch keys
- Games
- BLE security work on the owner's own devices: the radio is wired, and the firmware is the owner's to write.

**Extra hardware**
- Flashlight LED
- Environment sensors: temperature, pressure / altitude, compass

**Display**
- OLED, wakes on a button press, full color.

## Chosen parts

| Block | Part | Why | JLCPCB no. / source | Stock 2026-12-04 | Unit price |
|---|---|---|---|---|---|
| MCU + Bluetooth | **Nordic nRF5340** (aQFN94 7x7) | Dual Cortex-M33; app core at 128 MHz with 512 KB RAM and 1 MB flash. Hardware QSPI at 96 MHz. **Native USB.** BLE with HID. 48 GPIO. System ON 1.3-1.7 uA. Same chip and PMIC family as the open ZSWatch | C3015611 (X-ray inspection required) | 4,045 | $7.25 |
| Storage for games / apps | GigaDevice **GD25LQ128EWIGR**, 16 MB QSPI NOR, 1.8 V | Cheapest and best-stocked 16 MB part; 1 uA deep power-down | C2928889 | 4,887 | $1.16 |
| Display | **0.95" 120x240 full-color AMOLED** (buydisplay ER-OLED0.95-4C, SH8501, 4-wire SPI) | Only full-color OLED class close to the window. Active area 21.6 x 10.8 mm; glass 27.35 x 12.8 x 0.75 mm; 450 nits | buydisplay | in stock | $3.74 |
| AMOLED supply | TI TPS65631 (ELVDD +4.6 V, ELVSS negative), 3 x 3 mm **(compatibility to confirm)** | The panel needs +4.6 V / about -2.4 V | to source | not checked | not priced |
| Charger / power | Nordic **nPM1304** | Charges from 4 mA to 100 mA; two bucks; ship mode at 370 nA; Zephyr driver | CSP: C49449664 / QFN32: C49448846 | CSP 1,414 / QFN 0 (DigiKey QFN: 429) | $3.22 / $4.22 |
| Battery | **502530 protected LiPo, 370 mAh**, 30 x 25 x 5 mm (ampul.eu, EU). US option: Adafruit #4237, 350 mAh, 32.5 x 25 x 5 mm | Largest protected cell found that fits a back plate with about 30 x 32 mm inside | ampul.eu / Adafruit | in stock | EUR 5.62 / $5.95 |
| Pressure + temperature | Bosch **BMP581**, 2 x 2 mm, I2C 0x46 | 1.3 uA at 1 Hz | C5362283 | 23,780 | $2.21 |
| Compass | MEMSIC **MMC5603NJ**, 0.8 x 0.8 mm, I2C 0x30, 1.62-3.6 V | 1 uA power-down | C404328 | 14,169 | $0.29 |
| Flashlight | XL-3216UWC white LED, 1206 | 1.3 cd at 20 mA | C965828 | 294,416 | $0.01 |
| USB ESD | ST USBLC6-2P6 | Protects the exposed D+/D- pads | C15999 | 50,935 | $0.28 |
| USB / SWD switch | TI TS3USB221 (UQFN-10 1.5 x 2) | Same pads carry USB or SWD, so a bricked board can always be recovered | C130085 | 3,290 | $0.32 |
| Antenna | Rainsun AN2051-245 chip antenna | 1.07 mm tall | C99727 | 40,421 | $0.46 |
| Crystals | 32 MHz (e.g. YXC X201632MKB4SI, C718072) and 32.768 kHz 2012 +-20 ppm (e.g. Seiko SC-20S, C97603) | Timekeeping about +-1.7 s/day **(inferred)** | as listed | in stock | $0.11 / $0.24 |
| Charge + data cable | 4-contact magnetic pogo: VBUS, D+, D-, GND (Adafruit #5412 style, or ATTEND 303C IP67 4-pin) | One cable charges, flashes and runs serial / USB | Adafruit / DigiKey | in stock | $4.95 / $10.30 |
| Buzzer, keypad, side buttons | Original Casio parts | Reused | - | - | - |

Per-board parts are about **$17.20 (estimate)**: the $10.29 baseline plus $6.91 for the upgrade. The AMOLED supply chip is not priced.

### Why the nRF5340 and not the others (from the 2026-12-04 comparison)

- **nRF54L15 (previous pick):** no USB, 256 KB RAM, no hardware QSPI (its software QSPI has a reported hang after BLE
  bonding), and 31 GPIO against about 30 needed.
- **SiFli SF32LB52x (Pebble Time 2 chip):** has a GPU and PSRAM, but its Bluetooth stack is closed binaries. That
  works against "hackable".
- **ESP32-S3 / C6 / C5:** 28 mA active and a 240 uA light-sleep floor, so about half the battery life.
- **RP2350:** no radio, and dormant current is 1.4-1.8 mA as measured on boards.
- **Ambiq Apollo4 Blue Plus:** 0 stock.
- **nRF54H20:** not at LCSC.

## Display fit (first item to settle)

- No full-color panel (OLED, AMOLED or IPS TFT) fits inside the original Casio module frame, which is 25.9 mm wide
  inside.
- The AMOLED glass is 27.35 mm long. Its active area sits off-centre, toward the driver end.
- Plan: replace Casio's plastic module frames with our own 3D-printed frame, so the panel uses the case's inner width.
- The case is 34.4 mm wide outside; its inner width is not published. **To confirm by test-fitting the $3.74 panel in
  the opened watch.** No calipers are needed.
- Firmware: Zephyr and LVGL have no SH8501 / RM69310 driver, so one gets written on Zephyr's MIPI-DBI layer. This is
  ordinary SPI with a D/C pin.
- Fallback, only if the AMOLED cannot physically fit: JDI LPM009M360A, 72x144, 24.01 x 12.455 x 0.844 mm. It fits the
  original frame but has 8 colours, not full colour, and is not an OLED.

## Battery life (estimate, display lit 5% of the day = 1.2 h, BLE connected, 333 mAh usable from 370 mAh)

| Case | Lit current | mAh/day | Days |
|---|---|---|---|
| Typical watch face, about 20% of pixels lit | AMOLED 6.45 + MCU 3.52 + 1.0 allowance = 10.97 mA | 10.97 x 1.2 + 0.456 unlit + 0.069 notifications = 13.69 | **about 24 days** |
| Full-white screen | 18.56 + 3.52 + 1.0 = 23.08 mA | 23.08 x 1.2 + 0.456 + 0.069 = 28.22 | **about 12 days** |

- All inputs are inferred: AMOLED currents from the Truly TR095A120SPC datasheet at 85% conversion, and the unlit
  budget of 20 uA from part datasheets plus an assumed BLE connection cost.
- Screen-on time dominates (about 96% of daily charge in the typical case), so dark watch faces and short wake times
  are the biggest lever.

## Thickness

The 5 mm cell sits behind the board in the deeper back plate, where the original 1.6 mm coin cell sat. The watch grows
from 8.2 mm to roughly **12 mm (inferred)**.

## Power tree (inferred design from the datasheets)

```
4-pin pad VBUS --> Schottky --> nPM1304 VBUS, nRF5340 VBUS (USB)
4-pin pad D+/D- --> USBLC6 ESD --> TS3USB221 --> nRF5340 USB  or  SWDIO/SWDCLK (default by resistor: SWD)
LiPo 370 mAh   --> nPM1304 VBAT
nPM1304 VSYS   --> PVDD, TPS65631 input (AMOLED +4.6 V / negative), flashlight LED switch
nPM1304 BUCK1  1.8 V --> nRF5340, GD25LQ128 flash, MMC5603NJ, BMP581, AMOLED IOVDD, nPM1304 VDDIO
nPM1304 BUCK2  3.0 V --> AMOLED VCI (2.4-3.3 V), switched off when the display sleeps
```

- VSET1 47 kOhm (BUCK1 = 1.8 V), VSET2 150 kOhm (BUCK2 = 3.0 V); NTC to GND with DISABLENTC set; CC1/CC2 to GND.
- Charge current 100 mA (0.27C on 370 mAh). Drop to 74 mA or less below 15 C **(inferred, from cell datasheets)**.
- nRF5340 supply range and 32 MHz SPI capability for the AMOLED: **to confirm** in the nRF5340 product specification.
- nRF5340 pin assignments: **to do**, from the nRF5340 aQFN94 pin table. The previous nRF54L15 table is retired.
- The aQFN94 package may need via-in-pad or finer vias: **to confirm** with JLCPCB capabilities.

### nPM1304 pins (QFN32 numbering; CSP balls to map if the CSP is used)

| Pin | Name | Net |
|---|---|---|
| 1, 3 | VOUT1, SW1 | 1.8 V rail, 2.2 uH |
| 32, 5 | VOUT2, SW2 | 3.0 V rail, 2.2 uH |
| 2, 6 | PVSS1, PVSS2 | GND |
| 4 | PVDD | VSYS |
| 8 | GPIO1 | PMIC_INT to nRF5340 |
| 12 | VDDIO | 1.8 V |
| 13, 14 | SDA, SCL | I2C (address 0x6B) |
| 15 | SHPHLD | test pad |
| 16, 17 | VSET2, VSET1 | 150 kOhm, 47 kOhm to GND |
| 18 | NTC | GND |
| 19 | VBAT | LiPo + |
| 20 | VSYS | VSYS |
| 21 | VBUS | pad VBUS through Schottky |
| 22 | VBUSOUT | decoupling capacitor only |
| 23, 24 | CC1, CC2 | GND |
| 7, 9-11, 25-31 | GPIO0, GPIO2-4, LED0-2, LSIN/LSOUT1-2 | unused **(to confirm unused-pin handling)** |

## Mechanical

### From published CA-53W projects

| Item | Value | Source |
|---|---|---|
| Board outline | 25.6 x 27.6 mm, 2.5 mm corner radius, 0.6 mm relief on the side-button edge | GoodWatch `goodwatch30.kicad_pcb` |
| Keypad strip | 9 pads, 1.5 mm pitch, 0.985 x 1.75 mm, row centre 2.6 mm above bottom edge, first pad 6.7 mm from left | GoodWatch |
| Keypad matrix | rows `7 8 9 /`, `4 5 6 *`, `1 2 3 -`, `0 . = +`; leftmost of 9 pads unused | GoodWatch wiki |
| Side buttons | MODE/C and recessed ADJ; leaf springs to the board edge at 3.8 mm and 11.3 mm above bottom | GoodWatch |
| Board thickness | 0.6 mm used by replacement designs | Outatime Pro, Cuora |

GoodWatch has no licence file, so it is used as a measurement reference only; nothing is copied from it.

### From the GoodWatch `measurements/` CAD (hobbyist FreeCAD caliper model)

| Item | Value |
|---|---|
| Original LCD glass | 23.7 x 11.6 x 0.7 mm |
| Frame opening over display | 23.0 x 10.5 mm |
| Front frame / rear frame | 3.3 mm / 2.0 mm thick |
| Component height, display side | about 0.65 mm |
| Caseback | stainless steel, 4 PH000 screws into plastic, rubber sealing ring |
| Piezo | glued to caseback, coil spring through the rear frame at the keypad end |

Local copies: `C:\Users\Admin\AppData\Local\Temp\claude\s\531028030823\scratchpad\cad\`.

### Not published anywhere online

- Case inner width (decides the AMOLED fit).
- Caseback outline, screw-hole spacing, dish depth.
- Gasket and screw sizes.
- Piezo disc diameter.
- Exact visible window.
- Crystal-to-PCB depth.
- Key pitch.

These come from the real watch.

## Cost (estimate, 2026-12-04, delivered to the US)

| | 2 watches | 5 watches |
|---|---|---|
| Bare PCB, 5 panels 70x70 2x2, 4-layer 0.8 mm ENIG | $45.30 | $45.30 |
| Standard assembly, both sides (+8 unique parts x $1.53 over baseline) | $125.78 | $136.65 |
| Board parts ($10.29 baseline + $6.91 upgrade per board) | $38.64 | $86.04 |
| 35% US tariff on the three lines above (JLCPCB DDP) | $73.40 | $93.80 |
| JLCPCB shipping, UPS DDP | $25.51 | $25.51 |
| **JLCPCB subtotal** | **$308.63** | **$387.30** |
| CA-53W-1 at $39.95 | $79.90 | $199.75 |
| AMOLED at $3.74 | $7.48 | $18.70 |
| Battery at $5.95 | $11.90 | $29.75 |
| 4-pin magnetic USB cable at $4.95 | $9.90 | $24.75 |
| Programmer: nRF54L15 DK (its Debug-out programs nRF53 targets), once | $39.00 | $39.00 |
| **Total** | **$456.81** | **$699.25** |

- Not included:
  - back plate and frame 3D printing (SLA from $0.30 a part plus 40% tariff and shipping, not quoted);
  - the AMOLED supply chip;
  - buydisplay and Adafruit shipping;
  - passives beyond the $0.01-each assumption.
- The assembly fee table and the 35% tariff base come from JLCPCB's published pages. No live assembly quote was
  possible without Gerbers.

## Timeline

- **Parts:** all in stock if the nPM1304 CSP is used. The QFN32 is 0 at JLCPCB: a pre-order puts boards at about
  day 30-45, and consigning a DigiKey QFN is also possible.
- **Board order to delivery:** about day 9 earliest, day 12-16 typical (estimate).
- **Before the board can be ordered:** schematic, layout, and the AMOLED test-fit in a real watch, which fixes the
  frame and display position.

## Open items

1. AMOLED test-fit in the real watch (case inner width).
2. nPM1304 package: CSP (in stock) or QFN32 (pre-order or DigiKey consign).
3. TPS65631 compatibility with the SH8501 / RM69310 panel supply (SWIRE vs CTRL).
4. nRF5340 pin assignment; supply range; aQFN94 fab rules at JLCPCB.
5. Antenna match on a small board; keep a pi-network footprint.
6. Piezo loudness at 1.8 V drive (Casio's board used a 14 mH inductor).
7. Back plate and front frame CAD: battery pocket, 4 sealed pads, gasket seat, piezo, screw pattern.

## Sources

- nRF5340: https://www.nordicsemi.com/Products/nRF5340 ; product brief https://cd0.nordicsemi.com/-/media/Software-and-other-downloads/Product-Briefs/nRF5340-SoC-PB.pdf
- nPM1304: https://docs.nordicsemi.com/r/bundle/ps_npm1304/
- AMOLED: https://www.buydisplay.com/0-95-inch-micro-full-color-amoled-display-panel-rgb-120x240-sh8501-spi ; https://www.panoxdisplay.com/uploadfile/datasheet/BO095F120S.pdf ; https://www.panoxdisplay.com/uploadfile/datasheet/TR095A120SPC_1-10_1.pdf
- TPS65631: https://www.ti.com/product/TPS65631
- GD25LQ128E: https://download.gigadevice.com/Datasheet/DS-00533-GD25LQ128E-Rev1.3.pdf
- 502530 370 mAh: https://ampul.eu/en/battery/4044-li-pol-battery-370mah-37v-502530 ; Adafruit #4237: https://www.adafruit.com/product/4237
- BMP581: https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp581/ ; MMC5603NJ: https://www.espruino.com/files/MMC5603NJ.pdf
- Adafruit #5412 cable: https://www.adafruit.com/products/5412 ; ATTEND 303C: https://www.digikey.com/en/products/detail/attend-technology/303C-C3018-25-04/27545529
- MCUboot USB serial recovery: https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/app_dev/bootloaders_dfu/mcuboot_serial_recovery.html
- ZSWatch (nRF5340 + nPM1300 open watch): https://github.com/ZSWatch/ZSWatch
- JDI LPM009M360A (fallback): https://file2.dzsc.com/product/23/06/15/1205976_145554084.pdf
- GoodWatch (CA-53W measurements): https://github.com/travisgoodspeed/goodwatch
- Outatime Pro (CA-53W, CC BY-SA 4.0): https://github.com/evyd13/outatime-pro
- F91 Kepler (MIT, Pegor 2022): https://github.com/PegorK/F91_Kepler
- JLCPCB assembly pricing: https://jlcpcb.com/help/article/pcb-assembly-price ; tariff: https://jlcpcb.com/help/article/us-tariff-policy-faq
