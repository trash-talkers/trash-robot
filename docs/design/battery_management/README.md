# Battery Management System (BMS)

Battery management subsystem for the trash-collecting robot. A dedicated MCU node:

- measures both packs and reports a **battery percentage**
- supervises **charging** and stops it on a fault or when the packs are full
- shows the percentage on an **OLED display**
- reports status to the Jetson over **CAN**

![BMS wiring sketch](bms_wiring.png)

Terminal positions in the sketch come from product photos, so check each one against its board's silkscreen before wiring.

---

## 1. Requirements

| # | Requirement |
|---|---|
| R1 | Runs on its own MCU and keeps working when the Jetson or the drivetrain MCU is off or has crashed. |
| R2 | Reports remaining charge as a battery percentage (whole robot and per pack). |
| R3 | Monitors every cell and each pack's current and temperature. |
| R4 | Makes charging safe: stops it on a cell over-voltage, an over-temperature or an over-current, and once the pack is full. |
| R5 | Shows the battery percentage on a local display. |
| R6 | Runs two 4S LiPo packs in parallel for longer runtime. |

## 2. Architecture

```
Pack A ─ fuse ─ INA260 A ─┬─ ideal diode A ─┐
                          └─ charge switch A ◄── charger ch1
Pack B ─ fuse ─ INA260 B ─┬─ ideal diode B ─┤
                          └─ charge switch B ◄── charger ch2
                                            └─► main bus ─┬─ 5 V buck → BMS logic
                                                          └─ main switch → drivetrain, Jetson

BMS MCU (NUCLEO-F401RE)
 ├─ I²C  → INA260 A/B, ADS1115 A/B (cell voltages), OLED
 ├─ SPI  → MCP2515 + TJA1050 → CAN bus → Jetson
 ├─ GPIO → charge switch A/B ON/OFF
 └─ ADC  → NTC A/B (pack temperature)
```

### Why these choices
- **Parallel through ideal diodes:** the packs can't push current into each other, either pack can be empty or unplugged, and each pack is measured on its own. Series wiring is out: 8S (33.6 V) is above the Jetson's 20 V limit.
- **Commercial balance charger, supervised by the BMS:** the charger does the constant-current/constant-voltage charge, the balancing and the stop at full. The BMS is an independent second layer that can cut each pack's charge path.
- **INA260 + ADS1115 for the prototype:** both are off-the-shelf breakouts. The final board replaces them with a TI BQ76920 per pack, which adds hardware cutoffs and cell balancing.

## 3. Power paths

### Discharge (per pack)
`pack + → fuse (10 A) → INA260 Vin+ → Vin− → node → ideal diode IN → OUT → main bus`

The INA260 sits before the node, so it measures discharge (+) and charge (−) current for coulomb counting.

### Charge (per pack)
`charger ch + → XT60 charge port → charge switch VOUT → VIN → node → INA260 → fuse → pack`

- The charge switch's **VIN is on the pack side**, so the pack always powers it. A LiPo charger won't start until it sees battery voltage on its output, so the switch can't depend on the charger for power.
- The BMS keeps the switch **closed by default** while the cells are healthy and not full, so the charger sees the pack and starts.
- Negative current on that pack's INA260 tells the BMS the pack is charging.
- The BMS pulses the switch **OFF** on any fault or once the pack is full.
- ⚠ Confirm with Pololu that the Big Pushbutton Power Switch conducts VOUT → VIN when on. If not, use a back-to-back MOSFET switch or a relay.

### Balance leads
Each pack's balance plug goes into a **4S JST-XH extension lead**:
- **Other end:** plugs into the charger's balance port for that channel.
- **Taps:** five thin wires spliced mid-lead (pack − and the four cell taps) feed the divider network and the ADS1115.
- **Pin order:** check with a meter. A full pack reads about 0 / 4.2 / 8.4 / 12.6 / 16.8 V.

### Logic power
- **5 V:** a Pololu D36V6F5 (5 V, 600 mA) runs from the main bus **before** the main switch, so the BMS stays on with the robot off. It feeds the Nucleo's E5V pin (move jumper JP5 to E5V), the MCP2515 VCC and the level shifter's HV side.
- **3.3 V:** the Nucleo's 3V3 pin feeds the INA260s, ADS1115s, OLED and the level shifter's LV side.
- **Ground:** all grounds are common.

## 4. Pin and address map

