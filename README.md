# HVACPointsDecoder

A standalone web lookup and reverse-lookup tag splitter for commercial BAS/BMS HVAC points.

## Files in This Repo
- `index.html` — Editorial UI with Simple (5th-grade) and Pro/OEM modes, tag splitter, filters, and Field Review Queue.
- `hvac-points-v2.1.json` — Library dataset (297 points and 92 dictionary/sample entries).

## Live Site
Hosted via GitHub Pages from `main` (`/ (root)`).

## Data Sources
- `BAS_BMS_Master_Point_Database.xlsx`
- `BAS_BMS_Point_Abbreviation_Dictionary.xlsx`
- `BMS-Points-List-3.25.24.pdf` (AboveAir Technologies)
- `Chiller_Plant_IO_Points_List (2).pdf` (Honeywell Optimizer)
- Seed reference in the [BAS BMA Abbreviation Libiary](https://notebook.google.com/notebook/f64c7691-698c-4f6d-b05f-eb850b6ceace) notebook[cite: 24]

## Notes & Maintenance
- **Flagged aliases:** Submissions from **+ Flag Alias** are stored in the visitor's browser (`localStorage`) until exported/reviewed.
- **Updating data:** Export an updated JSON from the app (or edit `hvac-points-v2.1.json`) and commit it to `main` to refresh GitHub Pages.
