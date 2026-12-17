# Did the price cut actually lower the cash flow multiple?

A fictional business drops from $600,000 to $540,000. At the old annual cash flow of $150,000 the new price would be 3.6 times cash flow. But reported cash flow also falls to $120,000. That makes the new price 4.5 times cash flow, up from 4.0. Each dollar of annual cash flow now costs **12.5% more**.

Check that both figures cover comparable periods and use the same definition. The example compares reported numbers. It cannot determine fair value or explain why cash flow changed.

## Try this in Chrome for free

1. Extract the ZIP. Open **Watchlist-Preview.html** in Chrome. It works offline.
2. Choose **shahidirfan · JSON** under Export format. Choose **Try sample files**. Two listings match across the files. Only one has cash flow in both periods.
3. Open **Inspect the JSON**. Notice how the same alias follows the same listing even though the row order changes. The files contain fictional numbers.
4. To try the file controls, clear the sample and select the two included JSON files. Their dates are November 2 and 9, 2026, respectively. Each has two listings. Confirm the accounting basis, then check the files. Save your private map if you need to identify the aliases later.

[Reading the public example and FAQ](https://apify.com/siddiquiswager/business-watchlist-price-change-report/examples/business-price-cut-cash-flow-multiple) is also free. Bag Shi publishes the optional [Apify report](https://apify.com/siddiquiswager/business-watchlist-price-change-report) and may earn from paid runs. A completed batch costs **$0.50** at the price checked December 16, 2026, even with sample data or no findings. Confirm the price before running. Preparing inputs here does not start a purchase.

## Prepare your own exports

Use existing, authorized datasets. No new data collection is needed. Check that both were complete, with identical coverage and filters, then record each export date and dataset item count. A full export of an incomplete search still omits listings. Avoid alerts, changed-only feeds, ads and franchise records.

Use [Dataset export](https://docs.apify.com/storage/dataset) in Apify. Select JSON and the fields shown for your provider in the preview. Check the preview for private information, then export. Each file needs a top-level JSON array, up to 500 business records and 16 MB. Export just the necessary fields. Where a field is nested, review the entire parent object first and remove unneeded properties. Keep contact details, private comments, links and names out.

| Independent source | Listing key | Price and annual cash flow | Business check |
| --- | --- | --- | --- |
| [shahidirfan](https://apify.com/shahidirfan/bizbuysell-scraper) | listing_id | price, cash_flow | listing_category is business |
| [parsebird](https://apify.com/parsebird/bizbuysell-scraper) | listing_id | price, cash_flow | listing_category is business |
| [fatihtahta](https://apify.com/fatihtahta/bizbuysell-scraper) | record_id | pricing.asking_price, financials.cash_flow | record_type is business_listing |
| [scrapesage](https://apify.com/scrapesage/bizbuysell-scraper) | listingId | askingPrice, cashFlow | listingType is Established Business, currency is USD |
| [abotapi](https://apify.com/abotapi/bizbuysell-scraper) | id | askingPrice, cashFlow | listingType is established |
| [memo23](https://apify.com/memo23/apify-bizbuysell-cheerio) | listNumber | price, cashFlow | listingTypeId is 40 |

Use one provider per watchlist. Some schemas are identical, so the tool cannot independently verify provenance. These mappings are based on documented examples and were tested with fictional data. They imply no partnership. Source formats and availability can change.

- Use positive numeric USD amounts and comparable annual cash flow. A missing value cannot support a multiple. Verify zero or withheld amounts before proceeding. Never substitute EBITDA, revenue or an old value.
- Save the **private ID map** on your device. It pairs the original listing IDs with random aliases. Search it locally for an alias in the report. Never send this file to Apify or add it to the weekly sheet. Save a fresh map for each watchlist, then use the latest map when adding the next week.
- Only the **report JSON** is for the optional paid comparison. Inspect its values before sending. Amounts can still be commercially sensitive. No names, contact details, source IDs or URLs belong in it. The JSON importer ignores status and description changes. A relisted business may have a new ID.
- When the IDs, asking prices and cash flow are unchanged, skip the purchase.

## Compare week after week

For the next comparison, use last week's later file as the earlier export. Add the newest export, load the prior map under **Returning buyer** and save the updated map after checking. Starting without your previous map creates new aliases. Keep each map with its source files.

The **later CSV** is for the private Watchlist tab described in the n8n kit. Start a fresh baseline for new aliases. Replace the whole tab with one verified snapshot, preserving the date and alias as plain text. The workflow needs recent data. Historical sample files are for offline use.

Choose **Download n8n workflow** at the bottom of the preview for the optional inactive workflow and setup guide. Leave purchases off when testing the built-in fictional demo. For a live week, choose either a manual paid comparison or an automated one to avoid buying the same report twice. Third-party services can have separate fees.
