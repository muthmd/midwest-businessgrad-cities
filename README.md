# Where Should a New Business Grad Live? Pay, Jobs, and Rent in 10 Midwest Metros

ISA 401 Final Project, Fall 2026, Team [number], Section [A or B]

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | [link] |
| Recorded technical presentation (YouTube, unlisted) | [link] |
| This repository | https://github.com/henrysevcik/midwest-graduate-opportunities |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Henry Sevcik | Data acquisition, cleaning, merge, and validation code | [link] |
| Miles Muth | README documentation and presentation slides | [link] |
| Trey Patrick | Interactive dashboard and visualizations | [link] |

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

Which of ten major Midwestern metro areas gives a recent business graduate the best combination of salary, job opportunities, and affordable housing?

Most graduates compare job offers by the salary number alone, but a higher offer in an expensive city can leave less money at the end of the month than a lower offer somewhere cheaper. No single public dataset answers this question. We built our own by combining federal wage data, Census housing data, and BEA price indexes at the metro level, then created measures that none of the sources report on their own: salary adjusted for cost of living, rent as a share of salary, salary left after rent, and business jobs per 1,000 residents.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| Bureau of Labor Statistics, Occupational Employment and Wage Statistics (OEWS), May 2024 | https://blsmon1.bls.gov/oes/tables.htm | Web scraping: `rvest` reads the tables page, finds the link to the metro-area ZIP file, and downloads it | One occupation in one metro area | `markdowns/01_acquire.Rmd` |
| U.S. Census Bureau, American Community Survey 2020-2024 5-year estimates (B01003 total population, B25064 median gross rent) | https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/ | Direct download of the pipe-delimited summary files | One geographic area | `markdowns/01_acquire.Rmd` |
| Bureau of Economic Analysis, Regional Price Parities by metro area (table MARPP), 2024 | https://apps.bea.gov/api/data/ | API: `httr2` request with a BEA API key, JSON response | One metro area | `markdowns/01_acquire.Rmd` |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Scrapes the BLS tables page for the May 2024 metro wage file, downloads the Census population and rent files, and pulls 2024 price parities from the BEA API. Saves each source unchanged to `data/raw/`. |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | Filters every source to the 10 metro areas, and the BLS data to 5 business occupations. Converts text columns to numbers, gives every source the same 5-digit metro code (`AREA`), and removes duplicates. |
| 3. Merge | `markdowns/03_merge.Rmd` | Left-joins the Census and BEA data onto the BLS data by `AREA`, checks row counts and unmatched records, and adds five calculated measures. Saves `final_data.csv`. |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Runs 12 rule checks and saves `validation_table.csv`. Builds a one-row-per-city summary (`city_summary.csv`) and a chart of cost-of-living-adjusted salaries. |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: [4.x.x]. Packages: `tidyverse`, `rvest`, `readxl`, `httr2`, `rprojroot`.
2. API keys: create a `.Renviron` file in this folder with these names (values are your own):
   - `BEA_API_KEY=` (free sign-up at https://apps.bea.gov/API/signup/)
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/final_data.csv`
- One row is: one business occupation in one Midwest metro area
- Rows and columns: 50 rows (10 metro areas x 5 occupations) and 18 columns
- Also produced: `data/processed/city_summary.csv`, one row per metro area (10 rows), averaging the five occupations

Metro areas: Chicago, Cincinnati, Cleveland, Columbus, Detroit, Indianapolis, Kansas City, Milwaukee, Minneapolis-St. Paul, and St. Louis.

Occupations: Accountants and Auditors; Financial and Investment Analysts; Management Analysts; Market Research Analysts and Marketing Specialists; Operations Research Analysts.

| Column | Type | Description | Source |
|---|---|---|---|
| `AREA` | character | 5-digit metro area code; the join key | BLS |
| `AREA_TITLE` | character | Metro area name | BLS |
| `OCC_CODE` | character | Standard Occupational Classification code | BLS |
| `OCC_TITLE` | character | Occupation name | BLS |
| `TOT_EMP` | numeric | Number of people employed in the occupation in the metro | BLS |
| `JOBS_1000` | numeric | Jobs in the occupation per 1,000 total jobs in the metro | BLS |
| `LOC_QUOTIENT` | numeric | How concentrated the occupation is in the metro compared with the U.S. (1.0 = national average) | BLS |
| `A_MEAN` | numeric | Mean annual wage ($) | BLS |
| `A_MEDIAN` | numeric | Median annual wage ($) | BLS |
| `A_PCT25` | numeric | 25th-percentile annual wage ($), a rough proxy for entry-level pay | BLS |
| `population` | numeric | Total metro population | Census ACS B01003 |
| `median_rent` | numeric | Median monthly gross rent ($) | Census ACS B25064 |
| `cost_of_living` | numeric | Regional price parity, all items (U.S. average = 100) | BEA |
| `adjusted_salary` | numeric | Median salary adjusted for cost of living: `A_MEDIAN / (cost_of_living / 100)` | Calculated |
| `annual_rent` | numeric | `median_rent * 12` | Calculated |
| `rent_burden_pct` | numeric | Rent as a percent of median salary: `annual_rent / A_MEDIAN * 100` | Calculated |
| `salary_after_rent` | numeric | `A_MEDIAN - annual_rent` | Calculated |
| `jobs_per_1000_residents` | numeric | `TOT_EMP / population * 1000` | Calculated |

## Data Issues and How We Handled Them

- **Numbers stored as text.** The BLS wage and employment columns mix numbers with special codes for values BLS cannot publish (`*` and `**` for suppressed estimates, `#` for wages above the top-coding limit), so they come in as text. We read every BLS column as character and converted the numeric columns with `parse_number()`, treating those codes as missing. None of the 50 rows we kept had a suppressed or top-coded value.
- **Mismatched keys.** Each source identifies metro areas differently: BLS uses `AREA` (`16980`), BEA uses `GeoFips` (`16980`), and Census uses `GEO_ID` (`310M700US16980`). We took the last five characters of the Census `GEO_ID`, renamed every key to `AREA`, and stored it as character in all three files so the joins match exactly.
- **Very large raw files.** The BLS file covers every metro area and occupation in the U.S. (about 150,000 rows), and the Census files cover every geography (over 500,000 rows each). We filtered on metro code and occupation code before merging.
- **Different file formats.** BLS comes as an Excel file inside a ZIP, Census as pipe-delimited `.dat` files, and BEA as JSON from the API. We converted each to a table and saved it as CSV in `data/raw/`.
- **Duplicate records.** We applied `distinct()` to the BLS and BEA data. No duplicates were found.

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| No missing values in any column | 0 | Check passed; no action needed |
| No duplicate city-occupation combinations | 0 | Check passed; no action needed |
| Median salary greater than 0 | 0 | Check passed; no action needed |
| Employment count not negative | 0 | Check passed; no action needed |
| Population greater than 0 | 0 | Check passed; no action needed |
| Median rent greater than 0 | 0 | Check passed; no action needed |
| Cost-of-living index greater than 0 | 0 | Check passed; no action needed |
| Every BLS row matched a Census record | 0 | Check passed; no action needed |
| Every BLS row matched a BEA record | 0 | Check passed; no action needed |
| Exactly 50 rows | 0 | Check passed; no action needed |
| Exactly 10 metro areas | 0 | Check passed; no action needed |
| Exactly 5 occupations | 0 | Check passed; no action needed |

## Limitations

- **Pay is not starting pay.** BLS wages cover everyone in an occupation, not just new graduates, so the median overstates what a recent graduate will earn. The 25th-percentile wage (`A_PCT25`) is included as a rough entry-level proxy.
- **Rent is a metro-wide median.** The Census figure covers all rental units in the metro, not the one-bedroom apartments near downtown that many graduates rent. The 5-year estimates also average 2020 to 2024, so they lag recent rent increases.
- **Cost of living leaves out taxes.** The price parity index covers goods, services, and housing, but not state and local income taxes, which differ across these states.
- **Job counts are not job openings.** `TOT_EMP` measures how many people hold these jobs now, not how many positions are open or how fast a metro is hiring.
- **Limited scope.** We chose 10 large metros and 5 business occupations. Smaller metros (such as Madison, Omaha, or Des Moines) and other business careers (sales, HR, consulting) are not included.
- **Slightly different time periods.** BLS wages are from May 2024, BEA prices from 2024, and Census figures average 2020 to 2024.
- **Money only.** The dataset shows where a salary goes furthest, not quality of life, commute times, or career growth.
