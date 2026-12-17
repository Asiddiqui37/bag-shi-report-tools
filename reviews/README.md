# How to compare Shopify reviews when several products share one review widget

One shopper reports a broken clasp. Two product pages display the review. Which item should you inspect before reordering?

[Judge.me product groups](https://judge.me/help/en/articles/8375162-sharing-reviews-across-product-groups) can show reviews across related products. The page where you found a comment may differ from the product the shopper reviewed. Counting by page can hide a real change.

[Open two fictional months as JSON](review-input.json) · [Check the calculated results](review-results.json) · [Read the worked example on Apify](https://apify.com/siddiquiswager/review-complaint-shift-report/examples/find-rising-product-complaints-by-sku)

## A change hidden by the average

| Reviews counted | Earlier month | Later month | Change in quality complaint rate |
| --- | ---: | ---: | ---: |
| Shared pool shown on either page | 5 of 40 | 5 of 40 | 0 percentage points |
| Original product SKU-01 | 1 of 20 | 4 of 20 | +15 percentage points |
| Original product SKU-02 | 4 of 20 | 1 of 20 | −15 percentage points |

The first product rose from **5% to 20%**. The second improved by the same amount. Combining two copies of the shared pool would give 80 rows for 40 unique reviews. A grouped storefront alone does not mean the merchant's own CSV has duplicate rows.

## Prepare two comparable periods

1. Use an authorized [Judge.me export](https://judge.me/help/en/articles/8236266-exporting-reviews) or an existing review file. Keep the same products, sources, time zone, moderation rules and all star ratings across two complete, nonoverlapping periods. Check for caps or missing dates.
2. Deduplicate by review ID locally. Match the original product ID or handle to a stable alias. If using an existing [CleanScrape export](https://apify.com/cleanscrape/shopify-reviews-scraper), inspect `isGroupedReview`, `reviewedProductUrl` and repeated `recordKey` values. Resolve uncertain assignments before comparing.
3. Use a product alias when you cannot verify the specific variant. Keep your mapping private. Remove names, contact details, links, order IDs and other personal information from the text.
4. Fill the `before` and `after` arrays in the [example format](review-input.json). Each period takes 1–1,000 English reviews, with up to 50 aliases across both. For a product with fewer than 20 written reviews in either period, try longer equal periods or read the reviews directly.
5. To compare a batch, replace the complete example input in [Product Review Complaint Trends by SKU](https://apify.com/siddiquiswager/review-complaint-shift-report). Running sends your input to Apify.

## Read the result

The quality count includes one- and two-star reviews with matching terms such as “broken” or “defective”. Divide by reviews at **all** star levels. In `bySku`, look for `hiddenRises`. A rising signal requires at least 20 reviews in each period, at least three matches in the later one and an increase of at least two percentage points.

Read the four recent comments for SKU-01 before making a decision. A cracked case and a broken clasp may have different causes. Keyword matches can miss context. Keep the same aliases when you repeat the check after another full period.

**Cost.** Reading this guide and the examples is free. Bag Shi publishes the optional report and may earn from paid runs. A completed report costs **$0.15**, even for a sample or no findings. Check current pricing before running. Any separate data collection service has its own charges.

[Back to the report tools](../README.md)
