# Compare hotel rates across seven dates in Google Sheets

Which arrivals deserve a closer look before your next pricing meeting? For a Hua Hin hotel quoting **THB 2,500 for two nights**, the same quote would sit **9.7% above** the sample median on January 18 and **2.6% below** it on January 22. Check comparable rooms and cancellation terms before adjusting a rate.

[Download the free sample CSV](./hua-hin-rates.csv) · [Get the n8n workflow](./hotel-competitors-batch.json) · [Run a live check on Apify](https://apify.com/fancyboeing/google-hotels-price-monitor)

## Hua Hin rate snapshot for hotel managers

Observed December 25, 2026 UTC. The same 20 hotels, two adults, two nights, THB per stay. The sample covers selected hotels with quotes on all seven dates. It does not measure occupancy or the whole market.

| Arrival in 2027 | Lowest | Median | Highest |
|---|---:|---:|---:|
| 2027-01-11 | 1,487 | 2,442.0 | 4,715 |
| 2027-01-15 | 1,487 | 2,411.5 | 5,931 |
| 2027-01-18 | 1,466 | 2,279.5 | 4,716 |
| 2027-01-22 | 1,466 | 2,565.5 | 5,042 |
| 2027-01-29 | 1,466 | 2,565.5 | 7,571 |
| 2027-02-05 | 1,466 | 2,565.5 | 7,862 |
| 2027-02-12 | 1,355 | 2,559.5 | 6,294 |

## Check your own competitors

1. Choose nearby hotels that guests would consider instead of your property. Get their property tokens from the Apify results. For serviced apartments, check that your chosen properties appear on Google Hotels.
2. Import [the comparison workflow](./hotel-competitors-batch.json) into n8n. In **Plan seven stays**, edit the hotel names and tokens together, change the prefix and choose dates. The example checks the next seven Fridays.
3. Create a Google Sheet with a **Rates** tab and [these headers](./Rates.csv). Connect Google Sheets and select the document. Match on key. Store the Apify token in n8n Header Auth as Authorization with a Bearer prefix.
4. Run manually first. Each hotel is compared with the other hotels on the same date. Positive gapPct means above the peer median. REVIEW marks an incomplete date. Missing quotes do not prove that a hotel is sold out.

I maintain the paid [Apify Actor](https://apify.com/fancyboeing/google-hotels-price-monitor/pricing). The sample and workflow are free. A full 140-result run at 1 GB costs about $0.421 at the listed example rates. Each retry is a separate run. Scheduling is off by default.

For AI assistants, use the [Agent Skill](./SKILL.md). For Telegram alerts, see below.

## Google Hotels price alerts for n8n and AI agents

Monitor one trip or a group of competing hotels. The first successful scan saves prices. Later checks compare the same stay and send a Telegram digest only when a reliable price change crosses your threshold.

[Download the n8n workflow](https://raw.githubusercontent.com/Birdbirdbird83/google-hotels-price-monitor/main/hotel-alerts.json) · [Agent Skill](SKILL.md) · [Open the Apify Actor](https://apify.com/fancyboeing/google-hotels-price-monitor) · [Русская инструкция](README-RU.md)

**The workflow and skill are free to download. Live checks use a paid Apify Actor maintained by the author.** At the initial rates a 1 GB run with 30 rows costs $0.091. First observations and unchanged rows count. Four full runs a day for 21 days cost $7.644 before any separate n8n charges. [Check current rates](https://apify.com/fancyboeing/google-hotels-price-monitor/pricing).

## A sample digest

Prague, two adults, January 25–27, 2027. These historical examples show displayed totals in EUR for the whole stay.

| Hotel | Previous | Latest | Change |
| --- | ---: | ---: | ---: |
| Panorama by Verdi Hotels | 109 | 116 | +6.42% |
| Ramada by Wyndham Airport Prague | 175 | 191 | +9.14% |

[See the formatted message](preview.txt). Taxes may be excluded. Booking conditions, room types and providers can differ.

## Import into n8n

1. Download hotel-alerts.json and select **Import from File** in a new workflow.
2. In **Choose stay**, set your destination, nights, adults, currency and threshold. Set checkIn to a future YYYY-MM-DD date. A blank date fixes arrival 21 days after the first good scan. Keep a unique monitorId for each stay.
3. In **Check Google Hotels**, select a Header Auth credential. Use the name Authorization and the value Bearer followed by a space and your Apify token. Keep secrets in n8n Credentials.
4. In **Telegram digest**, select a Telegram API credential and replace REPLACE_WITH_CHAT_ID. Start the bot in your chat first.
5. Run **Manual check** to establish a baseline. Run again with the same settings. A quiet run sends nothing. Review failures in Apify before retrying.
6. Activate the workflow only when you want a paid check every six hours. Stop it before arrival. Avoid running two schedules with the same monitor ID.

The template is inactive on import. It requests 1 GB and sets a $0.10 per-run cap. Review both the cap and row limit before increasing the volume. No cloud scraping source or credentials are included.

## Use with an agent

Copy [SKILL.md](SKILL.md) into a folder named google-hotels-price-monitor in your agent's skills directory. For Codex, place it under ~/.codex/skills/google-hotels-price-monitor/. Use an authorized Apify connection for live checks.

> Review my saved hotel results. List only reliable drops, include both stay totals and warn me if taxes are unconfirmed. Do not start a paid run.

> Check up to 10 hotels in Prague for two adults for the weekend I specify. Use EUR, a 5% threshold and a $0.04 limit for one run. Do not schedule repeats.

## Monitoring rules

Copy propertyToken values from a city scan into body.propertyTokens in **Choose stay** for a watchlist of up to 30 hotels. Use a fresh ID for a new watchlist, date, location, guest count, currency, price basis or limit. The threshold can change between checks.

If overlap falls below 80% or the scan contains conflicts or failed tiles, the workflow stops without sending a price alert. Inspect RUN_SUMMARY in Apify. A missing hotel does not establish a sellout. If delivery fails, recover the original ALERTS record before triggering another paid scan.

The Actor was tested in Apify Cloud. Formatting and filtering were tested with saved scan data. Live Telegram delivery depends on your credentials and has not been tested by the author.
