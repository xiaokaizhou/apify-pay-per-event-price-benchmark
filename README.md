# Apify Store pay-per-event price benchmark

**Snapshot date: 2026-12-13** · reproducible JSON of what [our 15 pay-per-event Actors](https://xiaokaizhou.github.io/lumorb-tools-hub/) charge versus the median
price of comparable public Actors on the Apify Store.

> This is a **price snapshot, not a quality claim.** A lower price per unit of output is not the same thing as a
> better Actor. Every number is "USD per 1,000 billed items" as published in each Actor's public Store pricing
> table on 2026-12-13.

## Why

Apify Store pricing pages mix units (per item, per 1,000 items, per 1M characters, per minute). To compare them
we normalized everything to **USD per 1,000 billed items**, reading each Actor's published `PAY_PER_EVENT` tier
table at two points: `FREE` (new-user tier) and `GOLD` (10th+ usage tier, our default price).

## Our Actors vs. the Store median

| Actor | Ours (GOLD, $/1K) | Ours (FREE, $/1K) | Store median $/1K | Below median? |
|---|---|---|---|---|
| [hacker-news-jobs-posts-comments-scraper](https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper) | $0.180 | $0.250 | $1.340 | yes |
| [domain-dns-spf-dmarc-ssl-security-auditor](https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor) | $0.320 | $0.450 | $1.300 | yes |
| [shopify-store-products-prices-scraper](https://apify.com/mr.xiao/shopify-store-products-prices-scraper) | $0.320 | $0.450 | $1.800 | yes |
| [bulk-email-verifier-mx-spf-dmarc](https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc) | $0.350 | $0.490 | $0.700 | yes |
| [evm-token-honeypot-dex-liquidity-scanner](https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner) | $0.360 | $0.500 | $5.500 | yes |
| [remote-jobs-aggregator-remotive-arbeitnow](https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow) | $0.400 | $0.550 | $2.000 | yes |
| [github-repo-contributors-leads-extractor](https://apify.com/mr.xiao/github-repo-contributors-leads-extractor) | $0.490 | $0.600 | $0.680 | yes |
| [sec-edgar-insider-form4-8k-filings-tracker](https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker) | $0.500 | $0.700 | $2.000 | yes |
| [website-email-phone-social-tech-extractor](https://apify.com/mr.xiao/website-email-phone-social-tech-extractor) | $0.580 | $0.800 | $3.500 | yes |
| [ats-jobs-scraper-greenhouse-lever-ashby](https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby) | $0.650 | $0.900 | $1.430 | yes |
| [sec-edgar-xbrl-financials-ratios](https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios) | $1.990 | $2.500 | $2.000 | yes |
| [eu-vies-vat-iban-invoice-validator](https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator) | $2.160 | $3.000 | $4.000 | yes |
| [iso-20022-xml-payment-validator](https://apify.com/mr.xiao/iso-20022-xml-payment-validator) | $2.880 | $4.000 | n/a | no |
| [osv-kev-sbom-supply-chain-auditor](https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor) | $2.880 | $4.000 | $6.000 | yes |
| [ai-agent-x402-mcp-llms-txt-auditor](https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor) | $3.600 | $5.000 | $50.000 | yes |

## Where we are **not** cheaper

1 of 15 measured categories: `iso-20022-validator`.
We publish these as well — see the [dev.to write-up](https://dev.to/xiaokaizhou/15-pay-per-event-scraping-apis-priced-against-the-apify-store-median-including-where-were-not-2l9l) and the comparison table on the [hub page](https://xiaokaizhou.github.io/lumorb-tools-hub/).

## Method

1. `GET https://api.apify.com/v2/store?search=<category keyword>` for each of our 15 categories.
2. Keep the Actor whose Store title/description matches the category intent; record pool size per row
   (`store_pool_size` vs the full `pool_total` in `data/category-competitors.json`).
3. For each Actor in the pool read `currentPricingInfo.pricingInfos[].eventTieredPricingUsd` and convert to
   USD per 1,000 billed items at the `FREE` and `GOLD` tiers.
4. Take median and minimum over the pool. No currency conversion is applied — non-USD rows were dropped rather
   than converted.

Raw data: [`data/our-actors.json`](data/our-actors.json) · [`data/category-medians.json`](data/category-medians.json) ·
[`data/category-competitors.json`](data/category-competitors.json)

## Reproduce

```bash
curl -s "https://api.apify.com/v2/store?username=mr.xiao&limit=50" \
  | jq '.data.items[] | {name, currentPricingInfo}'
curl -s "https://api.apify.com/v2/store?search=email%20verifier&limit=20" \
  | jq '.data.items[].name'
```

## Links

- Hub with all 15 Actors, live prices and the full comparison table: https://xiaokaizhou.github.io/lumorb-tools-hub/
- Long-form write-up, including the comparisons that do not land in our favour: https://dev.to/xiaokaizhou/15-pay-per-event-scraping-apis-priced-against-the-apify-store-median-including-where-were-not-2l9l
- Apify Store profile: https://apify.com/mr.xiao

MIT licensed. Prices change — re-run the steps above for a current view.
