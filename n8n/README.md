# Three free n8n templates for business reports

Try a complete fictional example without signing into Google or Apify. Each template also checks your own batch before you decide whether to run the optional paid analysis.

| Download a workflow | What to look for in the free example | Optional Apify price |
| --- | --- | ---: |
| [Watchlist](Watchlist.json) | A01 falls $60,000 in price while its asking multiple rises from 4× to 4.5×. | [$0.50 per report](https://apify.com/siddiquiswager/business-watchlist-price-change-report/examples/business-price-cut-cash-flow-multiple) |
| [Shop Ads](Shop-Ads.json) | Four products need a second look. TOTE-01 misses its 20% target with a 12% commission. | [$0.25 per report](https://apify.com/siddiquiswager/shop-ads-commission-margin-check/examples/shop-ads-commission-margin-check-task) |
| [Reviews](Reviews.json) | Quality complaints on SKU-01 rise from 1 in 20 to 4 in 20. The overall rate holds at 12.5%. | [$0.15 per report](https://apify.com/siddiquiswager/review-complaint-shift-report/examples/find-rising-product-complaints-by-sku) |

The workflows are free to download. I publish the linked Apify tools and may earn from paid runs. One completed batch produces one billable report, even with no findings. Hosting and connected services can have their own costs.

## Try one in a minute

1. Open the workflow JSON above and choose **Download raw file** on GitHub. Import only this workflow file. The JSON files in the data folder contain examples.
2. In a new n8n workflow, open the top-right menu, choose **Import from File** and select the downloaded JSON. Inspect the nodes. Leave scheduling and publishing off.
3. Keep **Batch settings** on `EXAMPLE` and `PREVIEW`. Choose **Execute workflow**. The full example output was calculated from fictional inputs in advance. Neither Google nor Apify receives the example.
4. Open **Summary and alerts**. Inspect `alerts` for the priority findings and `report` for the full saved result. The three examples show one, four and one priority alerts respectively.

## Check your own data for free

Start with authorized, sanitized data. Remove customer and seller identities, contact information and confidential details before entering any data into n8n. The workflow has basic checks and cannot reliably detect every private detail. Inputs entered into the editor can become part of the saved workflow. Never publish or re-export a populated workflow.

| Product | Input example | Single-tab sheet example | Expected full example output |
| --- | --- | --- | --- |
| Watchlist | [JSON](data/Watchlist-Input.json) | [CSV](data/Watchlist-Sheet.csv) | [Report](data/Watchlist-Report.json) |
| Shop Ads | [JSON](data/Shop-Ads-Input.json) | [CSV](data/Shop-Ads-Sheet.csv) | [Report](data/Shop-Ads-Report.json) |
| Reviews | [JSON](data/Reviews-Input.json) | [CSV](data/Reviews-Sheet.csv) | [Report](data/Reviews-Report.json) |

**Using JSON.** In the raw JSON editor of **Batch settings**, set `source` to `JSON`. Replace only the empty `input` object with the complete input object. Leave expression mode off. Update `expectedRows` with independent row counts from your export. Keep `mode` at `PREVIEW` and execute the entire workflow. Your preview returns counts and screening checks. A full analysis of your own data is optional.

**Using Google Sheets.** Import the matching CSV into one private tab called `Input`. Replace all example rows and preserve headers. Keep aliases as plain text and monetary amounts as plain numbers. Enter 12 for 12%, without percentage formatting. In **Read one sanitized tab** select your Google Sheets credential and specify the document ID and tab name. Choose `SHEETS` in `source`, keep `input` empty and set the expected counts. Execute in `PREVIEW`. The workflow reads your sheet and combines the rows once. It does not write to the sheet.

- **Watchlist** uses one to 500 rows in each of `previous` and `current`. The sheet’s period column uses those exact labels. Use complete exports, consistent IDs and comparable annual cash flow definitions. A missing cash flow figure prevents comparison of that multiple. The preview counts matches and price cuts.
- **Shop Ads** uses one to 500 products in `rows`. The preview counts proposals above half the standard commission. This comparison alone cannot tell you the affordable rate. Check minimums and eligibility in Seller Center before using a modeled ceiling.
- **Reviews** uses one to 1,000 English reviews each in `before` and `after`. Include all star levels. Provide aliases like `SKU-01` on every row or omit them everywhere. The maximum is 50 aliases across the two periods. The preview checks product coverage and low ratings. Review the original evidence before drawing conclusions.

## Optional paid analysis

1. Verify the price on the linked Apify product. Attach an Apify token through n8n’s **Bearer Auth** credential selector on the HTTP Request node. Never paste credentials into a URL, sheet, JSON field or exported workflow.
2. Confirm that your counts and periods are correct, and that you may send the data to Apify, which stores inputs and results. Keep the input source on `JSON` or `SHEETS`. The built-in example stays blocked from live execution.
3. For a single deliberate run change `sanitized` to `true`, `mode` to `LIVE`, and `confirm` to the matching exact text — `RUN $0.50` for Watchlist, `RUN $0.25` for Shop Ads or `RUN $0.15` for Reviews. Execute the whole workflow once. Immediately restore `PREVIEW` and clear the confirmation.
4. Inspect the output. The request caps the charge at the price above and disables retries. If a timeout, connection failure or unexpected result occurs, inspect [Apify runs](https://console.apify.com/actors/runs) before doing anything else. An incomplete response can still mean the run finished and incurred a charge.

**Each new live execution can bill again.** These starter templates use manual triggers. They do not schedule recurring runs, deduplicate separate purchases or send notifications. For a weekly review, refresh the two dated snapshots and compare them manually. Add persistent duplicate protection before connecting an unattended trigger.

## Verification

Imported inactive and tested on n8n 2.50.14 with no stored credentials. The three example executions matched the saved reports. The JSON and simulated Google Sheets routes returned the same counts. Each optional paid branch sent one correctly capped request to a local test server and returned the expected analysis. Real Google authorization and paid Apify calls were excluded from these checks.

[How to import workflows](https://docs.n8n.io/workflows/export-import/) · [Apify report endpoint and budget cap](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post)
