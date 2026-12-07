# AI Tool Pricing Index

The entry price of 75 AI tools, in US dollars, each read on the vendor's own pricing page and dated. Maintained by [Neural Minute](https://www.neuralminute.com/), an independent review site for AI tools written for online business owners and creators who pay for their tools themselves.

- Human-readable version: [https://www.neuralminute.com/ai-tool-pricing-index/](https://www.neuralminute.com/ai-tool-pricing-index/)
- Data: [`data/ai-tool-pricing-index.json`](data/ai-tool-pricing-index.json) and [`data/ai-tool-pricing-index.csv`](data/ai-tool-pricing-index.csv)
- Last update: 2026-12-07
- DOI (all versions): [10.5281/zenodo.24944330](https://doi.org/10.5281/zenodo.24944330)

## What "entry price" means

The cheapest paid plan, in US dollars excluding tax, as shown on the vendor's own pricing page on the date in `checked_on`. The `billing` field says how that price is charged:

| `billing` | Meaning |
|---|---|
| `monthly` | Cheapest paid plan, monthly billing |
| `yearly` | The vendor only sells an annual plan |
| `usage` | Pay per use; `price_display` gives the unit price (per token, per second, per image) |
| `free` | No paid plan; `entry_price_usd` is empty |
| `none` | No public price on the vendor's site; `entry_price_usd` is empty |

## Fields

| Field | Meaning |
|---|---|
| `slug` | Stable identifier |
| `tool` | Product name |
| `category` | Neural Minute category |
| `entry_price_usd` | Entry price as a number |
| `price_display` | Price as shown on the site |
| `billing` | Billing period of that price |
| `review_url` | Neural Minute review of the tool |
| `vendor_pricing_url` | Page the price was read on |
| `checked_on` | Date of the reading (YYYY-MM-DD) |

## Categories

- AI chatbots and companions (13)
- AI video (8)
- Ad spy and ecommerce intel (14)
- Build and data (19)
- E-commerce (2)
- SEO and content (1)
- Sales and support (3)
- Social media (4)
- Study and learning (3)
- Voice and productivity (8)

## Updates

Each time a price is read again, `checked_on` changes for that tool. Commit history keeps the earlier readings.

## License and citation

Data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Neural Minute AI Tool Pricing Index" with a link to https://www.neuralminute.com/ai-tool-pricing-index/.

Found a price that changed? Open an issue with the vendor page and the date you read it.
