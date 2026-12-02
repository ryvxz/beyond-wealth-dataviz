# Lookup and classification files

| File | Role |
| --- | --- |
| `Metadata_Country_API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv` | World Bank country metadata used as a Tableau Prep input (region join). Columns: `Country Code`, `Region`, `IncomeGroup`, `SpecialNotes`, `TableName`. |
| `OGHIST_2026_10_08.xlsx` | World Bank official historical income-classification workbook (filename dated 8 October 2026). Sheets include Parameters, Thresholds, Country Analytical History, Operational Category Change, and Country Indebtedness History. This is **not** the Prep input named in the flow. |

## Still missing

The Prep flow expects `Beyond_Wealth_FY2025_Income_Group_Lookup.csv` (node **Beyond_Wealth_FY2025_Income_Group_Lookup** → **C8** → join **33 - Merge FY2025 Income Group**). That CSV was not in the Drive folder. `OGHIST_2026_10_08.xlsx` may be the source used to build it; do not assume it can be dropped into the flow in place of the lookup CSV.
