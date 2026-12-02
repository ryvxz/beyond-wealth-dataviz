# Lookup and classification files

| File | Role |
| --- | --- |
| `Beyond_Wealth_FY2025_Income_Group_Lookup.csv` | Tableau Prep input for the FY2025 income-group join (node **Beyond_Wealth_FY2025_Income_Group_Lookup** → **C8 - FY2025 Income Group Cleam** → **33 - Merge FY2025 Income Group**). Columns: `Country Code`, `Income Group FY2025`. 216 country codes. `VEN` has a blank income group. |
| `Metadata_Country_API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv` | World Bank country metadata used as a Tableau Prep input (region join). Columns: `Country Code`, `Region`, `IncomeGroup`, `SpecialNotes`, `TableName`. |
| `OGHIST_2026_10_08.xlsx` | World Bank official historical income-classification workbook (filename dated 8 October 2026). Sheets include Parameters, Thresholds, Country Analytical History, Operational Category Change, and Country Indebtedness History. This is **not** the Prep input. The flow uses the lookup CSV above. |

The Prep flow can be re-run once its input paths (hard-coded to `C:\JustinFiles\Beyond_Wealth_Project1\`) are repointed to the repo folders. Output 2 in the flow is still named `Beyond_Wealth_Final_Master_2000_2004.csv`; the master file in this repo is `Beyond_Wealth_Final_Master_2000_2024.csv`.
