# YouTubeScraper

Google Apps Script tools for Google Sheets that find YouTube channels on a topic and pull their recent public metrics through the YouTube Data API v3. I built them for fun, to compare small channels in a niche.

## What it does

Opening the sheet adds a **YouTube Api Tools** menu with two commands:

- **Search channels by subject:** asks for a topic, a maximum subscriber count and how many channels to collect, then fills the sheet with each channel's title, ID, subscriber count and niche (from the channel's topic categories).
- **Query channel ids for metrics:** for every channel ID in column B, counts the videos posted in the last month and the last six months, and adds the average and total views, likes and comments over six months. Errors are written per row, so one bad channel doesn't stop the run.

## Files

| File | Purpose |
| --- | --- |
| `scripts/triggers.gs` | Adds the custom menu when the sheet opens |
| `scripts/query_channel.gs` | Channel search, subscriber filter and niche lookup |
| `scripts/metrics_query.gs` | Recent videos and their view, like and comment metrics |
| `scripts/style.gs` | Header and row styling |

## Setup

1. Create a YouTube Data API v3 key in the Google Cloud console.
2. In your Google Sheet, open **Extensions → Apps Script** and add the four files from `scripts/`.
3. Replace `'API_TOKEN'` in `query_channel.gs` with your key. Don't commit the real key.
4. Reload the sheet and use the **YouTube Api Tools** menu.

Each search and metrics call uses YouTube API quota, so large runs may need a higher quota.
