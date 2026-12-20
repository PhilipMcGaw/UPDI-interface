# UPDI-interface

[![License: CC BY-NC-SA](https://img.shields.io/badge/License-CC_BY--NC--SA-purple.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Hardware: CERN-OHL-S](https://img.shields.io/badge/License-CERN--OHL--S--2.0-purple)](https://gitlab.com/ohwr/project/cernohl/-/wikis/uploads/819d71bea3458f71fba6cf4fb0f2de6b/cern_ohl_s_v2.txt)

This is a KiCad PCB that breaks out a common USB‑to‑TTL serial adapter (often sold as a “USB to TTL Serial Communication Conversion Module”) into UPDI, UART, and RS‑485 interfaces. The board is meant to sit between your USB adapter and targets such I am using it with my ROV project.

## UART TX/RX swapping (poka‑yoke)

Getting UART TX and RX the wrong way round is easy at design time and painful to fix once the board is built. I have implemented a [poka‑yoke](https://en.wikipedia.org/wiki/Poka-yoke) crossover: two solder bridges  let you route either straight‑through or swapped connections by changing which pads are bridged—no trace cuts or bodge wires. How it works and how to use it in other projects: [UART TX/RX swapping made simple](https://philipmcgaw.com/uart-tx-rx-swapping-made-simple/).

## License

 * Hardware design files in this repository are licensed under the **[CERN Open Hardware Licence v2 — Strongly Reciprocal (CERN-OHL-S-2.0)](https://gitlab.com/ohwr/project/cernohl/-/wikis/uploads/819d71bea3458f71fba6cf4fb0f2de6b/cern_ohl_s_v2.txt)**, an open source hardware license recommended by the [Open Source Hardware Association (OSHWA)](https://oshwa.org/).
 * Software files in this repository are licensed under the **[Creatice Commons - Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/)**

- **Copyright:** [Philip McGaw](https://philipmcgaw.com/)

You may use, study, modify, and redistribute the sorcecode, schematic and PCB layout under those terms. **Derivative designs must be released under the same license(s).** If you share the design or boards built from it, include a link to the licenses.

## Related links

- [SquashedFly](https://squashedfly.eu/)
- [UART TX/RX swapping made simple](https://philipmcgaw.com/uart-tx-rx-swapping-made-simple/) — poka‑yoke UART symbol and footprints used on this board
- [KiCad](https://www.kicad.org/) — PCB design software

## Design review — 13 December 2026

This review records an engineering review of the current KiCad schematic and PCB layout. It is a design review, not a claim that the assembled board has been electrically tested. Confirm the points below against the final schematic, component datasheets, and the intended USB-to-UART adapter before manufacture.

### Overall assessment

The overall concept is sound: a common USB-to-TTL serial adapter is broken out to UPDI, two UART interfaces, and an RS-485 interface. The solder-selectable TX/RX crossover is a useful poka-yoke feature. The UPDI single-wire interface and shared UART resources are reasonable for a compact development/programming board.

The board does not need a wholesale redesign. The critical issue is the original RS-485 transceiver's supply incompatibility; the review now identifies a 5 V replacement candidate, subject to schematic/PCB verification and confirmation of RS availability.

### Findings and actions

1. **[Critical — component selection] Replace MAX3072E with a 5 V-compatible transceiver**

   The MAX3072E is a 3.3 V RS-485 transceiver; its specified operating supply is 3.3 V ±10 %. The current design connects its VCC pin to +5 V, which is outside its operating specification. Do not power the MAX3072E from +5 V.

   To consolidate component purchasing through RS Components, the preferred candidate is the **Texas Instruments SN65HVD485EDR** (SOIC-8). It operates from 4.5 V to 5.5 V and has the conventional half-duplex RS-485 pin arrangement (R, /RE, DE, D, GND, A, B, VCC), making it a potential direct functional replacement for U7. Check the exact KiCad symbol pin mapping, footprint, package suffix, and PCB pad mapping before substitution.

   Key differences and considerations:
   - 5 V supply operation is compatible with the board's +5 V rail.
   - Maximum data rate is 10 Mbit/s; this is more than required for a low-rate transducer network, but is not a problem in itself.
   - Receiver input loading is 1/2 unit load, supporting up to 64 standard unit loads. The intended network of up to eight transducers is within this limit, subject to the actual node loading and topology.
   - Its ±15 kV ESD figure is human-body-model (HBM) protection, not IEC 61000-4-2 contact-discharge protection or proof of cable-surge immunity.
   - RS Components listing identified during this review: stock number **814-3830**. The listing indicated limited/last RS stock at the time checked; confirm current availability and lifecycle before committing to production. Supplier consolidation is a preference, not evidence of long-term supply assurance.

   After substitution, provide a local 100 nF bypass capacitor directly between U7 VCC and GND, close to the device. Confirm the USB-UART adapter's logic levels are compatible with the transceiver's DI and RO pins.


   **Cross-project alternative — STMicroelectronics ST4E1240DT (RS Stock No. 152-175):** This is now the preferred candidate to evaluate for common use across the UPDI interface and the Buoy common PCB. RS lists it in SO-8, supplied as a tape of five, with a 3.0–5.5 V supply range; see the [RS Components listing](https://uk.rs-online.com/web/p/line-interface-ics/0152175) and [STMicroelectronics datasheet](https://www.st.com/resource/en/datasheet/st4e1240.pdf). It is a half-duplex device rated up to 40 Mbit/s, supports up to 100 nodes, and specifies ±12 kV IEC 61000-4-2 contact-discharge protection on the bus pins, plus fail-safe receiver, thermal shutdown and hot-swap features. This provides genuine 3.3 V / 5 V supply flexibility, unlike the SN65HVD485E, which is a 5 V-only part.

   The exact **ST4E1240DT SO-8** order code is rated **−40 °C to +85 °C**; the +125 °C rating belongs to the DFN8 ST4E1240IQT variant. RS currently displays +125 °C in one product attribute, so use the manufacturer's ordering table as authoritative. The buoy's −10 °C to +50 °C development target is within the SO-8 rating.

   Do not treat this as an approved drop-in replacement yet. Before changing U7, compare the ST4E1240DT pinout and enable truth table with the existing schematic, verify the symbol/footprint/pad mapping, confirm the RTS0 default and polarity, and check the USB-UART adapter's TX and RX voltage limits. If the transceiver is powered from +5 V, its RO output is in the 5 V logic domain; a 3.3 V-only adapter input must not be exposed to that level. Powering it from +3V3 is an option only if the board's supply-selection and interface arrangement permit it. Retain the existing local 100 nF decoupling and independently review bus termination, biasing, connector protection and cable EMC.

2. **[Recommended] RS-485 direction-control default**

   U7's active-low receiver enable (RE) and driver enable (DE) are both controlled by RTS0. This gives the intended half-duplex behaviour if the adapter/software polarity is as expected: RTS0 low selects receive; RTS0 high selects transmit.

   Add a pull-down (for example, 10 kΩ) to RTS0 so the transceiver defaults to receive with its driver disabled while the adapter is disconnected, resetting, or not actively driving the control line. Confirm RTS polarity in the host software.

3. **[Configuration] RS-485 termination**

   R17 provides a fixed 120 Ω termination across A and B. This is appropriate when this board is at a physical end of the RS-485 trunk. If the board may be connected mid-bus, make the termination selectable or leave it unpopulated. A bus should normally have termination only at its two physical ends.

4. **[Review in testing] RS-485 series resistors and protection**

   R18 and R19 provide symmetrical 10 Ω series resistance in the A and B lines. This is a plausible damping/protection measure, but validate signal quality at the intended baud rate and with the actual cable.

   There is no external TVS protection shown on the A/B connector. The SN65HVD485E's stated ±15 kV human-body-model (HBM) ESD rating is an IC-level rating; it is not equivalent to IEC cable-port ESD or surge protection. For a cable leaving the enclosure or running through a noisy ROV installation, assess suitable bus-side TVS protection and connector/cable protection.

   The SN65HVD485E supports up to 10 Mbit/s. The intended transducer network is expected to operate much more slowly; set the actual baud rate according to the transducer protocol, cable length, topology, and measured signal integrity. The higher headline data rate does not remove the need for correct termination, biasing, and layout.

5. **[Important] UART voltage levels are not selected by JP3**

   JP3 selects the target +Ve supply from +5 V or +3V3. It does not level-shift the UART TX/RX signals. The adapter's actual UART I/O voltage must be compatible with the target device.

   In particular, check the voltage presented to RX1 by the target UPDI line. The 470 Ω series resistor is not a logic-level translator and must not be treated as over-voltage protection. Confirm the target pin's input limits and the adapter's I/O levels for both 3.3 V and 5 V target configurations.

6. **[Important] External supply and USB-adapter power interaction**

   J16 exposes the +5 V, +Ve, and +3V3 rails, while the adapter headers also expose adapter supply rails. Applying an external supply at J16 while the USB-TTL adapter is also powering those rails could parallel supplies or back-feed the adapter.

   Define and document the permitted power-source arrangements. Ensure that external and USB-derived supplies cannot unintentionally drive one another; use explicit source selection or suitable power isolation/ORing if simultaneous connection is possible. Also define the available current and protection for the +5 V rail brought out at the RS-485 connector.

7. **[Documentation] UPDI connector pinout**

   J1 uses the familiar six-pin UPDI header positions for UPDI, target VCC, and GND, but pins 3, 4, and 5 are repurposed for the feedback LED and UART0 signals. The standard Microchip six-pin UPDI header defines pins 3, 4, and 5 as no-connect.

   This is a valid custom extension, but label it clearly as a non-standard/extended UPDI header. Check that any programmer cable or connected hardware leaves those additional pins undriven and will not conflict with the UART/LED circuitry.

8. **[Known design limitation — not required for intended use] No high-voltage UPDI activation**

   This board implements normal UPDI signalling only. It does not generate the high-voltage activation pulse required by some AVR UPDI devices/configurations to recover the interface after the UPDI pin has been repurposed or the relevant fuse configuration has disabled normal UPDI entry.

   This is a deliberate, known limitation of the design, not an outstanding fault. It is not required for the intended use case: programming the target devices in their normal UPDI configuration, including the planned ATtiny1614 application. If a target ever requires high-voltage UPDI activation for recovery, this board cannot perform that operation; use a suitable high-voltage-capable programmer or recovery arrangement.

   Keep this limitation visible in the project documentation so that users do not assume the interface provides full UPDI recovery capability.

9. **[Usage note] Shared UART resources**

   UART0 is shared between the external UART0 connector, the RS-485 transceiver, and the J1 crossover path. UART1 is shared between the external UART1 connector and the UPDI interface. These are alternative uses of the same serial resources, not independent interfaces that can all operate concurrently. Make this explicit in the connector/use documentation.

### UPDI interface assessment

The passive UART-to-UPDI arrangement using the Schottky diode and series resistors is a sensible way to combine transmit and receive paths for a single-wire, half-duplex UPDI connection. The diode arrangement allows the transmit path to pull the UPDI line low while preventing the adapter's TX-high state from directly driving the line high; the receive path senses the target line through its series resistance.

This assessment assumes the diode orientation and resistor connections match the current schematic. The series resistance does not provide general-purpose voltage translation, so the target and adapter logic levels still need to be compatible.

### Pre-release verification checklist

- [ ] Replace the MAX3072E with the SN65HVD485EDR, or select another correctly specified 5 V-compatible transceiver.
- [ ] Verify U7 symbol pin mapping, SOIC-8 footprint, package suffix, and PCB pad mapping against the SN65HVD485E datasheet.
- [ ] Add/confirm local 100 nF decoupling between U7 VCC and GND.
- [ ] Confirm current RS Components stock and longer-term supply before production.
- [ ] Confirm RTS0 polarity and receive-safe default state.
- [ ] Decide whether the 120 Ω termination should be selectable.
- [ ] Check RS-485 waveform and communications with the intended cable and baud rate.
- [ ] Decide whether external A/B TVS protection is required for the installation.
- [ ] Document allowed USB and external power-source combinations; check for back-feeding.
- [ ] Confirm adapter UART logic levels against the target voltage and MCU input limits.
- [ ] Label J1 as an extended, non-standard UPDI header.
- [ ] Document UART0/UART1 resource sharing and the lack of high-voltage UPDI activation.
- [ ] Perform powered bench tests before connecting the board to the ROV or other field wiring.

### References

- [Texas Instruments SN65HVD485E product information and datasheet](https://www.ti.com/product/SN65HVD485E)
- [RS Components — SN65HVD485EDR, stock number 814-3830](https://uk.rs-online.com/web/p/line-interface-ics/0389170)
- [Analog Devices MAX3072E product information and datasheet](https://www.analog.com/en/products/max3072e.html) — original device reviewed; not suitable for the +5 V connection shown.
- [Microchip AN2519 — UPDI](https://ww1.microchip.com/downloads/en/Appnotes/AN2519-Getting-Started-with-Atmel-START-and-UPDI-DS00002519.pdf)
- [Microchip AVR UPDI documentation](https://onlinedocs.microchip.com/)

