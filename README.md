# Chandpur Drive-Test Log Analysis and Plot

Chandpur Robi drive-test report. Standing rules are in `AGENTS.md`.

## Sources

- Idle: `Chandpur_Idle.part1.rar` and `Chandpur_Idle.part2.rar`
- Active: `Data_active_session ID_Chandpur.rar`
- Calls: `Call dropped & failed_Chandpur.xlsx`
- Call setup: `Call Setup Time_CST dial to alert_Chandpur.xlsx`
- System dump: `System DUMP.xlsb`
- Voice Layer 3: `volte dropped calls_layer3.rar` and `volte failed calls_layer3.rar`
- Data Layer 3 is not in this repository.

## Rebuild

```text
python generate_excel_report.py
python generate_excel_report.py advise
python add_idle_area_maps.py
python build_cst_rca.py
python build_csfb_rca.py
python publish_report_v241.py
python publish_chandpur_layers.py
python publish_cst_analysis.py
python publish_csfb_v251.py
python build_feeder.py
python build_summary_ppt.py
python build_web_map.py
python validate_xlsx_package.py output/Chandpur_DriveTest_Report_v1.00.xlsx
```

Published files:

- `output/Chandpur_DriveTest_Report_v1.00.xlsx`
- `output/Chandpur_DriveTest_Summary_v1.00.pptx`
- `output/Chandpur_DriveTest_Web_v1.00.zip`
