# macro-rates-fx notes, 2026-12-16 (confidence LOW: search returned little same-day coverage)

## Facts
- US Nov retail sales headline 0.0% m/m (consensus 0.0%), $748.7bn, +6.2% y/y; Oct revised up to +0.3%. Single aggregator-snippet source, URL date unverified: [Investing.com/Reuters, 2026-12-16](https://www.investing.com/news/economic-indicators/us-retail-sales-unchanged-in-november-as-expected-5090182)
- US core retail sales (ex autos, gas, building materials, food services) +0.7% vs 0.4% expected; Oct revised to +0.4%. Same single source, and the series definition differs from calendar.json "control group" (consensus 0.4%): [Yahoo Finance, 2026-12-16](https://finance.yahoo.com/economy/articles/us-retail-sales-remain-unchanged-170329393.html)
- UST 2Y reported 4.65% (vs 4.68% Tuesday close) in one report and 4.691% in another; times unclear, treat as unconfirmed, probably pre-US-data: [FXEmpire, 2026-12-16](https://www.fxempire.com/forecasts/article/retail-sales-flat-in-november-as-gold-and-silver-extend-losses-1652910)
- UK Nov CPI 3.6% y/y (unchanged; consensus 3.7%), core 2.8% (consensus 2.9%), services 3.7%. Single source via fetch summary; matches October prints exactly, so verify: [ONS, 2026-12-16](https://www.ons.gov.uk/economy/inflationandpriceindices/bulletins/consumerpriceinflation/november2026)
- Fed hiked to 4.00-4.25% in Dec (second hike of 2026); next FOMC 26-27 Jan 2027: [Unusual Whales, 2026-12-12](https://unusualwhales.com/news/fed-january-hike-odds-rise-2026-12-12)
- January Fed hike odds 74% (up from 66% prior day, 54% a week earlier). This is Kalshi/Polymarket, not CME FedWatch, and predates 16 Dec: [Unusual Whales, 2026-12-12](https://unusualwhales.com/news/fed-january-hike-odds-rise-2026-12-12)
- Previews expect 25bp hikes from ECB (Thu 17 Dec; Reuters poll 73 of 73 economists, per preview), BoE (Thu, to 4.25%) and BoJ (Fri 18 Dec, 1.25% to 1.50%; Kyodo says BoJ told government it plans to hike): [BabyPips, 2026-12-14](https://www.babypips.com/news/headline-boe-ecb-boj-decide-three-hikes-fed-edge-2026-12-14), [The Star, 2026-12-14](https://www.thestar.com.my/business/business-news/2026/12/14/g7-central-banks-set-for-synchronised-rate-hikes)
- Calendar consensus: ECB deposit rate 2.50% to 2.75%; BoE vote 5 hike / 4 hold expected (prior 9 hike) per calendar.json (data feed, not a news source).

## Drivers
- Dollar rally (DXY +0.79%) and US 10Y +5.6bp: no same-day wire explanation found. The plausible link is the 0.7% core retail print beating 0.4% with a flat headline, plus a high January hike probability, but this is my inference and not reported by any source I found.
- Conflict: one report says Treasury yields fell early after weak flash PMIs, while markets.json shows 10Y up 5.6bp on the day, so the selloff came later (likely after the 13:30 UTC data). Unconfirmed.
- GBP/USD -0.70% came on a UK CPI one tick below consensus (if the ONS figure is right), which is dovish for BoE. Unconfirmed causal link.
- EZ/UK/US flash PMIs: actuals not found; one report called the US flash PMI weaker than expected. Single source.

## Watch
- Thu 17 Dec: ECB decision and Lagarde presser (March guidance); BoE decision and vote split (calendar expects 5-4; a 9-0 hike would be hawkish). Hits EUR/USD, GBP/USD, Bund, Gilt 2Y.
- Fri 18 Dec: BoJ decision (1.50% expected) and Ueda presser; USD/JPY (162.13), JGB 10Y. UK retail sales 07:00 UTC (consensus -0.3% m/m).
- Next week: US core PCE (prior 3.3% y/y), UK GDP. Hits UST 2Y, DXY.
- Ongoing: January Fed hike pricing; the DXY driver is Fed-vs-ECB/BoE/BoJ rate gaps narrowing or not.

## Gaps
- Not found: US Fed speakers 16 Dec; CME FedWatch reading for 16 Dec; ECB/BoE/BoJ market-implied pricing (only analyst previews).
- Not found: Bund, Gilt, JGB 10Y levels and bp changes; UST 2Y close; IG/HY spreads (HYG price only, in markets.json).
- Not found: actual EZ/UK/US flash PMI prints; UK PPI/RPI; reliable same-day dollar-rally commentary.
- The retail sales and CPI figures above each rest on one source and should be flagged as such in the wrap.
