**[Expired Listings Leads Scraper](https://apify.com/dz_omar/expired-listings-leads-scraper?fpr=smcx63)** finds **expired, withdrawn and cancelled MLS listings** in any US state, county, city or ZIP code — with the story behind each one: **how many times the property has been listed, the last agent, list prices, status dates**, plus the owner, mailing address, equity and open loans.

Perfect for **real estate agents**, **brokers**, **investors** and **direct-mail marketers** who prospect sellers whose listing just failed.

## What does Expired Listings Leads Scraper do?

- **Fresh failed listings** — filter by last status (withdrawn, expired, cancelled) and by when the listing ended.
- **Listing history** — how many times the property was listed, first listing date, last agent, last list price and each attempt's status and dates.
- **The owner behind the sign** — owner names, mailing address, years owned and portfolio.
- **Equity and loans** — estimated value and equity, open loans with balance and rate, so you can tell who can afford to price lower.
- **Only new expirations** — schedule it daily and get just the listings that are new or changed.

### What data can you extract from Propwire?

| Category | Fields |
|---|---|
| Listing | last status and date, last list price, listing attempts, first listed date, last agent, each attempt's status, dates, prices and agent |
| Property | address, coordinates, property type, bedrooms, size, year built |
| Owner | owner names and type, mailing address, years owned, owner portfolio |
| Value & loans | estimated value and equity, open loans, total balance, combined loan-to-value, first loan details |

Each result has three parts: `search` and `details` are Propwire's own objects, exactly as returned (original keys and nesting, nothing dropped, renamed or corrected), and `_meta` is what this Actor adds — typed, flat fields read from them (owner, mailing address, loans, foreclosure, tax, listing agent…), data-quality notes, and the source and time. Fields a property does not have are `null`, never invented.

### Why use Expired Listings Leads Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, Google Sheets, webhooks) and **proxy rotation** without managing any infrastructure. A 100-result run costs about **$0.12** on the FREE plan.

## How to scrape Propwire

1. Open Expired Listings Leads Scraper in Apify Console.
2. Pick a **state**, **county**, **city** or **ZIP code**.
3. Choose the **last listing status** and **Listing ended on or after** date (start small: **Maximum results** `25`).
4. Click **Start** and wait for the run to finish.
5. Download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Propwire?

Pay only for what you get. Prices per event by Apify plan:

| Event | FREE | BRONZE | SILVER | GOLD+ |
|---|---|---|---|---|
| Expired listing | $0.0012 | $0.00105 | $0.00095 | $0.00088 |
| Run start (per GB of memory) | $0.002 | $0.002 | $0.0015 | $0.0015 |

- **1,000 expired listings** cost about **$1.20** on FREE and **$0.88** on GOLD (plus the start fee).
- With **only new or changed** turned on, unchanged properties are neither returned nor billed.
- Inputs that cannot be run (a bad link, an address that matches nothing) are never charged. Set **Max cost per run** to cap spending; the Actor stops at the cap and delivers only what was charged.
- Test with `maxItems: 10` first.

## Input and output examples

### Input

```json
{
    "states": [
        "WY"
    ],
    "listingStatuses": [
        "WITHDRAWN",
        "EXPIRED"
    ],
    "statusChangedSince": "2026-09-01",
    "maxItems": 25
}
```

| Input | What it does |
|---|---|
| `listingStatuses` | Withdrawn, expired or cancelled. Leave empty for all. |
| `statusChangedSince` | Keep only listings that ended on or after this date. |
| `monitoringMode` | Only listings that are new or changed since your last run. |

### Output

A real result, `_meta` only (`search` and `details` hold Propwire's own objects and are not repeated here):

```json
{
    "_meta": {
        "property_id": "11032831",
        "url": "https://propwire.com/realestate/3107-Boxelder-Dr/11032831/property-details",
        "address": "3107 Boxelder Dr, Cheyenne, WY, 82001",
        "property_type": "COMMERCIAL",
        "estimated_value": 730755,
        "estimated_equity": 730755,
        "estimated_equity_percent": 100,
        "lead_types": [
            "absentee_owner",
            "free_and_clear",
            "high_equity",
            "mls_failed"
        ],
        "owner_names": [
            "4z2c2g Llc"
        ],
        "owner_types": [
            "COMPANY"
        ],
        "owner_mailing_address": "Po Box 21083, Cheyenne, WY 82003",
        "owner_mailing_differs": true,
        "absentee_owner": true,
        "ownership_years": null,
        "portfolio_properties_owned": 1,
        "loans_active": null,
        "loans_total_balance": null,
        "combined_ltv_percent": null,
        "first_loan_lender": null,
        "first_loan_rate": null,
        "last_sold_date": "2026-05-29",
        "last_sold_price": 723520,
        "tax_billed_amount": 3175.57,
        "mls_status": "EXPIRED",
        "mls_status_date": "2026-09-11",
        "mls_list_price": 0,
        "mls_listing_attempts": 2,
        "mls_first_listed_date": "2025-04-28",
        "mls_last_agent": "T. F.",
        "listing_attempts": [
            {
                "mls_listing_id": 403694586,
                "last_status": "EXPIRED",
                "last_status_date": "2026-09-11",
                "last_list_price": 0,
                "first_list_price": 0,
                "first_listed_date": "2025-09-10",
                "agent": "T. F.",
                "statuses": 2
            },
            {
                "mls_listing_id": 390584451,
                "last_status": "EXPIRED",
                "last_status_date": "2026-05-01",
                "last_list_price": 599000,
                "first_list_price": 599000,
                "first_listed_date": "2025-04-28",
                "agent": "L. M.",
                "statuses": 4
            }
        ],
        "detail_status": "ok",
        "data_notes": [
            "owner_portfolio_details.properties_purchased_last_6_months is a placeholder in the source (\"NEED TO MAP\"), not a value",
            "owner_portfolio_details.properties_purchased_last_12_months is a placeholder in the source (\"NEED TO MAP\"), not a value"
        ],
        "scraped_at": "2026-11-03T09:59:43.126Z",
        "source": "expired_listings_leads_scraper"
    }
}
```

## Other Actors you might need


<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Realtor.com Scraper](https://apify.com/dz_omar/realtor-scraper?fpr=smcx63)** | Sold, Rentals & Risk Data |
| **[Zillow Scraper](https://apify.com/dz_omar/zillow-scraper?fpr=smcx63)** | No Result Cap, Full Photos & Zestimates |
| **[Crexi Scraper](https://apify.com/dz_omar/crexi-scraper?fpr=smcx63)** | Cap Rate, NOI, OM Status & Broker Emails |
| **[Keller Williams Scraper](https://apify.com/dz_omar/kw-scraper?fpr=smcx63)** | kw.com Sale, Rent & Sold Listings |
| **[Rent.com Scraper](https://apify.com/dz_omar/rent-com-scraper?fpr=smcx63)** | Floor Plans, Photos & Availability |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Propwire?

The Actor collects publicly available property-record and listing data. Laws and Propwire's terms of use vary by country and use, and owner names and addresses are personal data in some jurisdictions — check your obligations before you contact owners or build a database. This is not legal advice.

### Do I get the previous agent's phone and email?

The previous agent's **name** is included for every listing attempt. Agent phone and email are published by the listing feed only for active listings, so they are empty here rather than guessed.

### What counts as an expired listing?

A property whose most recent MLS listing ended as expired, withdrawn or cancelled and that is not currently on the market.

### How do I find only fresh expirations?

Set **Listing ended on or after** to a recent date, and use monitoring mode on a schedule to get only listings that are new since the last run.

### Do I need a Propwire account?

No. Everything is collected without a Propwire login, cookies or API key — just tell the Actor what to look for.

### Does it return phone numbers or emails for property owners?

No. Owner contact data from skip tracing is not part of what this Actor collects. You get owner names and types, the **mailing address** and the owner's whole portfolio, which is what direct mail and list-matching need. Listing agents' business phone and email are included on actively listed properties, as the listing publishes them.

### How many expired listings can one run return?

Propwire shows at most 9,999 properties per search, and the Actor reads bigger searches in estimated-value bands. Every result is a full property record, so big pulls take time: in testing on Apify (December 2026), **5,000 expired listings across all of Florida took about 15 minutes** — roughly 1,000 every 3–4 minutes. With the default 1-hour run timeout, that is roughly 15,000 per run; raise the timeout in the run options for more. A run stops shortly before its timeout and keeps everything it delivered, and you pay only for the results delivered. For a big market, you can also run one county or ZIP code at a time.

### Why did my run return fewer results than I asked for?

The search had fewer matches, a filter removed some, a result was already delivered by another of your areas or links, your max cost per run was reached, the run came close to its timeout (it stops a little early so that every charged result is delivered; raise the timeout in the run options for more), or Propwire did not answer part of a very large search ("Finished with gaps" — nothing is charged for that part). The run's status line and log say which, and a run with no results writes a `NO_RESULTS` record that explains why.

### What happens to unmatched addresses or invalid input?

They produce a guidance row that says what was wrong. Nothing is charged for input that could not be run.

### What if Propwire changes its data?

`search` and `details` are passed through exactly as Propwire returns them, so new or renamed fields appear under Propwire's own names — nothing silently turns empty. Source values that are placeholders rather than data (Propwire sends the text `NEED TO MAP` in some portfolio fields) are left untouched and listed in `_meta.data_notes`.

### Can I use it in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, the Apify API and the client libraries for JavaScript and Python.

### What happens if a run is interrupted?

It saves progress and resumes where it left off, without delivering or charging the same result twice.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — processes publicly available property records and listing data.
- **Rate limiting** — respects source-service limits and terms of use.
- **Data protection** — owner names and mailing addresses are public-record data about property owners; you are responsible for using them lawfully (for example under CCPA, GDPR, TCPA and CAN-SPAM, and your local do-not-mail rules).
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Propwire is implied.

---

*Expired Listings Leads Scraper — by FlowExtract API. Turn any website into structured data.*
