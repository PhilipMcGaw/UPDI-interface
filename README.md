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

The board does not need a wholesale redesign. The original RS-485 transceiver's supply incompatibility has been addressed at the component-selection level: ST4E1240DT is the preferred dual-supply candidate. The schematic and PCB have not yet been updated to implement or verify that change, so the hardware action remains open.

### Findings and actions

1. **[Resolved in principle — component selection; schematic action outstanding] Replace MAX3072E with ST4E1240DT**

   The MAX3072E is a 3.3 V RS-485 transceiver; its specified operating supply is 3.3 V ±10 %. The current design connects its VCC pin to +5 V, which is outside its operating specification. Do not power the MAX3072E from +5 V.

   The preferred replacement is the **STMicroelectronics ST4E1240DT** (SO-8), RS Components stock number **152-175**. It operates from 3.0 V to 5.5 V, allowing the same part to be used in both 3.3 V and 5 V designs. It is a half-duplex transceiver rated up to 40 Mbit/s, supports up to 100 nodes, and specifies ±12 kV IEC 61000-4-2 contact-discharge protection on the bus pins, plus fail-safe receiver, thermal shutdown and hot-swap features. See the [RS Components listing](https://uk.rs-online.com/web/p/line-interface-ics/0152175) and [STMicroelectronics datasheet](https://www.st.com/resource/en/datasheet/st4e1240.pdf).

   The MCU and RS-485 transceiver will be powered from the same supply rail. Therefore, select the transceiver supply to match the MCU supply: 3.3 V for a 3.3 V MCU, or 5 V for a 5 V MCU. This keeps the receiver output (RO) in the MCU's logic-voltage domain; no separate RO level-shifting arrangement is required on that basis.

   The exact **ST4E1240DT SO-8** order code is rated **−40 °C to +85 °C**; the +125 °C rating belongs to the DFN8 ST4E1240IQT variant. RS currently displays +125 °C in one product attribute, so use the manufacturer's ordering table as authoritative.

   The ST4E1240DT is the preferred cross-project candidate for the UPDI interface and Buoy common PCB, but it is not yet an approved drop-in replacement. Before changing U7, compare its pinout and enable truth table with the existing schematic, verify the KiCad symbol, SO-8 footprint and PCB pad mapping, and confirm RTS0 default state and polarity. Retain/confirm local 100 nF decoupling directly between VCC and GND. Continue to review bus termination, biasing, connector protection and cable EMC independently.

   The **TI SN65HVD485EDR** (SOIC-8, RS stock no. 814-3830) remains a possible 5 V-only alternative, but is not the preferred cross-project choice because it does not support a 3.3 V supply.

2. **[Recommended] RS-485 direction-control default**

   U7's active-low receiver enable (RE) and driver enable (DE) are both controlled by RTS0. This gives the intended half-duplex behaviour if the adapter/software polarity is as expected: RTS0 low selects receive; RTS0 high selects transmit.

   Add a pull-down (for example, 10 kΩ) to RTS0 so the transceiver defaults to receive with its driver disabled while the adapter is disconnected, resetting, or not actively driving the control line. Confirm RTS polarity in the host software.

3. **[Configuration] RS-485 termination**

   R17 provides a fixed 120 Ω termination across A and B. This is appropriate when this board is at a physical end of the RS-485 trunk. If the board may be connected mid-bus, make the termination selectable or leave it unpopulated. A bus should normally have termination only at its two physical ends. The intended use is a short, temporary bench connection, so document the expected cable arrangement and fit/use the termination only when this board is at a bus end.

4. **[Recommended] Local U7 decoupling**

   Add or confirm a **100 nF ceramic bypass capacitor** directly between U7 VCC and GND, placed close to the transceiver supply pins with the shortest practical connections. This is local supply decoupling and should be present regardless of whether the transceiver is powered from 3.3 V or 5 V.

5. **[Scope clarification] RS-485 port protection and intended use**

   This board is an engineer-operated, bench-top diagnostic tool intended for temporary connections. It is not intended to be connected long-term to installed systems, building wiring, or permanent field infrastructure. On that basis, external A/B TVS protection is not a requirement for the stated use case and should not be added solely to meet an installation-level protection expectation.

   The ST4E1240DT's integrated bus-pin protection remains a device feature, but it does not make the port suitable for permanent installation or remove the need for sensible bench handling. If the product's intended use changes to long cables, permanent installation, or connection to externally routed wiring, reassess ESD, surge, common-mode and transient protection at the connector.

   R18 and R19 provide symmetrical 10 Ω series resistance in the A and B lines. Retain them provisionally and validate signal quality at the intended baud rate with the actual bench cable and connected equipment. Set the baud rate according to the transducer protocol, cable length, topology, and measured signal integrity.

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

### UPDI interface assessment

The passive UART-to-UPDI arrangement using the Schottky diode and series resistors is a sensible way to combine transmit and receive paths for a single-wire, half-duplex UPDI connection. The diode arrangement allows the transmit path to pull the UPDI line low while preventing the adapter's TX-high state from directly driving the line high; the receive path senses the target line through its series resistance.

This assessment assumes the diode orientation and resistor connections match the current schematic. The series resistance does not provide general-purpose voltage translation, so the target and adapter logic levels still need to be compatible.

### Pre-release verification checklist

- [ ] Replace the MAX3072E with the ST4E1240DT, subject to completion of the checks below.
- [ ] Verify U7 symbol pin mapping, SO-8 footprint, package suffix, and PCB pad mapping against the ST4E1240DT datasheet.
- [ ] Confirm the transceiver is powered from the same supply rail as the MCU (3.3 V or 5 V, as applicable).
- [ ] Add/confirm a local 100 nF ceramic bypass capacitor directly between U7 VCC and GND, close to U7.
- [ ] Confirm current RS Components stock and longer-term supply before production.
- [ ] Confirm RTS0 polarity and receive-safe default state.
- [ ] Confirm whether the fixed 120 Ω termination is appropriate for the intended temporary bench topology; use it only when the board is at a bus end.
- [ ] Check RS-485 waveform and communications with the intended cable and baud rate.
- [ ] Keep the intended-use limitation explicit: engineer-operated bench-top diagnostic tool, temporary connections only; no external A/B TVS is required for this stated use case. Reassess protection if the use changes to permanent installation or long/external cabling.
- [ ] Document allowed USB and external power-source combinations; check for back-feeding.
- [ ] Confirm adapter UART logic levels against the target voltage and MCU input limits.
- [ ] Label J1 as an extended, non-standard UPDI header.
- [ ] Document UART0/UART1 resource sharing and the lack of high-voltage UPDI activation.
- [ ] Perform powered bench tests with the intended short bench cable and connected equipment. Do not treat the board as suitable for long-term connection to an installation or field wiring.

### References

- [STMicroelectronics ST4E1240 datasheet](https://www.st.com/resource/en/datasheet/st4e1240.pdf) — preferred replacement candidate.
- [RS Components — ST4E1240DT, stock number 152-175](https://uk.rs-online.com/web/p/line-interface-ics/0152175)
- [Texas Instruments SN65HVD485E product information and datasheet](https://www.ti.com/product/SN65HVD485E) — alternative 5 V-only device.
- [RS Components — SN65HVD485EDR, stock number 814-3830](https://uk.rs-online.com/web/p/line-interface-ics/0389170)
- [Analog Devices MAX3072E product information and datasheet](https://www.analog.com/en/products/max3072e.html) — original device reviewed; not suitable for the +5 V connection shown.
- [Microchip AN2519 — UPDI](https://ww1.microchip.com/downloads/en/Appnotes/AN2519-Getting-Started-with-Atmel-START-and-UPDI-DS00002519.pdf)
- [Microchip AVR UPDI documentation](https://onlinedocs.microchip.com/)

