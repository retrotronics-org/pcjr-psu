# IBM PCjr replacement power supply (JRPSU)

A self-contained replacement power supply board for the IBM PCjr, designed by
Alan Hightower / Retrotronics. The design replaces both the original external
AC transformer and the internal linear-regulator board with a single
switch-mode supply that plugs into the PCjr's internal power supply slot.

![Assembled Rev. A PCjr power supply](docs/pcjrpsu.png)

*Rev. A assembled board. The historical silkscreen includes an incorrect
−12 V/5 A marking; see the electrical ratings and errata below.*

> [!WARNING]
> **Hazardous mains voltage is present on both faces of the PCB.**
> Disconnect the AC power cord before opening the computer or handling the
> board, even when the power switch is off. The Rev. A design has exposed
> mains connections and is not a touch-safe or safety-certified finished
> product. An appropriate protective enclosure and a qualified electrical
> safety review are necessary before putting the design into service.

## Background

The original PCjr power system uses an external transformer to supply
approximately 18 VAC, and an internal board to rectify and regulate it.
JRPSU eliminates the external transformer, reduces dissipation inside the
computer, and increases the available positive-rail power budget for
expanded systems.

## Hardware

The design uses a Mean Well IRM-60-12 encapsulated AC/DC module, which supplies
the main 12 V rail. A synchronous buck converter generates 5 V, and a small
charge-pump inverter provides the nominal −12 V auxiliary rail. The board
has an IEC C8 inlet, fuse, power switch, status LEDs, fan header, drive power
connector and hard-gold PCjr edge connector.

| Rail / stage | Part | Capability |
| --- | --- | --- |
| +12 V | U2, Mean Well IRM-60-12 | Module rating: 12 V, 5 A, 60 W |
| +5 V | U1, Diodes AP65550SP-13 | Converter IC rating: 5 A |
| Nominal −12 V | U3, Maxim ICL7662CBA+ | Low-current charge pump; load-dependent output voltage |

The positive-rail component ratings are not simultaneous output ratings.
All rails share the 60 W module budget, with additional losses and thermal
derating. The ICL7662 is **not a 5 A converter**; its permissible load must
be determined from the device characteristics and validated against actual
PCjr load requirements.

The module's AC input range does not establish the rating of the assembled
PCB. In particular, the original part listing describes a 120 V switch;
verify all mains-side component ratings, insulation and clearances. Do not
assume suitability for 230–240 V operation from the silkscreen.

### Negative rail

The IBM technical reference specifies −6 V, whereas the original IBM supply
boards examined by the designer produced approximately −12 V. Rev. A uses
the latter nominal voltage. The serial, cassette and audio circuitry should
be validated with the replacement supply, as the original project notes
that those interfaces had not been fully characterized.

## Measured power consumption

The original project page reports measurements on one PCjr fitted with a
jr-IDE and NetPi-IDE, at the wall outlet (monitor excluded):

| Condition | Original supply | JRPSU Rev. A |
| --- | ---: | ---: |
| Idle at DOS prompt | ~34 W | ~23 W |
| Switched off | ~4 W | 0 W (reported) |

These are historical observations on that configuration, not a guaranteed
efficiency or standby-power specification.

## Design files

| File | Description |
| --- | --- |
| [hardware/jrpsu_rev_a.sch](hardware/jrpsu_rev_a.sch) | EAGLE 7.7.0 schematic |
| [hardware/jrpsu_rev_a.brd](hardware/jrpsu_rev_a.brd) | Matching two-layer PCB layout |
| [docs/pcjrpsu.png](docs/pcjrpsu.png) | Original assembled-board photograph |
| [docs/bom-notes.md](docs/bom-notes.md) | Parts references and discrepancies requiring review |

Open the matching EAGLE schematic and board together. Their device, symbol,
and footprint definitions are embedded in the design files.

## Revision A errata

- The historical project documentation reports reversed R5/R6 silkscreen
  designators in the 5 V feedback network. The schematic identifies R5 as
  124 kΩ (upper leg) and R6 as 22.1 kΩ (lower leg); the assembly markings
  are not authoritative. Resolve the discrepancy before any assembly.
- The −12 V/5 A silkscreen is incorrect.
- The original project proposed adding ferrite beads for conducted-noise
  mitigation in a future revision.
- A touch-protection cover for the mains section was proposed; no cover
  design is supplied here.
- Several parts and ratings differ between the historical parts list and
  the CAD files. See [BOM notes](docs/bom-notes.md).

## Status

Rev. A was fabricated and assembled, and the project page reports operation
in a PCjr. Only Rev. A design sources are included here; no Rev. B,
manufacturing outputs, qualified safety enclosure or verified current
assembly BOM are included. The CAD is preserved as designed, not as a
validated contemporary manufacturing release.

## References

- [Retrotronics PCjr Power Supply project page](https://www.retrotronics.org/home-page/jrpsu/) — original background, measurements, photograph and errata.
- [Mean Well IRM-60 datasheet](https://www.meanwell.com/Upload/PDF/IRM-60/IRM-60-SPEC.PDF)
- [Diodes AP65550 datasheet](https://www.diodes.com/datasheet/download/AP65550.pdf)
- [ICL7662 voltage converter datasheet and product documentation](https://www.analog.com/en/products/icl7662.html)

Original design and photograph: Alan Hightower / Retrotronics.
