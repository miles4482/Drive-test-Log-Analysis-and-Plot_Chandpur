# Chandpur Drive-Test Analysis Summary

## What the source files are

- `Chandpur_Idle.part1.rar` and `Chandpur_Idle.part2.rar` unpack to `Chandpur_Idle.xlsx`.
- Idle columns include Time, Longitude, Latitude, Cell Id, DL EARFCN, and scanner KPI `NB RSRP` (renamed to RSRP). This Idle export has no RSRQ or SINR.
- The Idle workbook produces the **final log**: `output/Chandpur_merged.csv.gz`.
- `Data_active_session ID_Chandpur.rar` unpacks to Active Mode files `1.csv` … `15.csv`.
- The Active files produce `output/Chandpur_active_merged.csv.gz`.

## Idle row counts

- Idle source files: 1
- Merged scanner detections: 592,998 samples

## Idle time and area

- Chandpur_Idle.xlsx: 2026-03-08 13:59:52.387000 → 2026-03-13 14:31:23.301000; lon 90.59503–91.01220, lat 22.64758–23.49650

## Idle radio KPIs (merged)

- RSRP: n=592,314  min=-154.7  p5=-131.5  mean=-103.4  median=-103.0  p95=-75.0  max=-49.5
- RSRQ: n=0
- SINR: n=0 (blank SINR samples are skipped)

## Idle RSRP ranges (dBm)

- -95 to 0: 197,387 (33.3%)
- -110 to -95: 180,911 (30.5%)
- -115 to -110: 50,270 (8.5%)
- -120 to -115: 43,380 (7.3%)
- -150 to -120: 120,366 (20.3%)

## Idle bands (from DL EARFCN)

- B41 2500 MHz (41): 183,551 (31.0%)
- B1 2100 MHz (1): 173,829 (29.3%)
- B3 1800 MHz (3): 168,314 (28.4%)
- EARFCN 38102: 46,166 (7.8%)
- B8 900 MHz (8): 20,488 (3.5%)
- Unknown: 650 (0.1%)

- Unique Idle Cell Ids: 3,517

## Active Mode

- Active CSV files: 15 (`1.csv` … `15.csv`)
- Active samples in the CSV export: 297,905
- Time: 2026-03-08 13:59:51.755 → 2026-03-13 14:31:09.517
- Area: lon 90.59503–91.01198, lat 22.64757–23.49650
- Operator: Robi on every Active row. Type is M-PCell on every Active row.
- RSRP: n=297,905  min=-140.0  p5=-115.5  mean=-98.4  median=-99.5  p95=-79.0  max=-53.4
- RSRQ: n=297,905  min=-30.0  p5=-19.0  mean=-12.4  median=-12.3  p95=-6.2  max=7.6
- SINR: n=294,958  min=-20.0  p5=-5.1  mean=6.9  median=5.8  p95=21.8  max=31.1 (blank SINR samples are skipped)
- Unique Active Cell Ids: 1,865

## Active RSRP ranges (dBm)

- -95 to 0: 112,381 (37.7%)
- -110 to -95: 136,450 (45.8%)
- -115 to -110: 32,028 (10.8%)
- -120 to -115: 13,737 (4.6%)
- -150 to -120: 3,309 (1.1%)

## Active bands (from DL EARFCN)

- EARFCN 1399 (L1800): 151,303
- EARFCN 426 (L2100): 108,828
- EARFCN 41138 (L2600): 15,039
- EARFCN 40940 (L2600): 12,788
- EARFCN 40742 (L2600): 9,273
- EARFCN 3690 (L900): 674

- Active layers present: L900, L1800, L2100, L2600

## Notes

- Idle campaign is **Scanner** (`NB RSRP`). This Chandpur Idle export has no RSRQ or SINR. Coverage maps use the strongest RSRP per scanner sweep (~4 s / 40 m) so every band measured at a location competes for best server.
- Chandpur Idle (`Chandpur_Idle.xlsx`) runs 2026-03-08 13:59:52.387000 → 2026-03-13 14:31:23.301000.
- Active files `1.csv`–`15.csv` cover 2026-03-08 13:59:51.755 → 2026-03-13 14:31:09.517. Operator is Robi. Layers come from DL EARFCN: L900, L1800, L2100, and L2600.
- The published Active maps keep Robi M-PCell rows and one strongest band at each location. The Active counts above are the raw CSV export.

Plots are written to `output/plots/`.
