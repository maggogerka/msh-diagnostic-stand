# MSH R0.1 · Modular Diagnostic Bench

MSH is a bench instrument for ground-based electrical checks during assembly and maintenance of civilian unmanned aircraft. Revision R0.1 is designed to check disconnected, unpowered passive wiring harnesses. A replaceable cassette adapts the main unit to a particular harness connector and pinout.

![KiCad render of the MSH R0.1 carrier board](assets/msh-board.png)

## Hardware files

| File | What it contains |
| --- | --- |
| [Schematic PDF](hardware/r0.1/MSH_01_001_Schematic.pdf) | The original A2 engineering drawing with Russian annotations. |
| [KiCad project](hardware/r0.1/) | The editable schematic, routed PCB, design rules, and project-local symbol and footprint libraries. |
| [Demo screenshot](assets/msh-demo.png) | The browser-based simulator showing the enclosure, cassette options, and a sample test workflow. |

Download the repository or clone it, then open `hardware/r0.1/MSH_01_001.kicad_pro` in KiCad 10. The schematic (`.kicad_sch`) and board (`.kicad_pcb`) use the library tables in the same folder. The original drawing sheet is included as `ESKD_A2.kicad_wks`.

## Test workflow

The operator selects a harness profile and checks the cassette with a reference insert. The bench then compares the harness connections against the expected pin map. Keeping the two steps separate helps identify whether a mismatch comes from the test fixture or the harness. A different harness family can be supported with a matching cassette and profile.

## Development status

- The four-layer carrier is designed for an ESP32-S3 DevKitC-1 and supports 16 harness test points.
- KiCad 10.0.8 reported zero ERC and DRC violations with the project settings. The PCB check also reported zero unconnected pads and zero discrepancies against the schematic. These results reflect the project's enabled checks.
- The browser demonstrator simulates the workflow with sample data. Hardware fabrication, assembly, and bench testing are pending. Additional interface modules shown in the demo are concepts.

The bundled third-party KiCad footprints retain their upstream license. [Footprint credits and license](hardware/r0.1/MSH.pretty/NOTICE.md)

## Copyright notice

The materials are provided for review only. [Copyright notice](COPYRIGHT.md)
