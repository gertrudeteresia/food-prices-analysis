# Recommendations: Kenya Staple Food Price Analysis

These recommendations follow from the results in [findings.md](findings.md). They are based on patterns in the data, not on proven causes, and each one notes how strong the evidence is.

## For households, traders and small businesses

**1. Time potato purchases and stock.**
Wholesale potatoes are cheapest around July and dearest around April, a swing of about 30 points around the yearly average. The dashboard heatmap shows the low point stretching into August. Buying or storing in the cheap months and avoiding the dear ones is where timing pays off most.
*Evidence: strong.*

**2. Do not plan around the calendar for maize and other staples.**
Maize, sorghum, sugar, salt and maize flour show no reliable monthly pattern in this data. Watching the actual price trend is a better guide than assuming a "cheap season".
*Evidence: moderate. Several staples have only 5 years of data.*

**3. Look for ways to buy closer to wholesale.**
At the same market and in the same month, retail maize cost about 40% more than wholesale and retail potatoes about 63% more. Bulk buying, group buying or buying directly from wholesale points could cut costs for businesses, institutions and households that can store food.
*Evidence: consistent direction, but only 48 matched pairs from 4 markets.*

## For planners, county governments and food security agencies

**4. Keep watching markets with unstable prices.**
Kongowea (Mombasa), Makutano and Lomut (West Pokot), Kitengela, Illbissil, Kibuye, Karatina, Wakulima, Eldoret and Kathonzweni had the largest month-to-month swings. These are sensible places to check first when looking for early warning signs.
*Evidence: moderate. Markets with short reporting histories can look more volatile.*

**5. Prepare for sudden national jumps, especially in maize.**
Maize prices jumped about 41% in one month in June 2022, and similar large rises appear in 2008, 2011, 2019 and 2025. Early-warning triggers (for example, a rise of more than 20% in a month across several markets) could prompt a faster response such as releasing stocks or adjusting assistance.
*Evidence: strong that shocks happen; their causes were not tested.*

**6. Review support levels in refugee-camp areas.**
Prices in camp areas sit about 9% above the national median for the same products. Cash or voucher values that assume national prices may fall short in these areas.
*Evidence: moderate. Quick test only; the formal comparison is still to do.*

**7. Look at transport and market access for remote areas.**
Prices rise by about 1.6% for every 100 km from Nairobi. The effect is modest overall, but sugar shows a much larger distance effect (about 12.5% per 100 km). Targeted work on transport costs or local supply for such goods may help.
*Evidence: weak to moderate. Distance may be mixed up with the camp effect.*

**8. Focus on the retail-to-wholesale gap.**
Retail is dearer than wholesale for six of the seven commodities on the dashboard, and the gap is widest for kale (about 204%, indicative only), then maize (white, dry) and Irish potatoes (about 75% each). Policies that improve market access, reduce handling costs or support farmer-to-consumer selling are worth testing where the gap is largest.
*Evidence: consistent direction, but retail and wholesale often come from different markets, so the size of each gap is indicative.*

## For improving the data

**9. Widen and steady the price collection.**
Only 30 of 227 markets have 36 or more months of data, and the typical market reports for about 5 months. Regular reporting from more markets, for more products and with both retail and wholesale prices collected together, would make every result above more dependable. This also applies to counties with no records, which appear grey on the dashboard map and cannot be compared at all.

**10. Keep market naming and location consistent.**
Several markets appear under more than one ID (Garissa, Hola, Lodwar, Kitui and others), and Kitengela (Kajiado) is filed under Nairobi. Fixing these would make market-level comparisons cleaner. Product names need the same care: rice appears under three names (aromatic, standard and imported from Pakistan), so agreeing on one clear product list would make trend tables easier to build and read.

## Next steps for this project

1. **Adjust prices for inflation** so that real price changes can be separated from general inflation.
2. **Finish the extension objectives:** market integration, a formal camp versus non-camp test, and fuel against food prices (only 201 fuel rows are available, so expect limits).
3. **Add rice to the trend results.** It is in the staples list but missing from the trend table because it did not meet the 36+ months of data requirement for core markets. Rice is recorded as three variants (aromatic, standard and imported from Pakistan). Once enough months of data build up, keep aromatic and standard rice as separate rows, because their prices differ a lot, and leave out the Pakistan variant (20 rows), which is too thin to trend. Until then, rice can be shown on all markets only if it is clearly labelled as a different basis from the core-market trends.
4. **Separate the camp and distance effects** with a regression that includes both.
5. **Test the shock explanations** (2008, 2011, 2017, 2022) against outside sources such as weather, global price and exchange rate data.
6. **Keep the dashboard and notebooks in step.** The Tableau Public dashboard is built. It uses retail prices for its headline figures, while the notebooks use each product's most common price type, so re-run the notebook 2025 comparison on retail to confirm it matches the dashboard's −9.4%.