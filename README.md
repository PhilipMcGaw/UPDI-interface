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

## Design review — 13 December 2026 (updated 20 December 2026)

This review records an engineering review of the current KiCad schematic and PCB layout. It is a design review, not a claim that the assembled board has been electrically tested. Confirm the points below against the final schematic, component datasheets, and the intended USB-to-UART adapter before manufacture.

### Overall assessment

The overall concept is sound: a common USB-to-TTL serial adapter is broken out to UPDI, two UART interfaces, and an RS-485 interface. The solder-selectable TX/RX crossover is a useful poka-yoke feature. The UPDI single-wire interface and shared UART resources are reasonable for a compact development/programming board.

The board does not need a wholesale redesign. The RS-485 transceiver has been changed in the schematic to the STMicroelectronics ST4E1240 device, and the PCB footprint value has also been updated. The schematic now uses the JP3-selected +VSW rail for U7, includes local 100 nF decoupling, provides an RTS0 pull-down for a receive-safe default, and shows a normally bridged 120 Ω termination link. The PCB layout has not yet been updated to implement the revised JP3 supply arrangement or add JP4, and electrical/visual validation remains outstanding.

### Findings and actions

1. **[Schematic updated — PCB and verification outstanding] Replace MAX3072E with ST4E1240DT**

   The MAX3072E is a 3.3 V RS-485 transceiver; its specified operating supply is 3.3 V ±10 %. The current design connects its VCC pin to +5 V, which is outside its operating specification. Do not power the MAX3072E from +5 V.

   The selected replacement is the **STMicroelectronics ST4E1240DT** (SO-8), RS Components stock number **152-175**. It operates from 3.0 V to 5.5 V, allowing the same part to be used in both 3.3 V and 5 V designs. It is a half-duplex transceiver rated up to 40 Mbit/s, supports up to 100 nodes, and specifies ±12 kV IEC 61000-4-2 contact-discharge protection on the bus pins, plus fail-safe receiver, thermal shutdown and hot-swap features. See the [RS Components listing](https://uk.rs-online.com/web/p/line-interface-ics/0152175) and [STMicroelectronics datasheet](https://www.st.com/resource/en/datasheet/st4e1240.pdf).

   The schematic now connects U7 VCC to the JP3-selected +VSW rail. Select JP3 to match the target MCU supply: 3.3 V for a 3.3 V MCU, or 5 V for a 5 V MCU. This keeps the receiver output (RO) in the MCU's logic-voltage domain; no separate RO level-shifting arrangement is required on that basis.

   The exact **ST4E1240DT SO-8** order code is rated **−40 °C to +85 °C**; the +125 °C rating belongs to the DFN8 ST4E1240IQT variant. RS currently displays +125 °C in one product attribute, so use the manufacturer's ordering table as authoritative.

   The ST4E1240DT is now the selected common transceiver for this interface and the Buoy common PCB. The schematic symbol has been changed to ST4E1240 and U7 VCC follows +VSW. The PCB footprint value is also ST4E1240, but the PCB still needs review and update. The symbol/footprint pin mapping, exact package suffix, and PCB pad-to-net mapping must be checked against the datasheet before manufacture. Local 100 nF decoupling is present in the schematic. Continue to review bus termination, biasing, connector protection and cable EMC independently.

   Supplier policy for this project is RS Components first, Farnell second. Do not introduce a third supplier without a compelling, explicitly justified reason.

2. **[Schematic updated — host polarity verification outstanding] RS-485 direction-control default**

   U7's active-low receiver enable (RE) and driver enable (DE) are both controlled by RTS0. This gives the intended half-duplex behaviour if the adapter/software polarity is as expected: RTS0 low selects receive; RTS0 high selects transmit.

   A 10 kΩ pull-down (R21) has been added to RTS0 in the schematic. This makes the intended hardware default receive, with the driver disabled, while the adapter is disconnected, resetting, or not actively driving the control line. Confirm RTS polarity in the host software and verify the physical PCB implementation.

3. **[Schematic updated — PCB implementation outstanding] RS-485 termination**

   R17 provides 120 Ω termination across A and B. JP4 is now shown in the schematic as a normally bridged solder jumper; cut the bridge to disconnect termination when the board is not at a physical end of the RS-485 trunk. A bus should normally have termination only at its two physical ends. The PCB has not yet been updated to add/verify JP4, so this action is not complete at board-layout level. The intended use is a short, temporary bench connection.

4. **[Schematic updated — placement verification outstanding] Local U7 decoupling**

   A **100 nF ceramic bypass capacitor (C20)** is present between U7 VCC and GND in the schematic. Confirm its PCB placement is close to the transceiver supply pins with short connections. This is local supply decoupling and should be present regardless of whether the transceiver is powered from 3.3 V or 5 V.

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


11. **[Agreed design change — schematic and PCB implementation outstanding] RJ45 engineering connector and isolated target supply**

   Add an 8P8C connector as a proprietary engineering cable interface only. It is **not Ethernet**: do not fit Ethernet magnetics, enable PoE, or connect it to network equipment. Mark the connector and nearby silkscreen clearly as **ENGINEERING — NOT ETHERNET**. Use a straight-through cable.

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

   Fit a **Vishay SS14-E3/61T** series Schottky diode, SMA package, RS Components stock number **638-7915**. Connect its anode to JP3-selected **+VSW** and its cathode to RJ45 pin 5 (**+VSW_OUT**). U7 and the UPDI-interface's own circuitry remain connected directly to +VSW, upstream of this diode. This arrangement allows the interface to source the external target but blocks positive supply back-feed from the target through pin 5.

   The external supply output is intended for boards drawing up to approximately **350–400 mA**. The SS14's 1 A average forward-current rating provides current margin; confirm forward drop, diode dissipation, PCB copper/thermal conditions, and the actual USB adapter's available current during detailed design and bench testing. The diode drop is accepted: pin 5 is a nominal JP3-selected supply, not a regulated 3.3 V/5 V output.

   This diode isolates only the positive supply conductor. Review signal-pin paths for phantom powering when either board is unpowered. The 400 mA external load must be included in the total USB current budget alongside the interface's own consumption.

### UPDI interface assessment

The passive UART-to-UPDI arrangement using the Schottky diode and series resistors is a sensible way to combine transmit and receive paths for a single-wire, half-duplex UPDI connection. The diode arrangement allows the transmit path to pull the UPDI line low while preventing the adapter's TX-high state from directly driving the line high; the receive path senses the target line through its series resistance.

This assessment assumes the diode orientation and resistor connections match the current schematic. The series resistance does not provide general-purpose voltage translation, so the target and adapter logic levels still need to be compatible.

### Pre-release verification checklist

- [x] Replace MAX3072E with ST4E1240 in the schematic; update the PCB footprint value to ST4E1240.
- [ ] Verify U7 symbol pin mapping, SO-8 footprint, exact ST4E1240DT package suffix, and PCB pad-to-net mapping against the manufacturer datasheet.
- [x] Connect U7 VCC to the JP3-selected +VSW rail in the schematic so it can match the target MCU supply.
- [x] Add/confirm C20, 100 nF, between U7 VCC and GND in the schematic.
- [ ] Verify C20 placement and routing on the PCB.
- [ ] Confirm current RS Components stock and longer-term supply before production; Farnell is the only routine alternative supplier.
- [x] Add R21 pull-down to RTS0 in the schematic for a receive-safe hardware default.
- [ ] Confirm RTS0 polarity in host software and verify the PCB implementation.
- [x] Configure JP4 as a normally bridged 120 Ω termination link in the schematic.
- [ ] Add/update JP4 on the PCB and verify its connection to R17 and the A/B bus.
- [ ] Verify JP3 PCB pads, +5 V/+3V3 selection, and +VSW routing to U7 and the target supply.
- [ ] Confirm the 120 Ω termination is enabled only when this board is at a physical bus end.
- [ ] Check RS-485 waveform and communications with the intended cable and baud rate; the UPDI-interface baud rate must be no higher than the buoy's configured rate.
- [ ] Keep the intended-use limitation explicit: engineer-operated bench-top diagnostic tool, temporary connections only; no external A/B TVS is required for this stated use case. Reassess protection if the use changes to permanent installation or long/external cabling.
- [ ] Document allowed USB and external power-source combinations; check for back-feeding.
- [ ] Confirm adapter UART logic levels against the target voltage and MCU input limits.
- [ ] Label J1 as an extended, non-standard UPDI header.
- [ ] Document UART0/UART1 resource sharing and the lack of high-voltage UPDI activation.
- [ ] Update J18 to Amphenol 54602-908LF (RS 182-3029); verify the right-angle through-hole footprint and tab-down orientation against the manufacturer drawing, add the MPN to KiCad BOM fields, and regenerate the interactive BOM. Retain the agreed pinout and "ENGINEERING — NOT ETHERNET" marking.
- [ ] Add Vishay SS14-E3/61T (RS 638-7915) in series from JP3 +VSW to RJ45 pin 5, anode towards JP3 and cathode towards the connector; keep U7 powered upstream of the diode.
- [ ] Verify the 350–400 mA external-load case, diode drop/dissipation, USB adapter current budget, and signal-pin phantom-power paths.
- [ ] Perform powered bench tests with the intended short bench cable and connected equipment. Do not treat the board as suitable for long-term connection to an installation or field wiring.

### References

- [STMicroelectronics ST4E1240 datasheet](https://www.st.com/resource/en/datasheet/st4e1240.pdf) — selected common transceiver; confirm the exact DT SO-8 ordering code.
- [RS Components — ST4E1240DT, stock number 152-175](https://uk.rs-online.com/web/p/line-interface-ics/0152175)
- [Analog Devices MAX3072E product information and datasheet](https://www.analog.com/en/products/max3072e.html) — original device reviewed; not suitable for the +5 V connection shown.
- [Microchip AN2519 — UPDI](https://ww1.microchip.com/downloads/en/Appnotes/AN2519-Getting-Started-with-Atmel-START-and-UPDI-DS00002519.pdf)
- [Microchip AVR UPDI documentation](https://onlinedocs.microchip.com/)

