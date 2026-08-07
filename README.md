# Fragrance Competitor Price Comparison (Weekly)

An [n8n](https://n8n.io) workflow that scrapes fragrance prices from your store and two competitors every week, compares them, writes the results to Google Sheets, and emails you an alert when you're priced higher than the competition.

## What it does

1. **Trigger** — runs every Monday at 9 AM (`Every Monday 9AM1`, Schedule Trigger).
2. **Scrape** — three sources are scraped in parallel via [Apify](https://apify.com) actors:
   - `Run an Actor and get dataset1` — Apify actor run
   - `Puppeteer Scrape Competitors` — Apify Puppeteer actor
   - `Puppeteer Scrape Competitors4` — Apify Puppeteer actor
3. **Merge** — the three scrape results are combined into a single stream (`Merge`).
4. **Compare** — `Build All Comparison Rows` (Code node) does the heavy lifting:
   - Normalizes product data from inconsistent Apify response shapes (arrays, `data`, `results`, `products`, or single objects), with a regex fallback if field names don't match.
   - Fuzzy-matches products across the three sources by name (handles suffixes like "Eau de Parfum", "EDP", etc.).
   - Computes price comparisons (lower/higher/same), the lowest price and source across all three, price difference, and % difference.
   - Flags each product with `needs_action` and an `alert_level` (`HIGH` / `MEDIUM` / `GOOD`).
   - Sorts results so the highest-priority price issues appear first.
5. **Output branches**, run in parallel from the comparison step:
   - **Sheet write** — `Clear Comparison Sheet1` wipes the target Google Sheet tab, then `Write Comparison to Sheet1` appends/updates all rows (via `Aggregate` → `Clear` → `Write`).
   - **Email alert** — `Generate Price Alert Summary1` (Code node) builds a summary, sent via `Send Email Alert1` (Gmail).

## Workflow diagram

```
Every Monday 9AM1
   ├─> Run an Actor and get dataset1  ─┐
   ├─> Puppeteer Scrape Competitors   ─┼─> Merge ─> Build All Comparison Rows ─┬─> Generate Price Alert Summary1 ─> Send Email Alert1
   └─> Puppeteer Scrape Competitors4  ─┘                                       ├─> Write Comparison to Sheet1
                                                                                └─> Aggregate ─> Clear Comparison Sheet1
```

## Requirements

- An n8n instance (self-hosted or cloud)
- [Apify n8n community node](https://www.npmjs.com/package/@apify/n8n-nodes-apify) installed, with:
  - An Apify API credential
  - Actor(s)/tasks configured to scrape the three fragrance retailer sites
- Google Sheets OAuth2 credential with access to your pricing spreadsheet
- Gmail OAuth2 credential for sending alert emails

## Setup

1. Import `Fragrance_Competitor_Price_Comparison__Weekly____FIXED_V3.json` into n8n (**Workflows → Import from File**).
2. Reconnect credentials on each node (they are not exported for security):
   - `Run an Actor and get dataset1`, `Puppeteer Scrape Competitors`, `Puppeteer Scrape Competitors4` → your Apify API credential
   - `Clear Comparison Sheet1`, `Write Comparison to Sheet1` → your Google Sheets OAuth2 credential
   - `Send Email Alert1` → your Gmail OAuth2 credential
3. Update the Google Sheet document ID/URL in `Clear Comparison Sheet1` and `Write Comparison to Sheet1` to point at your own spreadsheet.
4. Update the Apify actor/task IDs on the three scraper nodes to match your own scraping actors.
5. Adjust the schedule trigger if you want a different day/time than Monday 9 AM.
6. Test with **Execute Workflow**, verify the sheet and email output, then activate the workflow.

## Output

**Google Sheet columns** (one row per product):
`product_name`, `my_price`, `fragrance_net_price`, `ny_fragrance_price`, `my_price_num`, `fn_price_num`, `ny_price_num`, `vs_fragrance_net`, `vs_ny_fragrance`, `competitor_comparison`, `lowest_price`, `lowest_source`, `price_difference`, `difference_percent`, `needs_action`, `alert_level`, `scraped_date`, `timestamp`

**Email alert**: a summary of products where you're priced higher than competitors, prioritized by alert level.

## Notes

- The comparison logic is source-agnostic: it detects which retailer a scraped item belongs to by URL substring (`fragrancefocus`, `fragrance.net`, `newyorkfragranceinc`) or an explicit `source` field, so you can repoint the scrapers without touching the matching logic — as long as URLs still contain those identifiers (or you update them in the code).
- Product matching is fuzzy (word overlap + weighted brand-name match) to tolerate naming differences between retailers.
- The workflow is currently set to `active: false` in the exported JSON — activate it in n8n after setup.
