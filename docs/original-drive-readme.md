# Beyond Wealth: Why Some Countries Achieve Better Health Outcomes Than Others

**CS ELEC 3C — Data Visualization Course Project**  
**University of Santo Tomas · College of Information and Computing Sciences**  
**Research theme:** United Nations Sustainable Development Goal 3 — Good Health and Well-being

## Project overview

Economic wealth and healthcare spending are often associated with better health outcomes, but economies with comparable resources can still experience very different results. **Beyond Wealth** examines these relationships through World Bank World Development Indicators (WDI), exploratory analysis in **SAS Viya**, data preparation in **Tableau Prep Builder**, and interactive visualizations in **Tableau**.

The project considers three related dimensions:

- **Resources:** GDP per capita and health expenditure per capita.
- **Health service coverage:** Universal Health Coverage (UHC) Service Coverage Index.
- **Health outcomes:** Life expectancy at birth and under-5 mortality.

The analysis is **descriptive and exploratory**. Associations and illustrative country comparisons should not be interpreted as proof that spending or service coverage causes a particular outcome.

## Research question

> How are GDP per capita, healthcare expenditure per capita, and essential health service coverage associated with life expectancy and under-5 mortality across economies, and how do health outcomes differ among economies with comparable economic or healthcare resources?

## Dataset

The final analytical dataset is `Beyond_Wealth_Final_Master_2000_2024.csv`.

| Property | Value |
| --- | --- |
| Source | World Bank World Development Indicators (WDI) |
| Years | 2000–2024 |
| Economies and territories | 216 |
| Economy-year records | 5,400 |
| Fields | 13 |
| Unique key | `Country Code` + `Year` |
| Duplicate economy-year keys | 0 |
| Primary comparison year | 2023 |

The 2023 cross-section is emphasized because healthcare expenditure coverage is substantially more complete than in 2024. In 2023, life expectancy was available for 216 economies, GDP per capita for 202, healthcare expenditure for 192, under-5 mortality for 196, and UHC service coverage for 193. Missing indicator observations were retained as missing values; they were **not** replaced by zeros.

### World Bank indicators

| Field in final CSV | WDI code | Unit / interpretation |
| --- | --- | --- |
| `GDP per Capita` | `NY.GDP.PCAP.KD` | Constant 2015 US dollars per person |
| `Health Expenditure per Capita` | `SH.XPD.CHEX.PP.CD` | Current international dollars (PPP) per person |
| `Life Expectancy` | `SP.DYN.LE00.IN` | Years at birth |
| `Under-5 Mortality` | `SH.DYN.MORT` | Deaths before age five per 1,000 live births |
| `Population` | `SP.POP.TOTL` | Persons |
| `UHC Service Coverage Index` | `SH_UHC_SCI` | Essential health-service coverage index (0–100); **not a percentage of people insured** |

Additional CSV columns are `Country Name`, `Country Code`, `Year`, `Region`, `Income Group FY2025`, `Complete Core Record`, and `Health Spending Available`.

**Important comparability notes:** GDP per capita and health expenditure are expressed in different price/currency bases and are not divided to infer a healthcare spending share or an efficiency ratio. The `Income Group FY2025` labels are a **fixed FY2025 classification**, not historical income-group labels for each year. The UHC series contains 4,632 available observations (193 economies over 2000–2023) and no values for 2024 in this export.

## Methods and tools

1. **Data acquisition:** Download five core indicator series from World Bank WDI and obtain the UHC service coverage series and World Bank country classifications.
2. **Tableau Prep:** Remove non-data rows and aggregate entities, pivot year columns into records, pivot series into fields, parse numerical values, and represent missing WDI markers as NULL.
3. **Data enrichment:** Left-join UHC on `Country Code` **and** `Year`; join Region and FY2025 income-group lookups on `Country Code`. Preserve all 5,400 original economy-year records.
4. **Validation:** Check 216 economy codes, 25 years, unique country-year combinations, indicator types, and missing-data counts.
5. **SAS Viya EDA:** Explore distributions, box plots, resource–outcome scatterplots, and pairwise Pearson correlations. The pooled 2000–2024 results contain repeated economy-year observations and are not treated as independent observations.
6. **Tableau visualization:** Produce country-level 2023 comparisons, historical regional trends, and audience-oriented interactive dashboards. GDP and healthcare-spending scatterplots use logarithmic **X-axis spacing**, while the UHC index uses a linear axis.

Changing a Tableau axis to a logarithmic *display* does not change the raw values or automatically produce correlations for log-transformed values. Where log-resource correlations are reported, the numerical resource variable was transformed for the calculation.

## Interactive dashboards

**Dashboard 1 — Global Health Overview** targets a general audience and contains:

- A global life expectancy map for 2023.
- Life expectancy trends by World Bank region, 2000–2024.
- Under-5 mortality trends by World Bank region, 2000–2024.
- A Region filter shared by the historical trend charts.

**Dashboard 2 — Health Resources & Outcomes** targets policymakers and contains 2023 economy-level scatterplots:

- GDP per capita vs. life expectancy.
- Healthcare expenditure per capita vs. life expectancy.
- Healthcare expenditure per capita vs. under-5 mortality.
- UHC service coverage vs. life expectancy.

A shared Region filter enables comparisons across the four resource-and-outcome charts. Additional UHC-versus-under-5-mortality analysis is available as a worksheet.

