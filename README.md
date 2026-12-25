# Google Hotels price alerts for n8n and AI agents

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
