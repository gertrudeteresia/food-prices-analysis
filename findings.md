# Findings: Kenya Staple Food Price Analysis (2006–2026)

All prices are in Kenya shillings per kg unless stated, and are **not adjusted for inflation**. Trends and seasonality use the 30 "core" markets (36+ months of data). Outlier rows are left out.

## Summary

1. **Prices keep rising.** Every staple with enough data got more expensive. Over about 20 years maize rose roughly 2.5 times, beans 2.8 times and wholesale potatoes over 5 times. 2025 was an exception: most staples were cheaper than in 2024, though the size of the fall depends on the method (see section 2).
2. **Only potatoes have a strong seasonal pattern.** Cheapest in July, dearest in April, with a swing of about 30 points around the yearly average.
3. **Where you live matters less than what you buy.** Most regions sit within a few percent of the national median. The clear exceptions are refugee-camp areas (about 9% higher) and, to a smaller degree, markets far from Nairobi.
4. **Retail costs much more than wholesale** for maize, beans and potatoes, though the like-for-like sample is small.
5. **Big one-month jumps are rare but happen.** The largest was maize in June 2022 (+41%).
6. **Data is thin outside a few markets.** The median market reports for only 5 months, so results rest on a small core group.

---

## 1. Price levels: what things cost

Median price across the cleaned data (outliers removed):

| Group | Examples (median) |
|---|---|
| Most expensive per kg | Goat meat 650, camel meat 600, beef 550 |
| Mid-range per kg | Sugar 154, rice (aromatic) 137, beans 94, wheat flour 100, maize flour 90 |
| Cheapest per kg | Potatoes 50, sorghum 47, maize 44, cabbage 25 |
| Per litre | Vegetable oil 273, milk 133 to 171 |
| Per piece | Bananas 11, kale (bunch) 10, cabbage (head) 58 |

Maize is the most reported product (4,358 rows) and is also among the cheapest per kg.

On the dashboard, the staple ranking uses retail prices with outliers excluded. On that view sugar is the priciest staple (KES 154/kg), salt the cheapest (KES 50/kg), and the average of the staples' median prices is about KES 97/kg. These figures can differ from the table above, which covers every product in the data and uses each product's overall median.

## 2. Long-run trends

First and last yearly median price (years with at least 6 months of data), main price type for each product:

| Staple | Price type | Period | First → last (KES/kg) | Total change | Growth per year (endpoints) | Growth per year (trend line) |
|---|---|---|---|---|---|---|
| Potatoes | Wholesale | 2006–2026 | 16.91 → 90.00 | +432% | 8.7% | 6.0% |
| Sorghum | Wholesale | 2006–2024 | 16.81 → 69.72 | +315% | 8.2% | 7.0% |
| Salt | Retail | 2021–2026 | 50.11 → 70.59 | +41% | 7.1% | 3.8% |
| Wheat flour | Retail | 2021–2026 | 71.02 → 93.76 | +32% | 5.7% | 3.1% |
| Sugar | Retail | 2021–2026 | 114.39 → 149.36 | +31% | 5.5% | 4.5% |
| Beans | Retail | 2006–2026 | 44.00 → 122.32 | +178% | 5.3% | 5.9% |
| Maize flour | Retail | 2021–2026 | 65.39 → 84.00 | +28% | 5.1% | 2.6% |
| Maize | Retail | 2006–2026 | 23.50 → 60.00 | +155% | 4.8% | 3.6% |

- Potatoes and sorghum rose fastest over the long run, though from a low starting price.
- Maize flour, wheat flour, sugar and salt only have data from 2021, so their growth rates cover five years, not twenty. Compare them with the 20-year staples with care.
- The two growth measures differ because one uses only the first and last year and the other fits a line through all months. Where they disagree a lot (potatoes), the endpoints are probably unusual.
- **Rice is not in this table.** Rice is recorded under three variants: rice (aromatic) with 1,079 rows, rice with 759 rows and rice (imported, Pakistan) with 20 rows. Of these 1,858 rows, 1,576 are retail and 282 are wholesale. Rice is left out because it did not meet the 36+ months of data requirement used to define the core markets for trends. Splitting it across variants spreads its records thinner, and the Pakistan variant is too thin to trend anyway. Rice does appear in the 2025 comparison below (retail rice, -14.0%), and the variants should not be merged, because their prices differ a lot.
- The implied exchange rate went from about 72 shillings per US dollar in 2006 to about 129 in 2025. Part of the rise in shilling prices probably reflects a weaker shilling, but this was not tested.

### Latest year: 2025 compared with 2024

Most staples were cheaper in 2025 than in 2024, but the size of the fall depends on how it is measured. 2026 is left out because the year is incomplete.

| Method | Median change, 2025 vs 2024 |
|---|---|
| All markets, all staple series (11) | -5.8% |
| Only series with at least 5 markets in both years (10) | -7.0% |
| Only markets that reported in both years (11) | -2.5% |

