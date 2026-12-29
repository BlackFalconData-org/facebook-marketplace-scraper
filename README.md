# Facebook Marketplace Scraper

Extract listings from [Facebook Marketplace](https://facebook.com/marketplace) by keyword, category, location or URL, with description, photo gallery, condition and price. Filter by price and radius, and track new and changed items across runs.

**[Facebook Marketplace Scraper on Apify →](https://apify.com/blackfalcondata/facebook-marketplace-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by delivery method, and more.

**Detail enrichment** — Fetch full descriptions, structured metadata for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Optionally include unchanged listings as well as new and changed ones.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Limit the description length per listing to reduce output size.

**Result cap** — Choose how many listings to return. Set to 0 for as many as are available.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare listings across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from Facebook Marketplace on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from Facebook Marketplace.

**Change monitoring**
Use incremental mode to monitor new and changed listings across scheduled runs.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "used bicycle",
  "maxResults": 50,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | What to search for (e.g. "used bicycle", "iphone 15"). Paste a JSON array like ["bike","scooter"] to run several searches in one go. Leave empty only if you turn on "Browse without a query" below — otherwise an empty query is a no-op. |
| `location` | string | — | City or area to search around (e.g. "Seattle, WA", "Austin, Texas"). Paste a JSON array like ["Seattle, WA","Portland, OR","Boise, ID"] to cover several cities in one run — each is searched separately and the results are merged and deduplicated, which is how you cover a region or a whole country. Required unless you provide coordinates below. |
| `maxResults` | integer | `100` | Maximum number of listings to return (0 = as many as available). |
| `startUrls` | array | `[]` | Paste one or more Facebook Marketplace URLs. Build the view you want in your browser (keyword, category, price, condition, recency), copy the URL from the address bar, and paste it here. Both kinds work: keyword searches (`/marketplace/london/search?query=...`) and category pages with no keyword at all (`/marketplace/category/vehicles`, `/marketplace/london/vehicles`). Each URL runs as its own search with its filters, and results from multiple URLs are merged and deduplicated. Listing URLs (`/marketplace/item/...`) also work in a run of listing URLs alone: each listing is scraped from its own page, with full details. Seller profile pages need a Facebook login and are not supported. Takes precedence over Search keyword and the filters below. Tip: Facebook hides the city behind an internal location code in the URL, and category URLs carry no city at all — if a pasted URL has no readable city, also set the Location below, otherwise there is nothing to anchor the search to. The legacy field name `searchUrls` is also accepted. |
| `radiusKm` | integer | `65` | How far around the location to search, in kilometers. |
| `strictRadius` | boolean | `false` | Facebook treats the search radius as a hint, not a limit — a 65 km search routinely returns listings 75 km away. Turn this on to drop listings measured outside your radius. It needs listing detail enabled, since only the item page carries the listing's own coordinates, and it returns fewer results by design. Every record reports its measured `distanceKm` either way, so you can filter yourself instead. |
| `minPrice` | integer | — | Only listings priced at or above this amount (in the marketplace's local currency). |
| `maxPrice` | integer | — | Only listings priced at or below this amount (in the marketplace's local currency). 0 returns free listings only; leave empty for no upper limit. |
| `conditions` | array | `[]` | Only listings in the selected condition(s). Leave empty for any condition. |
| `minYear` | integer | — | Keep only vehicle listings whose title states a model year of at least this. Facebook ignores year on the search feed, so this is applied to the results we collect. Listings whose title does not start with a year (most non-vehicle listings, and some oddly titled cars) are kept, because there is nothing to judge them by. Leave empty for any year. |
| `maxYear` | integer | — | Keep only vehicle listings whose title states a model year of at most this. Works like the "from" year above. Leave empty for no upper limit. |
| `minMileage` | integer | — | Keep only vehicle listings whose odometer is at least this. Use the unit local listings show (miles in the US and UK, km elsewhere). Applied to the results we collect, using the mileage shown on each search result. Listings that show no mileage (non-vehicle listings) are kept. Leave empty for any mileage. |
| `maxMileage` | integer | — | Keep only vehicle listings whose odometer is at most this, for example 100000. Works like the "from" mileage above. Leave empty for no upper limit. |
| `categories` | array | `[]` | Browse one or more Marketplace categories. Each selected category runs as its own search and the results are merged, because Facebook only accepts one category per search. Works with or without a Search keyword: with a keyword it narrows the search to those categories, without one it browses them. Leave empty for all categories. |
| `sortBy` | enum | `"relevance"` | Order the results. `newest` is the one to use for monitoring — it asks Facebook for the most recently listed items first. Sorting by newest needs listing detail enabled, because the listing date only exists on the item page. Results are re-sorted on delivery, so the order holds across the whole run and not just within one page. |
| `availableOnly` | boolean | `true` | Exclude listings already marked sold or pending. On by default — turn it off to include sold items, which is useful for price research. |
| `deliveryMethod` | enum | `"any"` | Restrict to listings offering local pickup, or to those offering shipping. `any` keeps both. |
| `daysSinceListed` | integer | — | Only listings posted within the last N days. Leave empty for any time. |
| `categoryId` | string | — | Optional Facebook Marketplace category ID to restrict results. |
| `strictQueryMatch` | boolean | `false` | Drop listings whose title does not contain every word of your search. Off by default, because Marketplace titles are short: a search like "portable gaming computer" rarely has all three words in one title, so turning this on can empty an otherwise good run. Every result already carries a queryMatchScore (1 means every search word is in the title), so you can filter or sort on relevance yourself without losing results. |
| `excludeKeywords` | array | `[]` | Words or phrases that rule a listing out by its title, for example broken, parts only, case. Not case-sensitive. A single word only matches the whole word (case does not drop showcase); a phrase must appear as written. A dropped listing is skipped before its page is opened and is never charged. Leave empty to keep everything. |
| `browseWithoutQuery` | boolean | `false` | Allow running with an empty search keyword to pull the whole location feed. Results are gathered from every top-level Marketplace category around your Location, so the run is spread across the full marketplace rather than a single keyword. Off by default, because browsing everything returns thousands of unrelated listings. Set Max results deliberately when you turn this on. To browse one category instead of all of them, paste its URL into Start URLs. |
| `includeDetails` | boolean | `true` | Fetch each listing's full description, attributes (condition, type…) and post date. Turn off for faster, cheaper, lighter results. |
| `descriptionMaxLength` | integer | `0` | Truncate descriptions to N characters (0 = no truncation). Useful for AI/agent workflows. |
| `compact` | boolean | `false` | Return only the core fields — ideal for AI agents and MCP workflows. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before output. Reduces payload size. |
| `descriptionFormat` | enum | `"all"` | Choose which representation of the listing description to include. `all` keeps every variant; `text` keeps only the plain text; `html` and `markdown` add that variant next to the plain text. |
| `incrementalMode` | boolean | `false` | Track listings across runs and only return NEW and UPDATED ones since last run. Perfect for monitoring new listings. |
| `newListingsOnly` | boolean | `false` | Return only listings posted since your last run: no price changes, no older listings this search had not shown before. The first run returns the current listings as a starting point. Turns on incremental mode. |
| `stateKey` | string | — | Optional stable identifier for the tracked search. Leave empty to auto-generate from your search inputs. |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also return listings that haven't changed since last run. |
| `notifyOnlyChanges` | boolean | `false` | In incremental mode, only notify for NEW and UPDATED listings. |
| `notificationLimit` | integer | `5` | Maximum listings included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID. Required when a Telegram token is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID. Required when a WhatsApp token is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API access token. Recipient must have messaged the business number within the last 24h. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "14155552671"). |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Works with n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations (Notion, Slack, Google Sheets, Linear…) to receive your results. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team the summary issue is created under, if required. |
| `latitude` | number | — | Optional. Exact latitude to search around — overrides Location. Pair with Longitude. |
| `longitude` | number | — | Optional. Exact longitude to search around. Pair with Latitude. |

---

## Output fields

The full schema lists 58 fields. Output depends on your settings and the data available for each listing.

- `listingId`
- `title`
- `description`
- `priceText`
- `priceValue`
- `priceCurrency`
- `strikethroughPriceText`
- `condition`
- `attributes`
- `category`
- `categoryId`
- `locationText`
- `city`
- `state`
- `latitude`
- `longitude`
- `imageUrl`
- `galleryUrls`
- `postalCode`
- `distanceKm`
- `vehicle`
- `deliveryTypes`
- `isLive`
- `isPending`
- `isSold`
- `publishedAt`
- `publishedAtEpoch`
- `url`
- `portalUrl`
- `searchQuery`
- `queryMatchScore`
- `resolvedLocation`
- `contentQuality`
- `detailFetched`
- `changeType`
- `contactEmails`
- `contactPhones`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`
- `scrapedAt`
- `source`
- `descriptionHtml`
- `descriptionMarkdown`
- `originalPrice`
- `categorySlug`
- `streetAddress`
- `countryCode`
- `videoUrls`
- `walkScore`
- `bikeScore`
- `transitScore`
- `nearbyTransit`
- `sellerName`
- `sellerId`
- `sellerProfilePictureUrl`
- `sellerJoinedAt`
- `sellerBadgeSummary`

---

## Sample output

One object per listing. Example record:

```json
{
  "listingId": "2010635536247684",
  "title": "AVerMedia Live Gamer Portable (C875) -  in Box / Complete",
  "description": "Condition: Used - Like New (Slightly Used)Selling a slightly used AVerMedia Live Gamer Portable (Model C875) capture card. It is in excellent, like-new condition and comes complete…",
  "priceText": "$25",
  "priceValue": 25,
  "priceCurrency": "USD",
  "strikethroughPriceText": "$50",
  "condition": "Used - like new",
  "attributes": [
    "Condition: Used - like new"
  ],
  "category": "Video Games",
  "categoryId": "686977074745292",
  "locationText": "Wichita, Kansas"
}
```

*Truncated — this record has 42 fields. See Output fields for the complete list.*

**[Try Facebook Marketplace Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/facebook-marketplace-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor start | $0.005 |
| Result | $0.0004 |
| Listing details | $0.0006 |
| Listing checked | $0.00002 |

See the [actor on Apify](https://apify.com/blackfalcondata/facebook-marketplace-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape Facebook Marketplace?**
Use this actor on Apify to extract structured data from facebook.com/marketplace. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get Facebook Marketplace data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape Facebook Marketplace?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check Facebook Marketplace's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [DBA Listings Scraper](https://apify.com/blackfalcondata/dba-listings-scraper?fpr=1h3gvi) — Denmark's largest classifieds marketplace
- [FINN.no Torget Scraper](https://apify.com/blackfalcondata/finn-torget-scraper?fpr=1h3gvi) — Norway's largest classifieds marketplace
- [Wallapop Scraper](https://apify.com/blackfalcondata/wallapop-scraper?fpr=1h3gvi) — Spain's Wallapop second-hand listings, cars and sellers

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Facebook Marketplace Scraper](https://apify.com/blackfalcondata/facebook-marketplace-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026-12*
