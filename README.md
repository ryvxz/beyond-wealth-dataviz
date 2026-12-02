# Beyond Wealth: Why Some Countries Achieve Better Health Outcomes Than Others

**CS ELEC 3C — Data Visualization course project**  
**University of Santo Tomas · College of Information and Computing Sciences**  
**Authors:** Jodimeer A. Ammang, Nigel Anunciacion, Justin Lloyd M. Floro  
**Research theme:** United Nations Sustainable Development Goal 3 — Good Health and Well-being

This repository is the Part E (Code and Data Repository) package: scripts and workbooks used for data processing and visualization, prepared datasets, and setup instructions.

> **Status (updated 3 December 2026, Asia/Singapore):** the prepared master dataset is now in `data/processed/`, together with the UHC wide extract and country metadata needed by the Prep flow. The Tableau workbook can be opened after you reconnect that CSV. The FY2025 income-group **lookup CSV** named in the flow is still missing (a World Bank `OGHIST` workbook was added instead), so the full Prep flow cannot be re-run as saved. See [What's missing](#whats-missing).

## Project overview

Economic wealth and healthcare spending are often associated with better health outcomes, but economies with comparable resources can still experience very different results. **Beyond Wealth** examines those relationships with World Bank World Development Indicators (WDI), exploratory analysis in **SAS Viya**, data preparation in **Tableau Prep Builder**, and interactive visualizations in **Tableau**.

The project looks at three related dimensions:

- **Resources:** GDP per capita and health expenditure per capita.
- **Health service coverage:** Universal Health Coverage (UHC) Service Coverage Index.
- **Health outcomes:** Life expectancy at birth and under-5 mortality.

The analysis is **descriptive and exploratory**. Associations and illustrative country comparisons should not be read as proof that spending or service coverage causes a particular outcome.

## Research question

> How are GDP per capita, healthcare expenditure per capita, and essential health service coverage associated with life expectancy and under-5 mortality across economies, and how do health outcomes differ among economies with comparable economic or healthcare resources?

## Data source

**Source:** [World Bank World Development Indicators](https://databank.worldbank.org/source/world-development-indicators).

### Prepared dataset (use this for Tableau and analysis)

`data/processed/Beyond_Wealth_Final_Master_2000_2024.csv` is the final analytical table.

| Property | Value in this file |
| --- | --- |
| Rows | 5,400 economy-year records + header (no blank or footer rows) |
| Fields | 13 |
| Economies | 216 unique `Country Name` / `Country Code` values |
| Years | 2000–2024 (216 rows in each year) |
| Unique key | `Country Code` + `Year` (0 duplicates) |
| Columns | `UHC Service Coverage Index`, `Complete Core Record`, `GDP per Capita`, `Health Expenditure per Capita`, `Health Spending Available`, `Population`, `Life Expectancy`, `Under-5 Mortality`, `Year`, `Country Name`, `Country Code`, `Region`, `Income Group FY2025` |

Non-missing counts in this file:

| Field | All years (N = 5,400) | 2023 (N = 216) | 2024 (N = 216) |
| --- | --- | --- | --- |
| Life Expectancy | 5,400 | 216 | 216 |
| Population | 5,400 | 216 | 216 |
| Region | 5,400 | 216 | 216 |
| GDP per Capita | 5,144 | 202 | 199 |
| Under-5 Mortality | 4,900 | 196 | 196 |
| Health Expenditure per Capita | 4,561 (`Health Spending Available` = Yes) | 192 | 22 |
| UHC Service Coverage Index | 4,632 | 193 | 0 |
| Income Group FY2025 | 5,375 | 215 | 215 |

`Complete Core Record` is `Complete` on 4,512 rows and `Partial` on 888. The 25 rows with a blank `Income Group FY2025` are all **Venezuela, RB** (`VEN`). There are no UHC values for 2024 in this export. Missing indicator observations are left blank; they were not replaced by zeros.

The 2023 cross-section is the more complete year for healthcare expenditure (192 economies vs 22 in 2024).

### Raw WDI extract (five core indicators)

`data/raw/Beyond-Wealth-Data.csv` is the **wide-format WDI export** before cleaning:

| Property | Value in this file |
| --- | --- |
| Database footer | `Data from database: World Development Indicators` |
| Last updated (footer) | `07/13/2026` |
| Years | 2000–2024 (`2000 [YR2000]` … `2024 [YR2024]`) |
| Entity rows | 265 unique country/entity names and codes (includes aggregates; the cleaned study set is 216 economies) |
| Series | 5 indicators × 265 entities = 1,325 data rows, plus blank/footer rows |
| Missing-value marker | `..` (1,825 cells) |

### WDI indicator codes

From `data/raw/Beyond-Wealth-Data.csv`:

| Series name in the raw CSV | WDI code |
| --- | --- |
| Life expectancy at birth, total (years) | `SP.DYN.LE00.IN` |
| Mortality rate, under-5 (per 1,000 live births) | `SH.DYN.MORT` |
| GDP per capita (constant 2015 US$) | `NY.GDP.PCAP.KD` |
| Current health expenditure per capita, PPP (current international $) | `SH.XPD.CHEX.PP.CD` |
| Population, total | `SP.POP.TOTL` |

From `data/raw/Beyond_Wealth_UHC_Wide_2000_2023_For_Tableau_Prep.csv` (266 entities, years 2000–2023 only):

| Indicator name | Indicator code |
| --- | --- |
| UHC service coverage index | `SH_UHC_SCI` |

`Income Group FY2025` is a **fixed FY2025 classification** applied across years, not a historical label for each year. The Prep flow joins it from `Beyond_Wealth_FY2025_Income_Group_Lookup.csv`, which is **not** in this repository. `data/lookup/OGHIST_2026_10_08.xlsx` is a World Bank official historical income-classification workbook (filename dated 8 October 2026) that may have been used to build that lookup. Region comes from `data/lookup/Metadata_Country_API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv`.

**Comparability notes:** GDP per capita and health expenditure are expressed in different price/currency bases and should not be divided to infer a healthcare spending share or an efficiency ratio.

## Repository layout

```text
.
├── README.md
├── .gitignore
├── .gitattributes
├── data/
│   ├── raw/
│   │   ├── Beyond-Wealth-Data.csv
│   │   └── Beyond_Wealth_UHC_Wide_2000_2023_For_Tableau_Prep.csv
│   ├── lookup/
│   │   ├── Metadata_Country_API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv
│   │   ├── OGHIST_2026_10_08.xlsx
│   │   └── README.md
│   └── processed/
│       ├── Beyond_Wealth_Final_Master_2000_2024.csv
│       └── README.md
├── tableau-prep/
│   └── Beyond_Wealth_Final_UHC.tfl
├── tableau/
│   └── Beyond_Wealth_Final_Dashboard.twb
├── sas-viya/
│   └── Beyond-Wealth-on-Dec-2-2026-1-1.pdf
└── docs/
    └── original-drive-readme.md
```

## Software and versions

| Tool | What the files record |
| --- | --- |
| Tableau Desktop | **2026.2.1** (`source-build='2026.2.1 (20262.26.0708.1337)'`), saved on **Windows** (`source-platform='win'`). Workbook XML `original-version` / `version` = `18.1`. Open `tableau/Beyond_Wealth_Final_Dashboard.twb` in Tableau Desktop 2026.2 or later. |
| Tableau Prep Builder | The `.tfl` does not store the Prep Builder release that saved it. It is an unpackaged flow (not a `.tflx`), document `majorVersion` 1 / `minorVersion` 3. The newest node feature in the file is SuperPivot from Tableau Prep **2018.3.3**, so open it in Prep Builder 2018.3.3 or later. |
| SAS Viya | The PDF does not record a SAS Viya product version. It was produced by **SAS Print Application 17.5.19** (SAS Institute Inc.), title “Beyond Wealth”, created **2026-12-02 09:43:41 UTC**. Four landscape letter pages. |
| Tableau Public | No published URL is stored in the workbook. The link is not available yet; it will be added after the dashboard is published. |

## What's in the Tableau and SAS files

### Prep flow (`Beyond_Wealth_Final_UHC.tfl`)

Inputs currently hard-coded to `C:\JustinFiles\Beyond_Wealth_Project1\`:

| Input file | In this repo? |
| --- | --- |
| `Beyond-Wealth-Data.csv` | Yes — `data/raw/` |
| `Beyond_Wealth_UHC_Wide_2000_2023_For_Tableau_Prep.csv` | Yes — `data/raw/` |
| `Metadata_Country_API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv` | Yes — `data/lookup/` |
| `Beyond_Wealth_FY2025_Income_Group_Lookup.csv` | **No** (see `data/lookup/OGHIST_2026_10_08.xlsx`) |

Main steps, using the node names saved in the flow:

1. **BW - Input** (`Beyond-Wealth-Data.csv`) → **C1 - Source Clean** → **P1 - Years to Rows** → **C2 - Parse Year and Value** → **P2 - Indicators to Columns** → **C3 - Country Clean** → **C4 - Final Dashboard Fields**
2. From C4: validation nodes **V1 - Country Row Count**, **V2 - Country Year Uniqueness**, **V3 - Total Row Count**, and **V4 - Completeness Check**, plus **01 - Beyond Wealth Clean** → `Beyond_Wealth_Clean_2000_2024.csv` (not in this repo)
3. UHC wide input → **Pivot 2** → **Clean 1** → **J1 - Merge UHC by Country-Year** (with C4) → **C5 -Final UHC Dataset Clean** → output node **Output** → `Beyond_Wealth_Clean_UHC_2000_2024.csv` (not in this repo). C5 also continues to the region join.
4. Country metadata → **C6 - Region Metadata Clean** → **J2 - Merge Region by Country** → **C7 - Final Region Dataset Clean**
5. **Beyond_Wealth_FY2025_Income_Group_Lookup** (that CSV is not in this repo) → **C8 - FY2025 Income Group Cleam** (spelled that way in the flow) → **33 - Merge FY2025 Income Group** (with C7) → ** C9 - Final Dataset Clean** (the node name has a leading space) → **Output 2**

**Output 2 is stored as `Beyond_Wealth_Final_Master_2000_2004.csv` (2004).** The file in `data/processed/` and the workbook connection are `Beyond_Wealth_Final_Master_2000_2024.csv` (2024). There is no `...2000_2004.csv` in this repo. If you re-run the flow, point Output 2 at the `2024` name so it does not write a second file.

### Tableau workbook (`Beyond_Wealth_Final_Dashboard.twb`)

This is an unpackaged `.twb`. It does **not** embed the data extract. It connects to `Beyond_Wealth_Final_Master_2000_2024.csv` in `C:/JustinFiles/Beyond_Wealth_Project1`. After cloning, reconnect it to `data/processed/Beyond_Wealth_Final_Master_2000_2024.csv`.

Dashboards and worksheets in the file:

- **Dashboard 1 - Global Health Overview**
  - `01 Global Life Expectancy Map`
  - `02 - Historical Life Expectancy Trend`
  - `03 -Under-5 Mortality Trend`
- **Dashboard 2 - Health Resources and Outcomes**
  - `GDP vs Life Expectancy`
  - `Healthcare Spending vs. Life Expectancy (2023)`
  - `06 - Spending vs Under-5 Mortality`
  - `07 - UHC vs Life Expectancy` followed by a backslash (that is the saved worksheet name)
  - `08 - UHC vs Under-5 Mortality` (a worksheet only; it is not placed on Dashboard 2)

### SAS Viya EDA PDF

Four landscape pages: Histograms, Box Plots, Scatterplots, and Correlation Matrix, covering GDP per capita, health expenditure per capita, life expectancy, and under-5 mortality. This is an exported report, not a SAS program or project file.

## Interactive dashboards (as designed)

**Dashboard 1 — Global Health Overview** (general audience):

- A global life expectancy map for 2023
- Life expectancy trends by World Bank region, 2000–2024
- Under-5 mortality trends by World Bank region, 2000–2024
- A Region filter shared by the historical trend charts

**Dashboard 2 — Health Resources & Outcomes** (policymaker audience), 2023 economy-level scatterplots:

- GDP per capita vs. life expectancy
- Healthcare expenditure per capita vs. life expectancy
- Healthcare expenditure per capita vs. under-5 mortality
- UHC service coverage vs. life expectancy

A shared Region filter is used across the resource-and-outcome charts. Additional UHC-versus-under-5-mortality analysis is available as a worksheet.

Project notes: GDP and healthcare-spending scatterplots use logarithmic **X-axis spacing**; the UHC index uses a linear axis. Changing a Tableau axis to a logarithmic *display* does not change the raw values or automatically produce correlations on log-transformed values.

### Tableau Public

The Tableau Public dashboard link is not available yet. It will be added here after the workbook is published and both dashboards have been checked.

## How to reproduce

Open the dashboards in **Tableau Desktop 2026.2** or later (the workbook was saved in 2026.2.1 on Windows). Tableau Prep Builder 2018.3.3 or later is needed only to re-run the cleaning flow. The SAS Viya EDA is already exported; re-running it needs a SAS Viya environment and scripts that are not in this repo.

### A. Open the Tableau dashboards (prepared data is included)

1. Open `tableau/Beyond_Wealth_Final_Dashboard.twb` in Tableau Desktop 2026.2 or later.
2. When prompted that the data source is missing, choose **Connect → Text File** and select `data/processed/Beyond_Wealth_Final_Master_2000_2024.csv`.
3. Confirm that `Year` is numeric, resource and outcome measures are numeric, and `Country Name` has a geographic role for the map. Some WDI names may need manual geographic matching.
4. Use **2023** for cross-sectional charts and **2000–2024** for historical trends.
5. Check shared Region filters and tooltips.

To share a workbook that opens without a separate CSV, package it as a `.twbx` once the master file is connected, and add that file to `tableau/`.

### B. Inspect the raw extracts

1. Open `data/raw/Beyond-Wealth-Data.csv` and confirm the five `Series Code` values and the `Last Updated: 07/13/2026` footer. Treat `..` as missing, not zero.
2. Open `data/raw/Beyond_Wealth_UHC_Wide_2000_2023_For_Tableau_Prep.csv` and confirm `Indicator Code` is `SH_UHC_SCI` and that there is no 2024 column.

### C. Re-run (or inspect) the Tableau Prep flow

The saved flow cannot be run to completion until `Beyond_Wealth_FY2025_Income_Group_Lookup.csv` is added. That file is not needed to open the dashboards. It is required only to re-run this Prep flow. All four inputs are hard-coded to `C:\JustinFiles\Beyond_Wealth_Project1\` and must be reconnected on another machine.

1. Open `tableau-prep/Beyond_Wealth_Final_UHC.tfl` in Tableau Prep Builder 2018.3.3 or later.
2. Reconnect the three inputs that are already in this repo: `data/raw/Beyond-Wealth-Data.csv`, `data/raw/Beyond_Wealth_UHC_Wide_2000_2023_For_Tableau_Prep.csv`, and `data/lookup/Metadata_Country_API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv`.
3. Connect `Beyond_Wealth_FY2025_Income_Group_Lookup.csv` to the input node of that name (it feeds **C8 - FY2025 Income Group Cleam**). Do not substitute `data/lookup/OGHIST_2026_10_08.xlsx` unless you have rebuilt that lookup CSV from it.
4. Point **Output 2** at `data/processed/Beyond_Wealth_Final_Master_2000_2024.csv`. The flow currently writes `Beyond_Wealth_Final_Master_2000_2004.csv`.
5. Run the flow. Nodes V1–V4 are checks and do not write the master file.

Project notes for the intended cleaning logic (use these if you have to rebuild a connection by hand):

- Remove non-data / aggregate rows from the WDI extract as implemented in the flow.
- Pivot year columns into records, then pivot series into fields.
- Parse numerical values and keep WDI missing markers as NULL (do not fill with zeros).
- Left-join UHC on `Country Code` **and** `Year`.
- Join Region and FY2025 income-group lookups on `Country Code`.

### D. Review the SAS Viya EDA

Open `sas-viya/Beyond-Wealth-on-Dec-2-2026-1-1.pdf`. The file is a four-page landscape export (histograms, box plots, scatterplots, and a correlation matrix), not a SAS program. Re-running the analysis needs the master CSV and the SAS Viya project or scripts, which are not in this repo.

## What's missing

| Item | Status |
| --- | --- |
| `Beyond_Wealth_Final_Master_2000_2024.csv` | **Present** in `data/processed/` |
| `Beyond_Wealth_UHC_Wide_2000_2023_For_Tableau_Prep.csv` | **Present** in `data/raw/` |
| `Metadata_Country_API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv` | **Present** in `data/lookup/` |
| `OGHIST_2026_10_08.xlsx` | **Present** in `data/lookup/` (not a direct Prep input) |
| `Beyond_Wealth_FY2025_Income_Group_Lookup.csv` | **Still missing.** Not needed to open the dashboards. Required to re-run the saved Prep flow (input node **Beyond_Wealth_FY2025_Income_Group_Lookup**). |
| `Beyond_Wealth_Clean_2000_2024.csv` | Intermediate Prep output, still missing |
| `Beyond_Wealth_Clean_UHC_2000_2024.csv` | Intermediate Prep output, still missing |
| `API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv` | Original UHC WDI extract, if retained, still missing |
| `Beyond_Wealth_Initial_Cleaning.tfl` | Earlier Prep flow, optional, still missing |
| Packaged Tableau workbook (`.twbx`) | Still missing — the `.twb` works after reconnecting the master CSV |
| SAS Viya project, scripts, or analysis definition | Still missing (only the PDF export is present) |
| Tableau Public URL | Not available yet; it will be added after the dashboard is published |
| Final report PDF / presentation slides | Optional in this repo; the LMS also asks for the report PDF separately |

No file in the source folder or this repository is larger than 50 MB, so Git LFS is not required for the current contents.

## Authors

- **Justin Lloyd M. Floro** — data preparation, Tableau dashboards, paper integration
- **Jodimeer A. Ammang** — SAS Viya exploratory analysis, statistics, and results
- **Nigel Anunciacion** — audience profiles, recommendations, presentation and review

University of Santo Tomas, College of Information and Computing Sciences.

## Sources and attribution

- [World Bank — World Development Indicators](https://databank.worldbank.org/source/world-development-indicators)
- [World Bank — UHC Service Coverage Index](https://data.worldbank.org/indicator/SH_UHC_SCI)
- [United Nations — Sustainable Development Goal 3](https://sdgs.un.org/goals/goal3)
- [World Health Organization — UHC service coverage](https://www.who.int/data/gho/data/themes/topics/service-coverage)

World Bank and WHO retain attribution for the original indicator series. See the research paper for the complete academic references and methods discussion.

## TODOs for the team

- [x] Add `Beyond_Wealth_Final_Master_2000_2024.csv` to `data/processed/`.
- [x] Add the UHC wide extract and country metadata Prep inputs.
- [ ] Add `Beyond_Wealth_FY2025_Income_Group_Lookup.csv` so the `.tfl` can be re-run to completion.
- [ ] Optionally add the intermediate Prep outputs (`Beyond_Wealth_Clean_2000_2024.csv`, `Beyond_Wealth_Clean_UHC_2000_2024.csv`) and the original UHC WDI extract.
- [ ] Reconnect file paths in the Prep flow and the Tableau workbook; consider packaging a `.tflx` / `.twbx`.
- [ ] If you re-run Prep, remap Output 2 from `...2000_2004.csv` to `...2000_2024.csv` (the delivered file already uses 2024).
- [ ] Add the Tableau Public URL above after the dashboard is published and both dashboards load.
- [ ] If the exact Tableau Prep Builder and SAS Viya versions are known, add them. They are not stored in the `.tfl` or the PDF.
- [ ] Add SAS project or scripts if they exist.
- [ ] Optionally add the final paper PDF and defense slides.