**Tableau Public:** _Add the working published-dashboard URL here after verifying both dashboards load._

## Selected findings

- Resource levels are positively associated with life expectancy and negatively associated with under-5 mortality in the available data.
- The 2023 Pearson correlation between healthcare expenditure per capita and life expectancy is **r = +0.727** (192 economies); between healthcare expenditure and under-5 mortality it is **r = −0.551** (191 economies).
- In the 2023 available cross-section, the UHC index is positively associated with life expectancy (**r = +0.845**) and negatively associated with under-5 mortality (**r = −0.839**).
- Illustrative countries with broadly similar GDP per capita can still have different life expectancy and child mortality outcomes. Such examples are **not** a controlled matched-peer causal analysis.

Full sample sizes, statistics, figures, interpretations, and limitations are in the research paper.

## Repository files and how to use them

The following are the principal source and output files for this project. Upload them to the repository **if you have them**; a file named below is not automatically included just because it is listed here.

| File | Purpose |
| --- | --- |
| `README.md` | Repository guide (this file) |
| `Beyond-Wealth-Data.csv` | Original wide-format WDI export for the five core indicators |
| `API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv` | Original WDI export for the UHC indicator |
| `Beyond_Wealth_Clean_2000_2024.csv` | Cleaned ten-field baseline (before UHC/classification joins) |
| `Beyond_Wealth_Final_Master_2000_2024.csv` | **Final 13-field data source** for Tableau and analysis |
| `Beyond_Wealth_UHC_Wide_2000_2023_For_Tableau_Prep.csv` | Intermediate UHC series used in preparation |
| `Metadata_Country_API_SH_UHC_SCI_DS2_en_csv_v2_76311.csv` | World Bank country metadata used in enrichment |
| `Beyond_Wealth_FY2025_Income_Group_Lookup.csv` | Fixed FY2025 income-group lookup |
| `Beyond_Wealth_Initial_Cleaning.tfl` | Initial Tableau Prep cleaning flow; **not the final enriched flow** |
| `Beyond-Wealth-on-Dec-2-2026-1.pdf` | SAS Viya EDA export: histograms, box plots, scatterplots, correlation matrix |
| `Final_Project_DataViz (5).pdf` | Working ACM-style report export; replace with the final submitted PDF if updated |
| `Beyond_Wealth_Formal_Academic_Defense.pptx` | Presentation slides |

**Still to upload from the project owner's laptop, if available:**

- The **final enriched Tableau Prep flow** (`.tfl` or `.tflx`) showing the UHC/Region/income-group joins.
- The **Tableau workbook** (`.twbx` preferred for a packaged copy; `.twb` requires its external data source).
- Any saved SAS Viya project, scripts, or exported analysis definition beyond the report PDF.
- The final submitted paper and presentation if their filenames differ from those above.

### Reproduce the visuals

1. Download the final master CSV and open **Tableau Desktop/Public**.
2. Choose **Connect → Text File** and select `Beyond_Wealth_Final_Master_2000_2024.csv`.
3. Confirm that `Year` is numeric, outcomes and resource measures are numeric, and `Country Name` has the appropriate geographic role for mapping. Some WDI country names may require manual geographic matching in Tableau.
4. Open the supplied workbook if available; otherwise create the map, trends, and scatterplots described above. Set **2023** for cross-sectional charts and retain **2000–2024** for historical trends.
5. Use logarithmic X-axes for positive GDP/spending amounts; do **not** log-transform the UHC index. Give each scatterplot one mark per economy in the selected year.
6. Check the shared Region filters and ensure tooltips identify the economy, outcome, resources, service coverage, and any missing values appropriately.

To inspect the preparation process, open the `.tfl` flow in Tableau Prep Builder and reconnect input file paths as needed. The initial flow documents baseline preparation; reproducing the *complete enriched join* requires the final flow or following the join procedure above.

## Limitations

- Country-level aggregates do not reveal inequalities within an economy or control for differences in disease burden, age structure, institutions, or quality of care.
- UHC service coverage measures essential-service coverage, not financial protection or service quality; its 2024 observations are unavailable in this export.
- Income groups are FY2025 labels applied to all years and must not be interpreted as contemporaneous historical classifications.
- Regional and income-group comparisons reported as unweighted country summaries should not be read as population-weighted estimates.
- Pooled country-year correlations include repeated observations of the same economies. Neither the correlations nor the example peer comparisons establish causality.

## Sources and attribution

- [World Bank — World Development Indicators](https://databank.worldbank.org/source/world-development-indicators)
- [World Bank — UHC Service Coverage Index](https://data.worldbank.org/indicator/SH_UHC_SCI)
- [United Nations — Sustainable Development Goal 3](https://sdgs.un.org/goals/goal3)
- [World Health Organization — UHC service coverage](https://www.who.int/data/gho/data/themes/topics/service-coverage)

World Bank and WHO retain attribution for the original indicator series. See the accompanying research paper for the complete academic references and methods discussion.

## Authors

- **Justin Lloyd M. Floro** — data preparation, Tableau dashboards, paper integration
- **Jodimeer A. Ammang** — SAS Viya exploratory analysis, statistics, and results
- **Nigel Anunciacion** — audience profiles, recommendations, presentation and review

University of Santo Tomas, College of Information and Computing Sciences.
