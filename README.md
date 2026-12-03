# PE-04 | ESP32-S3 Offline Chime Detector

**Practical Electronics · Mechatronic Systems Engineering · Rhine-Waal University of Applied Sciences**

I’m Muhammad Ans. Ahmed Yehia and I are working on this project together for our Practical Electronics course. We wanted to see if a small board could recognise a household chime and light up an LED. We designed it to do the audio processing on the ESP32-S3 so it can work offline.

We started with recordings and worked on the microphone circuit in LTspice while developing the schematic and two-layer PCB in KiCad. So far, we’ve tested the microwave beep detection on recordings. Soldering the board and running the detector on the ESP32-S3 are still ahead of us.

![PE-04 V2 PCB, angled KiCad 3D view](images/pcb/v2-pcb-3d-angle.png)

*KiCad 3D view of the 22 November 2026 V2 design. We’ll add photos once we’ve assembled the board.*

## Project files

| | |
| --- | --- |
| **Complete schematic** | [View PDF](exports/PE04_V2_schematic.pdf) · [Editable KiCad schematic](hardware/current/PE04_Chime_Detector.kicad_sch) |
| **PCB design** | [Editable V2 PCB](hardware/current/PE04_Chime_Detector.kicad_pcb) · [PCB layout image](images/pcb/v2-pcb-layout.png) |
| **KiCad project** | [Project file, local footprints, symbols and 3D models](hardware/current/) |
| **Parts** | [V2 assembly BOM](procurement/PE04_V2_Assembly_BOM.csv) · [Supplier supplements](procurement/) |
| **Documentation** | [Circuit design](docs/hardware-architecture.md) · [PCB layout](docs/pcb-layout.md) · [LTspice](docs/ltspice-experiments.md) · [Sound analysis](docs/sound-analysis.md) |
| **Build log** | [Assembly and testing](docs/assembly-and-testing.md) |

## PCB design

| Parameter | V2 design |
| --- | --- |
| Microcontroller | ESP32-S3-WROOM-1 |
| Supply | USB-C 5 V; TLV62569 buck regulator to nominal 3.3 V |
| Audio input | AOM-5024P-HD-MB-R electret microphone |
| Analog front-end | AD8656ARZ preamplifier; TLV9062 fourth-order active low-pass |
| ADC / outputs | GPIO4 (ADC1_CH3); three independent LED channels |
| Board | 74.3 × 57.5 mm · 2 copper layers · 1.6 mm |
| Placement | 57 electronic components + four M2 mounting holes |

![V2 PCB layout in KiCad](images/pcb/v2-pcb-layout.png)

*The V2 layout showing the copper tracks, component placement, test points and ESP32 antenna keep-out.*

![PE-04 V2 PCB, top 3D view](images/pcb/v2-pcb-3d-top.png)

*KiCad top view. All of the files used for this render are included under `hardware/current/`.*

[PCB layout notes](docs/pcb-layout.md)

## Schematic and circuit architecture

![Full V2 schematic overview](images/kicad/v2-schematic-overview.png)

The schematic is organized into eight blocks: USB-C, the 3.3 V buck supply, microphone bias, analog reference and preamplifier, active low-pass filter, ADC input, ESP32-S3 and the three indicators.

**Microphone → AC coupling → AD8656ARZ → TLV9062 filter → ESP32-S3 ADC → LED outputs**

[Open the full-resolution schematic PDF](exports/PE04_V2_schematic.pdf) · [See all eight circuit blocks with explanations](docs/hardware-architecture.md)

## Sound-analysis work

We analysed a microwave chime, doorbell and smoke-alarm test sound. The microwave completion tone sits close to 2,050 Hz. Our first detector looked for that frequency, and it also triggered on hand claps. In the next Python version, we used Goertzel to check for the tone and added two checks: how dominant the tone was and whether three beeps arrived with the expected spacing.

![Doorbell and smoke-alarm test spectrogram](images/audio/doorbell-and-smoke-detector-spectrogram.png)

The four development recordings gave alert counts of **1, 1, 1 and 0**, matching the expected counts for the two microwave recordings, the microwave-with-claps recording and the clap-only recording. Those results are from the offline Python test. We still need to measure how well the detector works on the board. Doorbell and smoke-alarm recognition still need separate detection rules.

[Read the sound-analysis notes](docs/sound-analysis.md)

## LTspice experiments

We used LTspice to explore microphone biasing, the 1.65 V analog reference, preamplifier gain, filtering and transient behaviour. We also investigated a supplier op-amp model that had convergence issues in a multi-stage circuit.

![Early LTspice AC sweep](images/ltspice/initial-ac-frequency-response.png)

The saved early amplifier-plus-RC-filter simulation reads **+20.08 dB at 2.054 kHz** for `V(adc_out)/V(mic_raw)`. We ran that sweep on an early version of the circuit. We still need to measure the response of the V2 board.

[View the original LTspice screenshots and notes](docs/ltspice-experiments.md)

## Build status

| Work | Status |
| --- | --- |
| V2 KiCad schematic, PCB and local libraries | Available |
| V2 schematic PDF, PCB layout and 3D views | Available |
| Parts list and assembly BOM | Available |
| Microwave detection experiments | Offline tests documented |
| LTspice front-end experiments | Screenshots documented |
| KiCad ERC/DRC results | Not recorded in this repository |
| Board soldering and first power-up | Pending |
| ESP32 firmware and on-board sound recognition | Pending |

After we assemble the board, we’ll add photos, power measurements, oscilloscope traces and firmware test results to the [build log](docs/assembly-and-testing.md).
