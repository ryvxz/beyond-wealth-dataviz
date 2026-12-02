# Processed datasets

Prepared outputs from the Tableau Prep flow.

## Present

| File | Role |
| --- | --- |
| `Beyond_Wealth_Final_Master_2000_2024.csv` | Final 13-field analytical table (216 economies × 25 years = 5,400 unique economy-year rows). This is the data source expected by `tableau/Beyond_Wealth_Final_Dashboard.twb`. |

## Still not in the source Drive folder

| Expected filename | Prep output node | Role |
| --- | --- | --- |
| `Beyond_Wealth_Clean_2000_2024.csv` | 01 - Beyond Wealth Clean | Cleaned baseline after pivoting and country/field cleaning, before UHC and classification joins |
| `Beyond_Wealth_Clean_UHC_2000_2024.csv` | Output | Intermediate file after the UHC country-year join |

## Filename note

The Prep flow's **Output 2** path is still stored as `Beyond_Wealth_Final_Master_2000_2004.csv` (year **2004**). The file added to Drive, and the Tableau workbook connection, use `Beyond_Wealth_Final_Master_2000_2024.csv` (year **2024**). No `...2000_2004.csv` file was in the folder. If you re-run the flow, fix or remap Output 2 so it does not write a differently named file.