| Signal | Nucleo pin | Goes to |
|---|---|---|
| I²C SCL / SDA | D15 / D14 | INA260 A/B, ADS1115 A/B, OLED |
| SPI SCK / MOSI / MISO / CS | D13 / D11 / D12 / D10 | Level shifter → MCP2515 |
| CAN interrupt | D2 | MCP2515 INT (5 V; use a 5 V-tolerant pin) |
| Charge switch A ON / OFF | D4 / D5 | Pololu switch A |
| Charge switch B ON / OFF | D6 / D7 | Pololu switch B |
| NTC A / NTC B | A0 / A1 | Thermistor with a 10 kΩ pull-up to 3V3 |

| I²C device | Address | Setting |
|---|---|---|
| INA260 A | 0x40 | default |
| INA260 B | 0x41 | bridge A0 |
| ADS1115 A | 0x48 | ADDR → GND |
| ADS1115 B | 0x49 | ADDR → VDD |
| OLED (SSD1306) | 0x3C / 0x3D | per board; close its I²C jumpers first |

Check the F401RE datasheet that D12 (MISO) and D2 (INT) are 5 V-tolerant ("FT"), or route them through the level shifter.

## 5. Battery percentage (state of charge)

- **Per pack, coulomb counting:** integrate the INA260 current, `mAh_used += I·dt`.
- **Resting-voltage correction:** after about 30 minutes at rest (|I| < ~50 mA), reset the estimate from a LiPo open-circuit-voltage table using the average cell voltage.
- **Full-charge reset:** at the end of each charge, set the pack to 100% and update its learned capacity.
- **Robot %:** `(remaining_A + remaining_B) / (capacity_A + capacity_B)`.
- **0% = cutoff:** 0% is set at the cutoff (~3.5 V per cell under load), so "0%" means "stop now", not "cells damaged".
- **Under load:** voltage sags under motor load, so use voltage only for safety cutoffs, never for the percentage.

## 6. Protection thresholds (starting points)

| Condition | Action |
|---|---|
| Any cell > 4.22 V while charging | Open that pack's charge switch |
| Pack temperature outside 0–45 °C while charging | Open the charge switch |
| Pack temperature > 60 °C while discharging | Warn, then request shutdown |
| Average cell < 3.6 V (at rest) | Low-battery warning over CAN and on the OLED |
| Any cell < 3.5 V under load | Request a Jetson shutdown, then report 0% |
| Charge current above the set limit | Open the charge switch |
| MCU watchdog (IWDG) reset | Charge switches default to safe; re-check all packs before closing |

## 7. CAN messages (≤ 8 bytes, 500 kbit/s max with the 8 MHz MCP2515)

| Message | Contents |
|---|---|
| `battery_status` | pack mV `u16`, current mA `i16`, SOC % `u8`, temp °C `i8`, flags `u8`, seq `u8` |
| `cell_voltages_A` / `_B` | 4 × cell mV `u16` |
| `bms_fault` | code, pack, cell index, value |
| Received from the Jetson | `shutdown_ack`, `estop`, `config` |

## 8. Bill of materials

See [`bom.csv`](bom.csv). The prototype comes to about **$232**, not counting the two Zeee packs, the NUCLEO-F401RE and the MCP2515 module already on hand.

## 9. Charging procedure

1. Turn the robot's main switch **off**, so the charger only sees the packs and the small BMS draw.
2. Plug charger channel 1 into Pack A's XT60 charge port and its balance lead into Pack A's extension lead. Do the same for channel 2 and Pack B.
3. Start a LiPo **balance** charge at 4S, ≤ 1C (≤ 5.2 A). The BMS shows "charging" when it sees negative pack current.
4. Never charge unattended. Charge in a LiPo bag.

⚠ **Before the first charge:** both packs share a common negative in this design. Confirm the Q4AC's channels are isolated or allow a shared negative. If not, charge one pack at a time.

## 10. Open items

- [ ] Confirm the Pololu charge switch conducts VOUT → VIN when on, and blocks both directions when off.
- [ ] Confirm which way the ideal diode boards' IN/OUT terminals go, from the silkscreen.
- [ ] Confirm whether the Q4AC's channels can share a negative.
- [ ] Choose divider values (e.g. 100k:22k per tap). Reduce or switch off their idle drain, which pulls unevenly on the cells.
- [ ] Verify the 5 V tolerance of the Nucleo pins that carry the MCP2515's MISO and INT.
- [ ] Firmware: drivers (INA260 done, ADS1115, MCP2515, SSD1306), SOC estimator, charge state machine, CAN messages.
- [ ] Later: KiCad board with a BQ76920 per pack.
