# UPDI-interface

[![License: CC BY-NC-SA](https://img.shields.io/badge/License-CC_BY--NC--SA-purple.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Hardware: CERN-OHL-S](https://img.shields.io/badge/License-CERN--OHL--S--2.0-purple)](https://gitlab.com/ohwr/project/cernohl/-/wikis/uploads/819d71bea3458f71fba6cf4fb0f2de6b/cern_ohl_s_v2.txt)

This is a KiCad PCB that breaks out a common USB‑to‑TTL serial adapter (often sold as a “USB to TTL Serial Communication Conversion Module”) into UPDI, UART, and RS‑485 interfaces. The board is intended to sit between a USB-to-TTL serial adapter and the target hardware. I am using it with my ROV project.

## UART TX/RX swapping (poka‑yoke)

Getting UART TX and RX the wrong way round is easy at design time and painful to fix once the board is built. I have implemented a [poka‑yoke](https://en.wikipedia.org/wiki/Poka-yoke) crossover: two solder bridges let you route either straight‑through or swapped connections by changing which pads are bridged—no trace cuts or bodge wires. How it works and how to use it in other projects: [UART TX/RX swapping made simple](https://philipmcgaw.com/uart-tx-rx-swapping-made-simple/).

## License

 * Hardware design files in this repository are licensed under the **[CERN Open Hardware Licence v2 — Strongly Reciprocal (CERN-OHL-S-2.0)](https://gitlab.com/ohwr/project/cernohl/-/wikis/uploads/819d71bea3458f71fba6cf4fb0f2de6b/cern_ohl_s_v2.txt)**, an open source hardware license recommended by the [Open Source Hardware Association (OSHWA)](https://oshwa.org/).
 * Software files in this repository are licensed under the **[Creative Commons - Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/)**

- **Copyright:** [Philip McGaw](https://philipmcgaw.com/)

You may use, study, modify, and redistribute the source code, schematic and PCB layout under those terms. **Derivative designs must be released under the same license(s).** If you share the design or boards built from it, include a link to the licenses.

## Related links

- [SquashedFly](https://squashedfly.eu/)
- [UART TX/RX swapping made simple](https://philipmcgaw.com/uart-tx-rx-swapping-made-simple/) — poka‑yoke UART symbol and footprints used on this board
- [KiCad](https://www.kicad.org/) — PCB design software

## Design review — 13 December 2026 (updated 22 December 2026)

This review records a static engineering review of the current KiCad schematic and PCB source files. It is not a claim that the assembled board has been electrically tested or that KiCad ERC/DRC has passed. The schematic and PCB each contain 28 matching component references; the PCB source contains 190 track segments, 11 vias and one copper zone. All functional pads are assigned to nets; J18 has four unconnected mechanical/shield pads. A KiCad ERC/DRC run, visual layout inspection and powered bench validation remain outstanding. Confirm the points below against the final schematic, component datasheets, and the intended USB-to-UART adapter before manufacture.

### Overall assessment

The overall concept is sound: a common USB-to-TTL serial adapter is broken out to UPDI, two UART interfaces, and an RS-485 interface. The solder-selectable TX/RX crossover is a useful poka-yoke feature. The UPDI single-wire interface and shared UART resources are reasonable for a compact development/programming board.

The overall architecture remains viable and does not presently indicate a need for wholesale redesign. The current schematic and PCB both contain the STMicroelectronics ST4E1240 transceiver, JP3 supply selection, C20 local decoupling, R21 RTS0 pull-down, JP4 120 Ω termination link, and D14 Schottky-isolated J18 supply output. The earlier review statement that the PCB lacked the revised JP3 arrangement and JP4 is superseded. Static connectivity checks show the U7 pin mapping and these component-to-net connections are consistent. JP3 and J19 provide two alternative assembly options for selecting the target supply: a removable shunt for a reconfigurable development box, or a solder bridge for a fixed-voltage build. They must not both be populated/closed. The J18 footprint is still generic and has not been verified for the selected Amphenol connector. ERC/DRC, visual layout review and electrical testing remain outstanding.

### Findings and actions

1. **[Schematic and PCB updated — BOM/DRC verification outstanding] Replace MAX3072E with ST4E1240DT**

   The MAX3072E is a 3.3 V RS-485 transceiver; its specified operating supply is 3.3 V ±10 %. The current design connects its VCC pin to +5 V, which is outside its operating specification. Do not power the MAX3072E from +5 V.

   The selected replacement is the **STMicroelectronics ST4E1240DT** (SO-8), RS Components stock number **152-175**. It operates from 3.0 V to 5.5 V, allowing the same part to be used in both 3.3 V and 5 V designs. It is a half-duplex transceiver rated up to 40 Mbit/s, supports up to 100 nodes, and specifies ±12 kV IEC 61000-4-2 contact-discharge protection on the bus pins, plus fail-safe receiver, thermal shutdown and hot-swap features. See the [RS Components listing](https://uk.rs-online.com/web/p/line-interface-ics/0152175) and [STMicroelectronics datasheet](https://www.st.com/resource/en/datasheet/st4e1240.pdf).

   The schematic now connects U7 VCC to the JP3-selected +VSW rail. Select JP3 to match the target MCU supply: 3.3 V for a 3.3 V MCU, or 5 V for a 5 V MCU. This keeps the receiver output (RO) in the MCU's logic-voltage domain; no separate RO level-shifting arrangement is required on that basis.

   The exact **ST4E1240DT SO-8** order code is rated **−40 °C to +85 °C**; the +125 °C rating belongs to the DFN8 ST4E1240IQT variant. RS currently displays +125 °C in one product attribute, so use the manufacturer's ordering table as authoritative.

   The ST4E1240DT is the selected common transceiver for this interface and the Buoy common PCB. The schematic symbol and PCB footprint are both ST4E1240 in SO-8. The symbol pinout matches the ST datasheet: pin 1 RO, pin 2 active-low RE, pin 3 DE, pin 4 D, pin 5 GND, pin 6 A, pin 7 B, and pin 8 VCC. The PCB pad-to-net mapping is consistent: RO to RX0; RE and DE together to RTS0; D to TX0; A and B through their respective 10 Ω series resistors R18/R19; GND to ground; and VCC to the JP3-selected +Ve rail. C20 is fitted in the PCB data between +Ve and GND. The exact manufacturer order code ST4E1240DT and manufacturer field should still be recorded in the KiCad BOM fields. The SO-8 footprint and pad geometry must be checked in the final CAD/DRC review. Continue to review bus termination, biasing, connector protection and cable EMC independently.

   Supplier policy for this project is RS Components first, Farnell second. Do not introduce a third supplier without a compelling, explicitly justified reason.

2. **[Schematic updated — host polarity verification outstanding] RS-485 direction-control default**

   U7's active-low receiver enable (RE) and driver enable (DE) are both controlled by RTS0. This gives the intended half-duplex behaviour if the adapter/software polarity is as expected: RTS0 low selects receive; RTS0 high selects transmit.

   A 10 kΩ pull-down (R21) has been added to RTS0 in the schematic. This makes the intended hardware default receive, with the driver disabled, while the adapter is disconnected, resetting, or not actively driving the control line. Confirm RTS polarity in the host software and verify the physical PCB implementation.

3. **[Schematic and PCB updated — assembly verification outstanding] RS-485 termination**

   R17 provides 120 Ω termination across A and B. JP4 is present in both schematic and PCB as a normally bridged solder jumper. The PCB pad/net mapping places JP4 in series with R17 between B and A. Cut the bridge to disconnect termination when the board is not at a physical end of the RS-485 trunk. A bus should normally have termination only at its two physical ends. The intended use is a short, temporary bench connection; verify the solder-jumper default and actual resistance on the assembled board.

4. **[Schematic and PCB updated — layout verification outstanding] Local U7 decoupling**

   A **100 nF ceramic bypass capacitor (C20)** is present between U7 VCC and GND in both schematic and PCB. Its PCB footprint is placed adjacent to U7. Confirm the actual supply-pin-to-capacitor loop and ground return in the visual layout review; keep the connections short and low-inductance. This is local supply decoupling and should be present regardless of whether the transceiver is powered from 3.3 V or 5 V.

5. **[Scope clarification] RS-485 port protection and intended use**

   This board is an engineer-operated, bench-top diagnostic tool intended for temporary connections. It is not intended to be connected long-term to installed systems, building wiring, or permanent field infrastructure. On that basis, external A/B TVS protection is not a requirement for the stated use case and should not be added solely to meet an installation-level protection expectation.

   The ST4E1240DT's integrated bus-pin protection remains a device feature, but it does not make the port suitable for permanent installation or remove the need for sensible bench handling. If the product's intended use changes to long cables, permanent installation, or connection to externally routed wiring, reassess ESD, surge, common-mode and transient protection at the connector.

   R18 and R19 provide symmetrical 10 Ω series resistance in the A and B lines. Retain them provisionally and validate signal quality at the intended baud rate with the actual bench cable and connected equipment. The UPDI-interface RS-485 link must operate at the same baud rate as the Buoy common PCB or slower; it must never exceed the buoy's configured rate. The buoy's current maximum/default is 115,200 baud. Set the actual rate according to the connected device protocol, cable length, topology, and measured signal integrity.

6. **[Important] UART voltage levels are not selected by JP3**

   JP3 selects the target +Ve supply from +5 V or +3V3. It does not level-shift the UART TX/RX signals. The adapter's actual UART I/O voltage must be compatible with the target device.

   In particular, check the voltage presented to RX1 by the target UPDI line. The 470 Ω series resistor is not a logic-level translator and must not be treated as over-voltage protection. Confirm the target pin's input limits and the adapter's I/O levels for both 3.3 V and 5 V target configurations.

7. **[Important] External supply and USB-adapter power interaction**

   J16 exposes the +5 V, +Ve, and +3V3 rails, while the adapter headers also expose adapter supply rails. Applying an external supply at J16 while the USB-TTL adapter is also powering those rails could parallel supplies or back-feed the adapter.

   Define and document the permitted power-source arrangements. Ensure that external and USB-derived supplies cannot unintentionally drive one another; use explicit source selection or suitable power isolation/ORing if simultaneous connection is possible. Also define the available current and protection for the +5 V rail brought out at the RS-485 connector.

8. **[Documentation] UPDI connector pinout**

   J1 uses the familiar six-pin UPDI header positions for UPDI, target VCC, and GND, but pins 3, 4, and 5 are repurposed for the feedback LED and UART0 signals. The standard Microchip six-pin UPDI header defines pins 3, 4, and 5 as no-connect.

   This is a valid custom extension, but label it clearly as a non-standard/extended UPDI header. Check that any programmer cable or connected hardware leaves those additional pins undriven and will not conflict with the UART/LED circuitry.

9. **[Known design limitation — not required for intended use] No high-voltage UPDI activation**

   This board implements normal UPDI signalling only. It does not generate the high-voltage activation pulse required by some AVR UPDI devices/configurations to recover the interface after the UPDI pin has been repurposed or the relevant fuse configuration has disabled normal UPDI entry.

   This is a deliberate, known limitation of the design, not an outstanding fault. It is not required for the intended use case: programming the target devices in their normal UPDI configuration, including the planned ATtiny1614 application. If a target ever requires high-voltage UPDI activation for recovery, this board cannot perform that operation; use a suitable high-voltage-capable programmer or recovery arrangement.

   Keep this limitation visible in the project documentation so that users do not assume the interface provides full UPDI recovery capability.

10. **[Usage note] Shared UART resources**

   UART0 is shared between the external UART0 connector, the RS-485 transceiver, and the J1 crossover path. UART1 is shared between the external UART1 connector and the UPDI interface. These are alternative uses of the same serial resources, not independent interfaces that can all operate concurrently. Make this explicit in the connector/use documentation.


11. **[Electrical implementation present — footprint/BOM verification outstanding] 8P8C engineering connector and isolated target supply**

   J18 is present in the schematic and PCB as an 8P8C proprietary engineering cable interface only. It is **not Ethernet**: do not fit Ethernet magnetics, enable PoE, or connect it to network equipment. Mark the connector and nearby silkscreen clearly as **ENGINEERING — NOT ETHERNET**. Use a straight-through cable.

   **Selected connector for J18:** Amphenol **54602-908LF**, RS Components stock number **182-3029**. This is an unshielded, right-angle, through-hole 8P8C PCB jack. The intended mating-face orientation is tab-down. The current schematic symbol is J18 (Engineering port), but its footprint is still `Connector_RJ:RJ45_RCH_RC01937`; update/verify the footprint against the Amphenol manufacturer drawing before fabrication. Add the manufacturer and MPN to J18 KiCad BOM fields, then regenerate `KiCAD/bom/ibom.html`. Do not hand-edit the generated interactive BOM.

   Agreed pin assignment:

   | Pin | Signal |
   | --- | --- |
   | 1 | UPDI |
   | 2 | GND |
   | 3 | RS-485 A |
   | 4 | GND |
   | 5 | +VSW_OUT (JP3-selected, Schottky isolated) |
   | 6 | RS-485 B |
   | 7 | UART TX |
   | 8 | UART RX |

   Pins 3 and 6 form the RS-485 pair. Pins 2 and 4 are both ground. Pin 5 carries the JP3-selected nominal 3.3 V or 5 V supply, less the Schottky forward voltage. UART and UPDI logic levels are not level-shifted by this connector; verify compatibility with the connected target.

   D14, **Vishay SS14-E3/61T**, SMA package, RS Components stock number **638-7915**, is now present in both schematic and PCB. Its PCB pad mapping is pad 2 (+Ve, anode) to pad 1 (+VSW_OUT, cathode), matching the intended direction. U7 and the interface circuitry remain upstream of this diode. This arrangement allows the interface to source the external target but blocks positive supply back-feed through J18 pin 5. Confirm the diode's physical orientation and thermal performance during layout/assembly review.

   **Do not treat 350–400 mA as a validated output-current rating.** The SS14's 1 A average forward-current rating is a component limit under specified thermal conditions, not a board-level current guarantee. The usable output current is constrained by the USB-to-TTL adapter, host port, upstream wiring, JP3/J19 selector, PCB copper, connector and diode dissipation. Establish a measured and documented current budget before connecting a load. The diode drop is accepted: pin 5 is a nominal JP3-selected supply, not a regulated 3.3 V/5 V output.

   This diode isolates only the positive supply conductor. Review signal-pin paths for phantom powering when either board is unpowered. The 400 mA external load must be included in the total USB current budget alongside the interface's own consumption.

12. **[Intentional alternative assembly options — mutual exclusion required] Selectable or fixed target supply (JP3/J19)**

   JP3 is a three-pad solder jumper and J19 is a three-pin header. Both connect the same three nets: pin/pad 1 = +5V, 2 = +Ve, and 3 = +3V3. This is intentional: the board can be assembled in either of two configurations, depending on its role.

   - **Development-box configuration (J19):** fit the 1x3 header and use a removable shunt to select either 3.3 V or 5 V. Leave JP3 open. This allows the target supply to be changed without soldering.
   - **Fixed-voltage configuration (JP3):** select either 3.3 V or 5 V by bridging the appropriate JP3 pads. Leave J19 unpopulated (or ensure no shunt is fitted). This provides a fixed supply selection for a dedicated build.

   The two methods are alternatives, not independent selectors. Never bridge JP3 and fit a J19 shunt at the same time: mismatched selections would directly short +5V to +3V3. If neither selector is closed, +Ve is not selected and U7/J18's switched output will be unpowered. Record the chosen voltage and assembly option in the build documentation. The schematic annotation "1–2 = 5 V (default)" must not be interpreted as a universal default; the actual selection depends on the assembly option.

13. **[High priority — power-source and current-budget verification] External supply, USB back-feed and connector rails**

   J16 ("Voltage in") is a three-pin connector carrying +5V, +Ve and +3V3; it has no ground pin. J10/J12 expose the USB-adapter supply rails, and J19/JP3 select +Ve from the +5V or +3V3 rail. This is not, by itself, an isolated external power input. Document exactly how an external supply is connected, where its return is connected, and which rails it is permitted to drive. Do not allow an external supply to parallel or back-feed the USB-to-TTL adapter or host USB port. Confirm whether the adapter's 3.3 V output is capable of powering U7 and any connected target load; do not infer current capability from the nominal rail voltage.

   J13 pin 1 is connected directly to +5V, whereas J18 pin 5 is +Ve after D14. These are different supply arrangements and must be labelled/documented as such. Treat J13 pin 1 as a supply output only; an externally powered device must not drive it. D14 protects only the positive supply path through J18 pin 5. It does not isolate UPDI, UART or RS-485 signal pins from phantom powering when one side is unpowered. UART0 TX/RX on J18 are direct signal connections, so confirm power sequencing and target input limits. Add suitable protection or operating restrictions if hot-plugging with either side unpowered is required.

   The previous 350–400 mA output figure is not validated and must not be used as a design rating until the adapter, USB source, traces, connector, diode temperature rise and load have been assessed together.

### UPDI interface assessment

The passive UART-to-UPDI arrangement using the Schottky diode and series resistors is a sensible way to combine transmit and receive paths for a single-wire, half-duplex UPDI connection. The diode arrangement allows the transmit path to pull the UPDI line low while preventing the adapter's TX-high state from directly driving the line high; the receive path senses the target line through its series resistance.

This assessment assumes the diode orientation and resistor connections match the current schematic. The series resistance does not provide general-purpose voltage translation, so the target and adapter logic levels still need to be compatible.

### Pre-release verification checklist

- [x] Replace MAX3072E with ST4E1240 in the schematic; update the PCB footprint value to ST4E1240.
- [x] Cross-check U7 symbol pin mapping and PCB pad-to-net mapping against the ST4E1240 datasheet (RO/RE/DE/D/GND/A/B/VCC = pins 1–8).
- [ ] Record exact ST4E1240DT manufacturer part number in KiCad BOM fields and complete final SO-8 footprint/DRC review.
- [x] Connect U7 VCC to the JP3-selected +VSW rail in the schematic so it can match the target MCU supply.
- [x] Add/confirm C20, 100 nF, between U7 VCC and GND in the schematic.
- [ ] Visually verify C20 placement and the supply/ground return loop on the PCB; no layout DRC/inspection has yet been run.
- [ ] Confirm current RS Components stock and longer-term supply before production; Farnell is the only routine alternative supplier.
- [x] Add R21 pull-down to RTS0 in the schematic for a receive-safe hardware default.
- [ ] Confirm RTS0 polarity in host software and verify the PCB implementation.
- [x] Configure JP4 as a normally bridged 120 Ω termination link in the schematic.
- [x] Add JP4 to the PCB and verify its connection in the PCB source: JP4 and R17 form the 120 Ω path between A and B.
- [x] Verify JP3 PCB pads and +Ve routing to U7 and D14.
- [ ] For each build, choose and document one JP3/J19 assembly option: J19 header plus removable shunt for a reconfigurable development box (JP3 open), or JP3 solder bridge for a fixed-voltage build (J19 unpopulated/no shunt). Never populate/close both selector methods; record whether 3.3 V or 5 V is selected.
- [ ] Confirm the 120 Ω termination is enabled only when this board is at a physical bus end.
- [ ] Check RS-485 waveform and communications with the intended cable and baud rate; the UPDI-interface baud rate must be no higher than the buoy's configured rate.
- [ ] Keep the intended-use limitation explicit: engineer-operated bench-top diagnostic tool, temporary connections only; no external A/B TVS is required for this stated use case. Reassess protection if the use changes to permanent installation or long/external cabling.
- [ ] Document the J16 external-supply arrangement, common ground/return, and all allowed USB/external power-source combinations; check for back-feeding. Clarify that J13 pin 1 is direct +5V, whereas J18 pin 5 is diode-isolated +Ve.
- [ ] Confirm adapter UART logic levels against the target voltage and MCU input limits.
- [ ] Label J1 as an extended, non-standard UPDI header.
- [ ] Document UART0/UART1 resource sharing and the lack of high-voltage UPDI activation.
- [ ] Replace the generic J18 footprint with a footprint verified against the Amphenol 54602-908LF drawing (RS 182-3029). The existing footprint includes unconnected shield pads; the selected Amphenol part is specified without grounding tabs. Check locating pegs, contact numbering, body outline, tab-down orientation and board-edge position. Add Manufacturer/MPN/RS fields and regenerate the interactive BOM. Retain the agreed pinout and "ENGINEERING — NOT ETHERNET" marking.
- [x] Add D14, Vishay SS14-E3/61T (RS 638-7915), in series from +Ve to J18 pin 5; PCB pad 2 is +Ve/anode and pad 1 is +VSW_OUT/cathode. Confirm physical diode orientation at assembly.
- [ ] Establish a measured board-level current rating; the previous 350–400 mA figure is not validated by the diode's 1 A rating. Verify diode drop/dissipation, USB adapter current budget, connector and copper limits, and signal-pin phantom-power paths.
- [ ] Perform powered bench tests with the intended short bench cable and connected equipment. Do not treat the board as suitable for long-term connection to an installation or field wiring.

### References

- [STMicroelectronics ST4E1240 datasheet](https://www.st.com/resource/en/datasheet/st4e1240.pdf) — selected common transceiver; confirm the exact DT SO-8 ordering code.
- [RS Components — ST4E1240DT, stock number 152-175](https://uk.rs-online.com/web/p/line-interface-ics/0152175)
- [Analog Devices MAX3072E product information and datasheet](https://www.analog.com/en/products/max3072e.html) — original device reviewed; not suitable for the +5 V connection shown.
- [Microchip AN2519 — UPDI](https://ww1.microchip.com/downloads/en/Appnotes/AN2519-Getting-Started-with-Atmel-START-and-UPDI-DS00002519.pdf)
- [Microchip AVR UPDI documentation](https://onlinedocs.microchip.com/)

