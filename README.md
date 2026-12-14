# Kenya Staple Food Price Analysis (2006–2026)

[![Tableau Dashboard](https://img.shields.io/badge/Tableau-View%20Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/views/kenya_staple_food_price_analysis/Dashboard1)

![Dashboard preview](<reports/figures/Dashboard.png>)

How have the prices of Kenya's staple foods changed over 20 years, and where and when do households face the highest and most unstable prices?

## At a glance

- **Problem:** Kenyan households face food prices that vary by staple, county and season. Where and when are prices highest and least stable, and who pays the most extra?
- **Data:** 20 years of WFP market prices (2006–2026), 227 markets in 27 counties.
- **Approach:** cleaned and explored the data in Python (pandas, SciPy), then built an interactive Tableau dashboard for non-technical readers.
- **Key findings:** most staples got cheaper in 2025 (retail median about −9.4%); only potatoes show a strong seasonal pattern (dearest around April, cheapest in July to August); retail is dearer than wholesale for six of seven commodities compared.
- **Dashboard:** summary cards, a county price map, price trends, seasonality, a staple ranking and a retail vs wholesale gap chart, with commodity and price type selectors. [View it on Tableau Public](https://public.tableau.com/views/kenya_staple_food_price_analysis/Dashboard1).

## Project summary

This project cleans a Kenya food price dataset (WFP market prices merged with market location data), explores it in Python, and presents the main results in an interactive Tableau Public dashboard.

The analysis looks at long-run trends, seasonality, regional differences, price swings, retail versus wholesale prices, price shocks and the effect of distance from Nairobi and Mombasa. The dashboard lets a non-technical reader pick a staple and a price type and see average prices, how prices differ by county, how a price has moved over time, and how much more retail costs than wholesale.

**Related documents:** [findings.md](findings.md) | [recommendations.md](recommendations.md)

**Dashboard:** [View on Tableau Public](https://public.tableau.com/views/kenya_staple_food_price_analysis/Dashboard1)

---

## Questions this project answers

1. How have staple prices changed over time (KES per kg)?
2. Which months are the cheapest and the most expensive?
3. Do prices differ across regions and counties?
4. Which markets have the most unstable prices?
5. How much more do shoppers pay at retail than at wholesale?
6. When did major price shocks happen?
7. Do prices rise further away from Nairobi and Mombasa?

**Not yet covered:** market integration (do prices in different markets move together?), a formal camp versus non-camp test, and inflation-adjusted prices. Fuel prices against food prices could not be tested nationally (see [Limitations](#limitations)).

## The data

| Item | Detail |
|---|---|
| Source | WFP food prices for Kenya, merged with market location data: [Humanitarian Data Exchange](https://data.humdata.org/dataset/wfp-food-prices-for-kenya/resource/517ee1bf-2437-4f8c-aa1b-cb9925b9d437) |
| Period | January 2006 to October 2026 |
| Size | 29,298 raw rows; 29,097 food rows after fuel was split out |
| Coverage | 227 markets in 27 counties |
| Price types | Retail (68%) and wholesale (32%) |
| Currency | Kenya shillings (KES), with US dollar prices kept for comparison |
| Fuel | 201 rows split out: Nairobi only, retail only, July 2014 to December 2020. Not used in the analysis. |
| Map | County boundaries from `adm1_counties.geojson`, used in the dashboard map |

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

**Dashboard: [`kenya_staple_food_price_analysis`](https://public.tableau.com/views/kenya_staple_food_price_analysis/Dashboard1)**

- Built on the cleaned food price file and the county boundary file
- Uses a Commodity selector and a Price type selector (retail by default), so the headline cards, ranking, map and other charts follow the choice the reader makes
- Counties with no price records stay on the map and are shown in grey, so the map always looks complete

## Headline results

- Staple prices in shillings rose steadily: maize about 2.5 times higher between 2006 and 2026, beans about 2.8 times, potatoes (wholesale) over 5 times.
- Potato prices have a clear seasonal pattern (cheapest in July, dearest in April). Maize and most other staples do not show a reliable one in this data.
- Regional differences are small overall. Refugee-camp areas are about 9% dearer than the national median for the same product.
- At the same market and in the same month, retail maize cost about 40% more than wholesale, and retail potatoes about 63% more (small sample).
- Sudden national jumps are rare but large, for example maize rose about 41% in one month in June 2022.
- Most staples were cheaper in 2025 than in 2024. On the dashboard, the median change across retail price series was about **−9.4%** (wholesale series: about −4.9%). The pooled figures in [findings.md](findings.md) range from −2.5% to −7.0% depending on the method, so the size of the fall should be read as indicative and not as a precise national figure.
- On the default retail view, sugar is the priciest staple (about KES 154/kg), salt the cheapest (about KES 50/kg), and the average of the staples' median prices is about KES 97/kg.

See [findings.md](findings.md) for the full results and caveats, and [recommendations.md](recommendations.md) for what they suggest.

## How to read the dashboard

All headline figures use **retail prices with outliers excluded** unless stated otherwise.

### Summary cards

| Card | What it shows |
|---|---|
| AVG Staple Price | The average of each staple's median price per kg (about KES 97/kg on the retail view) |
| Priciest Staple | The staple with the highest median price (sugar, about KES 154/kg on the retail view) |
| Cheapest Staple | The staple with the lowest median price (salt, about KES 50/kg on the retail view) |
| Markets covered | How many markets report prices |
| Annual Price Change | Median change in staple prices in the latest complete year (2025) compared with the year before, across price series. About −9.4% for retail and −4.9% for wholesale. Indicative only: it depends on which markets reported. |

### Charts

| Chart | What it shows |
|---|---|
| Annual price change | How average prices changed from year to year |
| Staple food price ranking | Staples ranked by median price per kg |
| Food price seasonality | How prices vary through the year |
| Regional food price comparison | A county map showing which counties pay more or less for the selected staple |
| Retail vs wholesale price gap | How much more shoppers pay at retail than at wholesale, for each commodity |
| Price trend for the selected commodity | Monthly price of the selected staple over time, with retail and wholesale shown as two lines |

### Controls

- **Commodity:** picks the staple shown on the map and the trend chart.
- **Price type:** a single choice, retail (default) or wholesale. It drives the summary cards, ranking, annual change, map and seasonality chart. It does not change the retail vs wholesale chart (which compares both) or the markets covered card. Wholesale data is thinner and ends around 2020 for some staples, so some cards can show fewer staples or no value when wholesale is chosen.
- **Date:** limits the date range on the charts it is applied to.

### Reading the map

Each county is coloured by its price index for the selected staple. The index compares the county's average price with the national average for that staple, so **1.00 is the national average**.

| Legend | Meaning |
|---|---|
| Below 1.00 – Below average | Cheaper than the national average |
| 1.00 – National average | About the same as the national average |
| Above 1.00 – Above average | Dearer than the national average |
| No Records | No price was recorded for that staple, price type and period. This is **not** a price of zero. |

The legend only lists the bands that exist for the selected staple, so a band can disappear when no county falls in it.

### Reading the retail vs wholesale chart

- Markup = (retail − wholesale) ÷ wholesale, averaged over the months where both price types were recorded. Commodities with no overlapping months are left out.
- Retail and wholesale prices may come from different markets, so the chart shows a typical gap between the two price types, not a single trader's profit.
- Wholesale prices are converted to a per-kg price using the sack size recorded in the data (for example, 50 kg for kale). Kale's gap is far above the other commodities, so read it as indicative.
- Aromatic rice is the one commodity where retail is cheaper than wholesale (about 16% lower), based on only a few overlapping months.
- Variants of a product (for example maize, maize (white) and maize (white, dry)) appear as separate bars.
- The figures differ from those in [findings.md](findings.md) because the dashboard averages prices by month across markets, while the findings use matched market-and-month comparisons and national monthly medians.

### Reading the price trend chart

- Gaps in a line mean no price was recorded for that month. They are left as gaps and are not filled in.
- A price type with only a few records appears as separate dots instead of a line.
- The number of markets reporting changes over time, so short-term moves can partly reflect coverage and not only real price changes.

## Repository structure

Suggested layout (the notebooks read data from `../data/`):

```
├── data/
│   ├── raw_merged.csv            # input
│   ├── food_prices_clean.csv     # output of notebook 1
│   ├── fuel_prices.csv           # output of notebook 1
│   ├── cleaning_log.csv          # output of notebook 1
│   └── adm1_counties.geojson     # county boundaries for the dashboard map
├── notebooks/
│   ├── 01_cleaning.ipynb
│   └── 02_eda_seasonality.ipynb
├── reports/figures/              # dashboard screenshots
├── README.md
├── findings.md
└── recommendations.md
```

## How to run

```bash
pip install numpy pandas matplotlib seaborn scipy jupyter
```

1. Put `raw_merged.csv` in the `data/` folder.
2. Run `01_cleaning.ipynb` to create the cleaned files.
3. Run `02_eda_seasonality.ipynb` for the analysis.

The dashboard is published on Tableau Public (link at the top of this page). It does not need to be run locally.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter, Tableau Public.

## Limitations

- Prices are in current shillings and are **not adjusted for inflation**.
- Most markets report for only a few months. Trends and seasonality rely on the 30 core markets.
- Several staples (maize flour, wheat flour, sugar, salt) only have data from 2021.
- About a third of prices (34%) are `aggregate` prices built from several observations.
- Hola coordinates are approximate.
- Results show patterns, not causes.
- **Rice is not in the long-run trend table.** Rice did not meet the 36+ months of data requirement used to define the core markets, so it is left out of the core-market trends. It is also recorded as three separate variants (aromatic, standard and imported from Pakistan), which spreads its records thinner. Rice still appears in the dashboard ranking and, for aromatic rice, in the retail vs wholesale chart.
- **Dashboard versus notebooks.** The dashboard's headline figures use retail prices with outliers excluded. The notebooks analyse each product in its most common price type (for example, potatoes in wholesale). Figures such as the 2025 price change and potato seasonality can therefore differ slightly between the two.
- **Uneven market coverage.** The number of markets reporting varies over time and between commodities, so some months have no record for some commodities. These appear as gaps in the dashboard charts and were not filled in. For example, wholesale maize was reported by 8 markets in 2024 but only 4 in 2025, so its apparent rise in 2025 cannot be trusted.
- **Retail vs wholesale gap.** Retail and wholesale prices may come from different markets, so the gap is a typical difference, not a single trader's margin. Kale's gap in particular should be read as indicative.
- **Fuel prices could not be used.** The available fuel price data covers Nairobi only (retail, July 2014 to December 2020), so it cannot show whether fuel costs affect food prices across Kenya or in recent years. A fuel against food chart would only describe one city over five years and could be misread as a national finding, so it was left out of the dashboard.
- **Next step for fuel:** add fuel prices for other major towns and for 2021 onward (for example from the energy regulator's monthly pump price reviews), then test whether fuel costs are associated with regional food prices, allowing for inflation.

## Author

**Gertrude Teresia**

[![GitHub](https://img.shields.io/badge/GitHub-gertrudeteresia-181717?logo=github&logoColor=white)](https://github.com/gertrudeteresia)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gertrude%20Teresia-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gertrude-teresia-52b431237)

[![Tableau Profile](https://img.shields.io/badge/Tableau-My%20Profile-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/gertrude.teresia)