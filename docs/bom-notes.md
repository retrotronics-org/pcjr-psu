# Rev. A parts and BOM notes

This is a cross-reference of the CAD and the historical project-page parts
list, **not a purchasing or assembly-ready BOM**. The existing schematic,
PCB and assembled revision are preserved unchanged. In particular, any
mains-side parts, fuse selection and insulation must be independently
reviewed by a qualified person before assembly or operation.

## Major components

| Ref. | Function | Part identified in CAD / original project notes |
| --- | --- | --- |
| U2 | Encapsulated 12 V AC/DC converter | Mean Well IRM-60-12 |
| U1 | 5 V synchronous buck regulator | Diodes AP65550SP-13 |
| U3 | Inverting charge pump | Maxim ICL7662CBA+ |
| L1 | 3.3 µH inductor | Abracon ASPI-0630LR-3R3M-T15 |
| J1 | IEC C8 inlet | Qualtek 770W-X2/10 |
| SW1 | DPDT switch | TE RMD1R102M6QES |
| F1 | Fuse holder | Littelfuse 64900001039 |
| JP1 | Drive power connector | TE 641737-1 (historical list) |
| J2 | Three-pin fan connector | Molex 0022272031 (historical list) |
| B1 | PCjr power connector | PCB edge contacts |
| D1–D3 | Green status LEDs | Lite-On LTST-C193KGKT-5A (historical list) |

The AP65550 is an older device that Diodes lists in its inactive datasheet
archive. Verify availability and any replacement's electrical and footprint
compatibility; this repository does not qualify replacements.

## Items to reconcile

| Ref. | EAGLE schematic | Historical project-page BOM |
| --- | --- | --- |
| F1 | 600 mA fuse annotation, 0235.600HXP | 2 A fuse, 0235002.HXP |
| C1, C2, C6, C7 | 100 µF each | 47 µF each, Samsung CL32A476KOJNNNE |
| R1 | 330 Ω | 1 kΩ |
| R2 | 1 kΩ | 1 kΩ |
| R3 | 1 kΩ | 330 Ω |
| R5 / R6 | 124 kΩ / 22.1 kΩ | Same values; known swapped PCB silkscreen labels |
| SW1 | RMD1R102M6QES | Described as a 3 A, 120 V switch |

These discrepancies are recorded rather than resolved by guesswork. The
source schematic and board should be reviewed together with the as-built
hardware, manufacturer documentation and rated operating conditions.
The old silkscreen must not be used as a source for mains or output ratings.

## References

- [Original PCjr PSU project page](https://www.retrotronics.org/home-page/jrpsu/)
- [AP65550 manufacturer product archive](https://www.diodes.com/part/view/AP65550)
