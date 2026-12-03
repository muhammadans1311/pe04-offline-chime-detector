# PE-04 V2 | Assembly and purchasing

We put together two supplier spreadsheets on **22 November 2026**. They list **21 supplier lines** covering **27 component placements** on the V2 board. The full assembly BOM below covers the entire board.

## Files

- [Full V2 assembly BOM (61 PCB footprints)](PE04_V2_Assembly_BOM.csv)
- [Selected supplier lines mapped to PCB references](PE04_Supplementary_Selected_Parts.csv)
- [Original supplement 1 - Excel](Partslist_Group_PE04_Supplement_1.xlsx)
- [Original supplement 2 - Excel](Partslist_Group_PE04_Supplement_2.xlsx)

The V2 PCB has 57 electronic component positions plus four mounting holes. All 61 appear in the assembly BOM. The 27 positions covered by the supplements have manufacturer codes, vendor information and reference assignments; we left the supplier fields blank for the remaining positions and kept their KiCad values and footprints.

## Selected part examples

| Board reference | Supplier selection |
| --- | --- |
| U4 | Analog Devices AD8656ARZ |
| D1 green | Kingbright APT3216LZGCK |
| D2 blue | Kingbright APT3216LVBC/D |
| D3 red | Kingbright APT3216SURCK |
| SW1, SW2 | C&K PTS645SL50-2 LFS |
| R20–R22 | YAGEO 330 Ω, 1%, 0805 |

We added the price estimates to the spreadsheets on 22 November 2026. Line amounts total approximately **€8.03 before VAT**, or **€9.55 including 19% VAT**, for these *supplementary* items only.

## Assembly notes

We selected the LEDs listed above and kept the 330 Ω series resistors in V2. We’ll check current and brightness with those LEDs before soldering.

Before assembly, we’ll compare the parts and their pin orientations with the footprints in the V2 project. The native KiCad files are in [hardware/current](../hardware/current/).
