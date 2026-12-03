# PE-04 | PCB Layout (V2)

**KiCad 10 · Two-layer PCB · Revision V2, 22 November 2026**

We laid out the board in KiCad so we could put the power supply, microphone circuit, ESP32-S3 and three LEDs on one two-layer PCB.

## 3D board views

![V2 angled PCB 3D render](../images/pcb/v2-pcb-3d-angle.png)

*Angled view of the V2 PCB in KiCad's 3D Viewer.*

![V2 top PCB 3D render](../images/pcb/v2-pcb-3d-top.png)

*Top view showing USB-C, microphone, analog stages, ESP32-S3, test points, BOOT/RESET and the three LEDs. *

## Routed PCB view

![V2 KiCad copper layout](../images/pcb/v2-pcb-layout.png)

The screenshot shows the front copper routing, backside copper zone, footprint placement and antenna keep-out. The USB-C and buck regulator are at the power-input side, the microphone and analog circuit are grouped together, and the ESP32-S3 and indicators are on the right.

| Board detail | V2 file |
| --- | --- |
| Size | 74.3 × 57.5 mm |
| Thickness | 1.6 mm |
| Copper | F.Cu and B.Cu |
| Ground | B.Cu GND zone |
| Component positions | 57 electronic footprints |
| Mounting | Four M2 holes (H1–H4) |
| Test access | TP1, TP2 and TP3 |

For exact dimensions, nets and layer details, open the KiCad PCB file below.

## Open the design

- [Editable PCB](../hardware/current/PE04_Chime_Detector.kicad_pcb)
- [KiCad project](../hardware/current/PE04_Chime_Detector.kicad_pro)
- [Schematic](../hardware/current/PE04_Chime_Detector.kicad_sch)
- [Schematic PDF](../exports/PE04_V2_schematic.pdf)
- [Project-local symbols, footprints and 3D models](../hardware/current/libraries/)
- [Assembly BOM](../procurement/PE04_V2_Assembly_BOM.csv)

## Before we assemble the board

We still need to record the ERC and DRC results. We’ll check clearances, unconnected pads and track ends, the ESP32 antenna keep-out, and the routing around the buck regulator and analog circuit.

We'll add those results to the [assembly and bench-testing log](assembly-and-testing.md) when the board has been built.
