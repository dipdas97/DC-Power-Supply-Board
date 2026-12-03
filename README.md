# DC Power Supply Board (LM317)

Adjustable DC power supply PCB designed in KiCad using the **LM317** (`TO-252`) linear voltage regulator.

## Circuit Summary
- **Main IC:** `LM317_TO-252` (`U1`)
- **Input:** `+12V` via `J1` with `1N5408` (`D1`) reverse-polarity protection diode
- **Output:** Adjustable DC via `J2` set by `R1` (`220R`) and `RV1` (`10K` potentiometer)
- **Capacitors:** `C1` (`0.1uF` input), `C2` (`47uF` output)

## PCB & Fabrication Files
- **KiCad Project:** `step1A_DC.kicad_pro`, `step1A_DC.kicad_sch`, `step1A_DC.kicad_pcb`
- **Gerbers:** `step1A_DC-F_Cu.gbr`, `step1A_DC-B_Cu.gbr`, `step1A_DC-F_Mask.gbr`, `step1A_DC-B_Mask.gbr`, `step1A_DC-F_Silkscreen.gbr`, `step1A_DC-B_Silkscreen.gbr`, `step1A_DC-Edge_Cuts.gbr`
- **Drill & Job:** `step1A_DC-NPTH.drl`, `step1A_DC-PTH.drl`, `step1A_DC-job.gbrjob`

## Status
- Schematic and 2-layer PCB layout completed in KiCad with Gerber and drill files generated.
