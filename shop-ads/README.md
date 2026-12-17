# TikTok Shop US · How much can you spend on ads and still hit your margin?

For this fictional tote, **$6.46 per order clears a 20% contribution margin. At $6.47 the same commission misses it.** The difference is easy to overlook when a spreadsheet rounds a margin to one decimal place.

[Open the four scenarios as JSON](tote-input.json) · [Check the calculated results](tote-results.json) · [Read the original five-product example on Apify](https://apify.com/siddiquiswager/shop-ads-commission-margin-check/examples/shop-ads-commission-margin-check-task)

## Reproduce it in a spreadsheet

The tote lists for $48. The seller funds a $4 discount and expects a 10% full refund rate. Commission is calculated on retained revenue in this example. The standard commission is 15%. Compare a proposed 12% with a half-rate scenario of 7.5%. Check the actual rate and allowed range in Seller Center. [TikTok Shop US explains the difference between ad spend and affiliate commission](https://seller-us.tiktok.com/university/essay?knowledge_id=7057402168084270&lang=en).

| Cell | Per order placed | Value or formula |
| --- | --- | ---: |
| B2 | Expected retained revenue | `=(48-4)*(1-10%)` |
| B3 | Product, inbound and fulfillment on kept orders | `=(12.50+1.50+6)*(1-10%)` |
| B4 | Platform fee and fixed fee on kept orders | `=B2*7%+0.30*(1-10%)` |
| B5 | Expected unrecovered costs on refunded orders | `=10%*12` |
| B6 | Affiliate commission at 7.5% | `=B2*7.5%` |
| B7 | Required contribution at 20% | `=B2*20%` |
| B8 | Maximum ad cost | `=B2-SUM(B3:B7)` |

Retained revenue averages $39.60 per order. The target contribution is $7.92. That leaves **$6.468** for ads under the 7.5% scenario. Use the unrounded amount to assess the target. On a refund, the $12 loss replaces the costs in B3 and B4. It includes unrecovered inventory, shipping and fees after credits. Ads apply to every order placed.

| Ads per order | Margin at 12% | Margin at 7.5% | Highest commission at two decimal places that clears 20% |
| ---: | ---: | ---: | ---: |
| $5.00 | 19.21% | 23.71% | 11.20% |
| $6.46 | 15.52% | 20.02% | 7.52% |
| $6.47 | 15.49% | 19.99% | 7.49% |
| $6.50 | 15.42% | 19.92% | 7.41% |

## Check your own products

1. Make a private copy of [the JSON](tote-input.json). Replace the fictional rows with a different alias for each product. Use 12 for 12%. Enter ad cost per order placed, including orders that are later refunded.
2. Check fee bases, refunds, fulfillment and commission assumptions against actual settlements. Remove account and customer information.
3. If you want to check a batch, open the [TikTok Shop affiliate commission calculator](https://apify.com/siddiquiswager/shop-ads-commission-margin-check), switch to JSON and replace the entire example input. Running sends your input to Apify. In `exceptions`, compare `max_rate_pct` with the rates actually available to you.
4. Recheck when the discount, ad costs or refund pattern changes.

**Cost.** Reading this guide and the examples is free. Bag Shi publishes the optional calculator and may earn from paid use. A completed report for 1–500 US product rows costs **$0.25**, including samples and batches with no flags. Check current pricing before running.

This model assumes one item per order and no retained commission on full refunds. Contribution excludes fixed overhead and taxes. The calculator does not connect to TikTok, establish seller eligibility, enforce a platform minimum or change settings.

[Back to the report tools](../README.md)
