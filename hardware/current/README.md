# PE-04 V2 KiCad source

This is the editable KiCad project for the **V2 board we saved on 22 November 2026**.

Open **`PE04_Chime_Detector.kicad_pro`** in KiCad 10. Keep the `libraries/` folder, `fp-lib-table` and `sym-lib-table` alongside the project. The footprint and symbol tables use paths relative to `${KIPRJMOD}`. Custom `.kicad_mod`, `.kicad_sym` and STEP 3D files are included.

We left out local settings and operating-system metadata.

- `PE04_Chime_Detector.kicad_sch`: V2 schematic
- `PE04_Chime_Detector.kicad_pcb`: V2 two-layer PCB
- `PE04_Chime_Detector.kicad_pro`: matching project settings
- `PE04_Chime_Detector.kicad_dru`: supplied AISLER-based design rules
- `fp-lib-table` and `sym-lib-table`: project libraries
- `libraries/`: custom footprints, symbols and 3D models

There are 57 electronic components and four mounting holes in the PCB file. We included the design rules and still need to record the ERC and DRC results before assembly and bench testing.

We kept the earlier KiCad files in [hardware/archive/earlier-kicad-sources](../archive/earlier-kicad-sources/) for development history.