- 7 of the 11 staple series (product and price type) were lower in 2025, using either the all-markets or the same-markets method.
- Part of the apparent fall comes from changes in which markets reported. Retail maize falls 13.3% using all markets but only 2.5% using the same markets. Retail wheat flour falls 12.0% against 5.9%.
- Retail rice is the clearest fall (-14.0% under both methods).
- Wholesale maize (+25.0%) and retail sorghum (+33.3%) rose most. Wholesale maize was reported by 8 markets in 2024 but only 4 in 2025, so its rise cannot be trusted. Retail sorghum had 10 markets in 2024 and 12 in 2025, so it is more reliable but still a small base.

**Dashboard figure.** The dashboard's Annual Price Change card reports the median change separately for retail series (about −9.4%) and wholesale series (about −4.9%). These are not directly comparable with the table above, which pools both price types. Both point the same way: most staples were cheaper in 2025, and the exact size of the fall should be read as indicative.

## 3. Seasonality

The seasonal swing is the gap between the dearest and cheapest month, in points of the yearly average price. "Reliable" means the monthly differences passed a statistical test (p below 0.05).

| Staple | Cheapest month | Dearest month | Swing | Reliable? | Years used |
|---|---|---|---|---|---|
| Potatoes (wholesale) | July | April | 30 | Yes (p < 0.01) | 18 |
| Wheat flour | July | February | 9 | Yes (p = 0.03) | 5 |
| Beans | January | June | 8 | Borderline (p = 0.08) | 19 |
| Maize | April | November | 6 | No (p = 0.66) | 20 |
| Sorghum | January | November | 13 | No (p = 0.39) | 16 |
| Maize flour | December | May | 10 | No (p = 0.37) | 5 |
| Salt | May | December | 16 | No (p = 0.88) | 5 |
| Sugar | January | March | 7 | No (p = 0.99) | 5 |

- Potatoes are the one product where timing clearly matters.
- Maize shows the textbook pattern of dearer prices late in the year, but the pattern is not consistent enough across years to count on it.
- Staples with only 5 years of data cannot support firm seasonal conclusions.
- The dashboard heatmap shows monthly price differences by staple. For potatoes it shows the same shape (dearest around April, cheapest in July to August), but its exact percentages depend on the price type selected, so use the table above for the wholesale potato figures.

## 4. Regions and counties

Relative price = price divided by the median for the same product, price type and month. 1.00 is the national median.

| Region | Median relative price | Markets |
|---|---|---|
| Central | 0.92 | 1 |
| Eastern | 0.98 | 46 |
| Coast | 0.99 | 33 |
| Nairobi | 1.00 | 9 |
| Rift Valley | 1.00 | 93 |
| North Eastern | 1.01 | 43 |
| Nyanza | 1.08 | 2 |

- The differences are statistically real (Kruskal-Wallis test), but with this many rows even small gaps show up as significant. In practice, five of seven regions are within 2% of the median.
- Central (1 market) and Nyanza (2 markets) are based on very few markets, so treat them as indicative only.
- Across 23 counties with at least 100 rows, the median relative price runs from 0.92 to 1.16.

### Refugee-camp areas

- Camp areas hold about 30% of all rows (15 camp-area markets).
- Their median relative price is **1.07, against 0.98** for other areas (about 9% higher). Averages show the same gap (1.16 against 1.03).
- This comes from a quick test only. The planned formal comparison (including trends over time) is not in the notebooks yet.

## 5. Volatility by market

Volatility is the typical size of month-to-month price changes, so a higher number means a less predictable price. 39 markets had enough consecutive months to measure.

Most volatile markets (typical monthly swing, as a share of the price):

| Market | Volatility |
|---|---|
| Kongowea (Mombasa) | 0.26 |
| Makutano (West Pokot) | 0.23 |
| Kitengela (Kajiado) | 0.23 |
| Illbissil Food Market (Kajiado) | 0.21 |
| Lomut (West Pokot) | 0.21 |
| Kibuye (Kisumu) | 0.20 |
| Karatina (Nyeri) | 0.20 |
| Wakulima (Nairobi) | 0.19 |
| Eldoret town (Uasin Gishu) | 0.19 |
| Kathonzweni (Makueni) | 0.18 |

- None of the ten most volatile markets is a camp area. The analysis does not explain why these markets swing more, so that is a good question for follow-up.
- Markets that report for longer tend to look slightly less volatile (correlation -0.30, p = 0.07). So some of the ranking may reflect how long a market reported, not how unstable it really is.
- Eldoret is the most reliable entry on the list: it has 974 monthly changes behind its figure.

## 6. Retail versus wholesale

Only 11 products have both price types, and few markets report both at the same time. Two ways of comparing:

**Same market, same month (most reliable, but only 48 pairs from 4 markets)**

| Product | Pairs | Retail premium over wholesale | Retail higher in |
|---|---|---|---|
| Potatoes | 18 | 63% | 89% of pairs |
| Maize | 23 | 40% | 100% of pairs |

**National monthly medians (more months, but markets differ)**

| Product | Months | Median retail premium |
|---|---|---|
| Kale | 9 | 165% |
| Cowpeas | 8 | 71% |
| Maize | 238 | 56% |
| Potatoes | 62 | 34% |
| Beans | 178 | 21% |
| Sorghum | 30 | 6% |
| Rice (aromatic) | 5 | -19% |

