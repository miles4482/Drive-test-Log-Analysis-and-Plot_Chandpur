# Chandpur Drive-Test Analysis Summary

## What the source files are

- `Chandpur_Idle.part1.rar` and `Chandpur_Idle.part2.rar` unpack to `Chandpur_Idle.xlsx`.
- Columns include Time, Longitude, Latitude, Cell Id, DL EARFCN, and scanner KPI `NB RSRP` (renamed to RSRP). This Idle export has no RSRQ or SINR.
- The Idle workbook produces the **final log**: `output/Chandpur_merged.csv.gz`.

## Row counts

- CSV files: 1
- Merged scanner detections: 592,998 samples

## Time and area

- Chandpur_Idle.xlsx: 2026-03-08 13:59:52.387000 → 2026-03-13 14:31:23.301000; lon 90.59503–91.01220, lat 22.64758–23.49650

## Radio KPIs (merged)

- RSRP: n=592,314  min=-154.7  p5=-131.5  mean=-103.4  median=-103.0  p95=-75.0  max=-49.5
- RSRQ: n=0
- SINR: n=0 (blank SINR samples are skipped)

## RSRP ranges (dBm)

- -95 to 0: 197,387 (33.3%)
- -110 to -95: 180,911 (30.5%)
- -115 to -110: 50,270 (8.5%)
- -120 to -115: 43,380 (7.3%)
- -150 to -120: 120,366 (20.3%)

## Bands (from DL EARFCN)

- B41 2500 MHz (41): 183,551 (31.0%)
- B1 2100 MHz (1): 173,829 (29.3%)
- B3 1800 MHz (3): 168,314 (28.4%)
- EARFCN 38102: 46,166 (7.8%)
- B8 900 MHz (8): 20,488 (3.5%)
- Unknown: 650 (0.1%)

- Unique Cell Ids: 3,517

## Notes

- Campaign is **Scanner** (NB RSRP / NB RSRQ / NB RS SINR). Coverage maps use the strongest RSRP per scanner sweep (~4 s / 40 m) so every band measured at a location competes for best server.
- Files 1.csv–15.csv cover 11–21 May 2026. Operator is Robi. Layers: L900 (B8), L1800 (B3), L2100 (B1), L2600 (B41).

Plots are written to `output/plots/`.
