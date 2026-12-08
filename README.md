# Kenya Staple Food Price Analysis (2006–2026)

How have the prices of Kenya's staple foods changed over 20 years, and where and when do households face the highest and most unstable prices?

This project cleans a Kenya food price dataset (WFP market prices merged with market location data) and explores it in Python. It looks at long-run trends, seasonality, regional differences, price swings, retail versus wholesale prices, price shocks and the effect of distance from Nairobi and Mombasa.

Related documents: [findings.md](findings.md) | [recommendations.md](recommendations.md)

---

## Questions this project answers

1. How have staple prices changed over time (KES per kg)?
2. Which months are the cheapest and the most expensive?
3. Do prices differ across regions and counties?
4. Which markets have the most unstable prices?
5. How much more do shoppers pay at retail than at wholesale?
6. When did major price shocks happen?
7. Do prices rise further away from Nairobi and Mombasa?

Three extra questions were planned but are **not yet covered** in the notebooks: market integration (do prices move together?), a formal camp versus non-camp test, and whether fuel price rises come before food price rises.

## The data

| Item | Detail |
|---|---|
| Source | WFP food prices merged with market data. Link: `[https://data.humdata.org/dataset/wfp-food-prices-for-kenya/resource/517ee1bf-2437-4f8c-aa1b-cb9925b9d437]` |
| Period | January 2006 to October 2026 |
| Size | 29,298 raw rows; 29,097 food rows after fuel was split out |
| Coverage | 227 markets in 27 counties |
| Price types | Retail (68%) and wholesale (32%) |
| Currency | Kenya shillings (KES), with US dollar prices kept for comparison |

Only 30 of the 227 markets have 36 or more months of data. These are called **core markets** and are used for trends and seasonality so the market mix stays steady over time.

## What was done

**Notebook 1: `01_cleaning.ipynb`**
- Standardised column names, data types and text
- Checked for missing values, zero or negative prices, non-KES prices and duplicates (none needed removing)
- Filled in the missing location for the Hola market (68 rows, approximate coordinates, flagged as `geo_imputed`)
- Moved 201 fuel rows into a separate file
- Converted every price to a per-kg or per-litre basis (KES and USD); bananas, cabbage and kale are kept as per-piece prices
- Grouped product variants (for example, white maize and maize into `maize`)
- Added flags: outlier, aggregate price, refugee-camp area, core market, imputed location
- Saved a step-by-step cleaning log

**Notebook 2: `02_eda_seasonality.ipynb`**
- Univariate checks: price distributions, records per commodity, data coverage over time and space, flag shares
- Bivariate checks: trends, calendar month, region, retail versus wholesale, camp versus non-camp, distance to hubs
- Seven objective sections with statistical tests (Kruskal-Wallis, Mann-Whitney, Wilcoxon, Spearman correlation, simple regression)

Outliers (335 rows, 1.15%) are **flagged, not deleted**, and are left out of the price analysis.

## Headline results

- Staple prices in shillings rose steadily: maize about 2.5 times higher between 2006 and 2026, beans about 2.8 times, potatoes (wholesale) over 5 times.
- Potato prices have a clear seasonal pattern (cheapest in July, dearest in April). Maize and most other staples do not show a reliable one in this data.
- Regional differences are small overall. Refugee-camp areas are about 9% dearer than the national median for the same product.
- At the same market and in the same month, retail maize cost about 40% more than wholesale, and retail potatoes about 63% more (small sample).
- Sudden national jumps are rare but large, for example maize rose about 41% in one month in June 2022.

See [FINDINGS.md](FINDINGS.md) for the full results and caveats.

## Repository structure

Suggested layout (the notebooks read data from `../data/`):

```
├── data/
│   ├── raw_merged.csv            # input
│   ├── food_prices_clean.csv     # output of notebook 1
│   ├── fuel_prices.csv           # output of notebook 1
│   └── cleaning_log.csv          # output of notebook 1
├── notebooks/
│   ├── 01_cleaning.ipynb
│   └── 02_eda_seasonality.ipynb
├── README.md
├── FINDINGS.md
└── RECOMMENDATIONS.md
```

## How to run

```bash
pip install numpy pandas matplotlib seaborn scipy jupyter
```

1. Put `raw_merged.csv` in the `data/` folder.
2. Run `01_cleaning.ipynb` to create the cleaned files.
3. Run `02_eda_seasonality.ipynb` for the analysis.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter.

## Limitations

- Prices are in current shillings and are **not adjusted for inflation**.
- Most markets report for only a few months. Trends and seasonality rely on the 30 core markets.
- Several staples (maize flour, wheat flour, sugar, salt) only have data from 2021.
- About a third of prices (34%) are `aggregate` prices built from several observations.
- Hola coordinates are approximate.
- Results show patterns, not causes.

## Author

Gertrude Teresia
GitHub: [github.com/gertrudeteresia](https://github.com/gertrudeteresia) | LinkedIn: [linkedin.com/in/gertrude-teresia-52b431237](https://linkedin.com/in/gertrude-teresia-52b431237)

**Gertrude Teresia** 

[![GitHub](https://img.shields.io/badge/GitHub-gertrudeteresia-181717?logo=github&logoColor=white)](https://github.com/gertrudeteresia)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gertrude%20Teresia-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gertrude-teresia-52b431237)