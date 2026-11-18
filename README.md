# Apify actors in n8n: import-ready workflows

Three n8n workflows that run a paid [Apify](https://apify.com) Actor with the official Apify node (`@apify/n8n-nodes-apify`) and append the dataset to Google Sheets. Import the JSON (n8n: Workflows > Import from file), add an Apify credential and a Google Sheets credential, press Execute.

| Workflow | Actor | File |
|---|---|---|
| TikTok trending hashtags, sounds and creators to Google Sheets (Apify) | [johnveds15~tiktok-trending-scraper](https://apify.com/johnveds15/tiktok-trending-scraper) | [tiktok-trending-to-google-sheets.json](workflows/tiktok-trending-to-google-sheets.json) |
| SEC Schedule 13D / 13G activist and 5% stakes to Google Sheets (Apify) | [johnveds15~sec-13d-13g-ownership-stakes](https://apify.com/johnveds15/sec-13d-13g-ownership-stakes) | [sec-13d-13g-stakes-to-google-sheets.json](workflows/sec-13d-13g-stakes-to-google-sheets.json) |
| SEC Form 4 insider-buying clusters to Google Sheets (Apify) | [johnveds15~sec-form4-insider-clusters](https://apify.com/johnveds15/sec-form4-insider-clusters) | [sec-form4-insider-clusters-to-google-sheets.json](workflows/sec-form4-insider-clusters-to-google-sheets.json) |

## TikTok trending hashtags, sounds and creators to Google Sheets (Apify)

Runs the TikTok Trending Scraper Apify Actor on demand or on a schedule and appends every trending hashtag, sound and creator row to a Google Sheet.

Price (Apify pay per event, read from the Apify API on build day):
- Trending item: $0.002 per event

## SEC Schedule 13D / 13G activist and 5% stakes to Google Sheets (Apify)

Runs the SEC 13D Scraper Apify Actor over the latest EDGAR daily indices and appends each ownership-stake record (filer, issuer, percent of class, purpose text) to a Google Sheet.

Price (Apify pay per event, read from the Apify API on build day):
- Schedule 13D/13G filing: $0.001 per event
- Ownership stake record delivered: $0.001 per event
- New Schedule 13D (activist stake) delivered: $0.02 per event

## SEC Form 4 insider-buying clusters to Google Sheets (Apify)

Runs the SEC Form 4 Scraper Apify Actor over the last week of EDGAR filings and appends each insider-buying cluster (several insiders buying the same stock) to a Google Sheet.

Price (Apify pay per event, read from the Apify API on build day):
- Form 4 filing: $0.0004 per event
- Insider cluster detected: $0.02 per event