- Retail is clearly dearer than wholesale for maize and potatoes in both comparisons.
- Figures based on fewer than about 10 months (kale, cowpeas, rice) are too thin to rely on.
- Simply comparing all retail with all wholesale prices (for example, beans +107%) gives much larger gaps. That method mixes different markets and is overstated, so use the matched figures instead.
- The dashboard's retail vs wholesale chart averages prices by month across markets, so its percentages (for example kale 204%, maize (white, dry) 75%, aromatic rice −16%) differ from both methods above. Retail is dearer in six of the seven commodities it shows; aromatic rice is the exception. Kale's gap is far above the others and should be read as indicative.

## 7. Price shocks

A shock is a month when the typical price change across markets is far outside the product's normal range.

Largest product shocks:

| Month | Product | Change |
|---|---|---|
| June 2022 | Maize | +41% |
| December 2023 | Sorghum | -26% (only 4 markets) |
| May 2023 | Sugar | +24% |
| April 2017 | Sorghum | +26% (only 5 markets) |
| August 2025 | Beans | -23% |
| March 2025 | Maize | +21% |
| September 2025 | Beans | +25% |

- Maize shocks appear repeatedly: 2008, 2011, 2019, 2022 and 2025.
- Across all staples together, the biggest rises were July 2022 (+15%), April 2019 (+14%, every product rose) and April 2011 (+10%). The biggest falls were in 2006, 2009 and 2012.
- 2022 matches the drought and Ukraine-war period marked in the notebook, but this link was not tested and should be checked against outside sources before it is cited.
- The all-staples measure uses only 3 to 4 products per month, so it is rough.

## 8. Distance from Nairobi and Mombasa

Using one value per market (149 markets), prices rise slightly with distance:

- About **+1.6% per 100 km from Nairobi** (clear effect).
- About **+0.5% per 100 km from Mombasa** (weak effect).
- Distance explains about a quarter of the differences between markets (R² = 0.26).
- Results are unchanged when the one market with estimated coordinates is dropped.

The pattern is not the same for every product. Within single products:

| Product | Change per 100 km from nearest hub | Reliable? |
|---|---|---|
| Sugar | +12.5% | Yes |
| Maize flour | -5.2% | Yes |
| Wheat flour | -2.1% | Yes |
| Maize, beans, potatoes, salt, sorghum | between -1% and +1% | No |

Sugar, maize flour and wheat flour each rest on only 12 markets, mostly with data from 2021. Camp areas are often far from the hubs and also dearer, so distance and camp effects may be tangled together. This was not separated out in the analysis.

## 9. Data quality

- The source data was already tidy: no rows were removed for missing values, bad prices or duplicates. The only split was 201 fuel rows.
- 335 rows (1.15%) are flagged as outliers. They cluster in 2021 (3% of that year's rows) and in a few markets such as IFO (Dadaab) sorghum and Kakuma salt.
- 34% of prices are aggregates, and 68 rows (0.2%) have estimated coordinates.
- Coverage grows sharply from 2021, when many new markets, including camp areas, start reporting. This makes early and late years less comparable, which is why the core markets are used for trends.
- Rice is recorded under three product names (aromatic, standard and imported from Pakistan), so it is split into separate groups in the analysis.
- Some markets appear under two IDs with similar names (for example Garissa, Hola, Lodwar). They are kept separate for now and should be reviewed.
- Kitengela (Kajiado) is recorded under the Nairobi region and county. Worth checking against the source.

## Not covered yet

- Market integration (do prices in different markets move together?)
- Formal camp versus non-camp test over time
- Fuel prices leading food prices (only 201 fuel rows are available, so this will be limited)
- Rice in the trend table (rice is in the staples list but did not meet the 36+ months of data requirement for core markets, so it is missing from the results)
- Inflation-adjusted prices

## Limitations

- Patterns only, not causes.
- Some conclusions rest on few markets or few years (flagged above).
- Many prices are in current shillings, so rising prices partly reflect general inflation.
- **Dashboard versus notebooks.** The dashboard's headline figures use retail prices with outliers excluded, while the notebooks analyse each product in its most common price type (for example, potatoes in wholesale). Some figures, such as the 2025 price change, therefore differ between the two. Both are reported above.
- **Fuel prices could not be used.** The available fuel price data covers Nairobi only (retail, July 2014 to December 2020), so it cannot show whether fuel costs affect food prices across Kenya, or in recent years. A fuel vs food chart would only describe one city over five years and could be misread as a national finding, so it was left out of the dashboard.
  - **Next step:** add fuel prices for other major towns and for 2021 onward (for example from the energy regulator's monthly pump price reviews) and test whether fuel costs are associated with regional food prices, allowing for inflation.
- **Uneven market coverage.** The number of markets reporting prices varies over time and between commodities, so some months have no record for some commodities. These appear as gaps in the charts and were not filled in.
- **Retail vs wholesale gap.** Retail and wholesale prices may come from different markets, so the markup chart shows a typical gap between the two, not a single trader's margin. Wholesale prices are converted to per-kg using the recorded sack size, and Kale's gap in particular should be read as indicative.