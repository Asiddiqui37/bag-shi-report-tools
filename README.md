# Compare BizBuySell exports by price and cash flow

[Watchlist starter](#try-the-free-offline-watchlist-tool) · [TikTok Shop commission worksheet](shop-ads/README.md) · [Shopify review comparison](reviews/README.md) · [Three free n8n workflows](n8n/README.md)

A business just dropped its asking price by **$60,000**. Each dollar of reported annual cash flow now costs **12.5% more**. What changed?

| Fictional listing | Earlier | Later | Change |
| --- | ---: | ---: | ---: |
| Asking price | $600,000 | $540,000 | −10% |
| Annual cash flow | $150,000 | $120,000 | −20% |
| Asking price ÷ annual cash flow | 4.0× | 4.5× | +12.5% |

At the original cash flow, the lower price would have brought the multiple down to **3.6×**. Updating cash flow adds **0.9×**. That more than offsets the 0.4× drop from price alone.

## Try the free offline watchlist tool

[**Download the watchlist starter ZIP**](https://github.com/Asiddiqui37/bag-shi-report-tools/releases/download/watchlist-v1.0.0/Bag-Shi-Watchlist-Starter.zip) · [Read the setup guide](watchlist/START-HERE.md) · [View the source](watchlist/Watchlist-Preview.html)

1. Extract the ZIP and open `Watchlist-Preview.html` in Chrome. The preview runs locally without an account.
2. Choose **shahidirfan · JSON** and **Try sample files**. The two fictional listings change order. The tool matches by ID, and only one has cash flow on both dates.
3. Choose **Inspect the JSON**. Confirm that the same short alias follows each listing. Keep the private alias map on your device. Never post it to GitHub.
4. For your own watchlist, use two complete, authorized exports from one source. If the figures have not changed, skip the report.

The starter accepts prepared CSV or six documented JSON layouts. Use comparable periods, consistent filters and the same definition of annual cash flow. Check missing fields before comparing. The [field guide](watchlist/START-HERE.md#prepare-your-own-exports) covers each layout and the optional inactive n8n workflow.

### Check another pair in a spreadsheet

[Two price cuts · fictional JSON](watchlist/two-price-cuts.json) starts with two listings at $360,000 and annual cash flow of $90,000 each. Both asking prices fall to $324,000.

| Listing | Later cash flow | Formula | New multiple | Earlier multiple |
| --- | ---: | --- | ---: | ---: |
| A | $108,000 | `=324000/108000` | 3.0× | 4.0× |
| B | $72,000 | `=324000/72000` | 4.5× | 4.0× |

The higher multiple tells you which cash flow change to investigate. It cannot explain why cash flow changed, verify a seller’s figures or determine fair value.

## Compare a full watchlist

[Read the worked example on Apify for free](https://apify.com/siddiquiswager/business-watchlist-price-change-report/examples/business-price-cut-cash-flow-multiple). To compare up to 500 listings per snapshot, review the prepared JSON, then replace the entire input in [Business for Sale Price Tracker & Cash Flow Multiples](https://apify.com/siddiquiswager/business-watchlist-price-change-report). Use the report JSON only. The two-price-cut file above is already in report format. A run sends the input to Apify.

**Bag Shi publishes the optional report and may earn from paid runs.** Each completed comparison costs **$0.50**, including samples and reports with no findings. Check the current price before running. Other services can have separate charges. The offline tool never starts an Apify run.

### Next week

Keep the later snapshot and alias map privately. Pair that snapshot with the next complete export. Reuse the same aliases, review any missing records and compare only when the data warrants it. A listing disappearing from a file does not establish a sale.

## More free worksheets and example datasets

Each guide includes fictional JSON inputs and the corresponding results. You can check the examples without opening an account.

| Decision | Free guide | Optional Apify report |
| --- | --- | ---: |
| How much can I spend on ads and keep a 20% margin? | [TikTok Shop affiliate commission and ad cost worksheet](shop-ads/README.md) | $0.25 per completed report |
| Did shared reviews hide a problem with one product? | [Compare Shopify reviews by original product](reviews/README.md) | $0.15 per completed report |

**TikTok Shop sellers.** With a 7.5% commission, a fictional tote meets its target at $6.46 in ad spend per order and falls short at $6.47. [Check all four ad costs](shop-ads/tote-results.json) before rounding the margin.

**Shopify merchants using Judge.me.** Two product pages can display the same reviews. Counting by original product reveals that quality complaints rose from 1 in 20 to 4 in 20 for one design while the total stayed at 5 in 40. [Inspect both months of fictional reviews](reviews/review-input.json).

All examples are fictional. Bag Shi is independent of the marketplaces and data providers mentioned here. Use only data you are allowed to process. Keep real exports, costs, alias maps and credentials off GitHub.
