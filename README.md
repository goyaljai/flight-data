# India Daily Context Dataset

[Browse monthly CSVs](data/) · [Collector source](collector/) · [Local usage](#local-usage)

This standalone Python collector publishes monthly `daily_context.csv` files for 15 Indian cities. Each observed city/date has two rows: `morning` at 09:00 IST and `late_afternoon` at 18:00 IST.

## Published data

```text
data/YYYY/MM/daily_context.csv
```

Rows retain `Date` and `City_Code` for daily joins and use `City_Code` plus scheduled `Capture_Timestamp` as the slot key. The CSV contains repeated daily weather/calendar/holiday fields and normalized provider-neutral slot fields: temperature, humidity, precipitation probability, wind speed, weather code, condition text, and `Captured_At`.

The city codes are `BOM`, `DEL`, `BLR`, `HYD`, `MAA`, `CCU`, `PNQ`, `AMD`, `STV`, `VTZ`, `JAI`, `COK`, `IXC`, `IDR`, and `LKO`.

## Sources

Open-Meteo supplies daily historical weather and historical hourly values for the two slot times. SerpAPI supplies live slot observations. Both sources populate the same provider-neutral published columns. Provider provenance remains private in runtime data and logs. Failed live slots retain blank observation fields. No random or fabricated values are inserted.

Calendar weekday/weekend values are generated locally. Indian holidays use `python-holidays` with state subdivisions plus a small set of curated static entries retained from the previous Calendarific enrichment.

## Automation

The VM remains in UTC and cron runs at:

```text
03:30 UTC = 09:00 IST
12:30 UTC = 18:00 IST
```

Each run loads the root-only `SERPAPI_API_KEY`, collects incrementally, keeps the source state in a separate runtime directory, publishes only `data/YYYY/MM/daily_context.csv`, commits changed outputs, and pushes to GitHub. The runtime source state is separate from the Git checkout.

Dates are written through the collection date only. Daily aggregate weather for the current date becomes available on the following run; current-day slot rows are still published immediately. A month rolls over automatically without manual date edits.

## Local usage

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
COLLECTOR_RUNTIME_ROOT=.runtime python -m collector --start 2026-06-01 --end 2026-09-25 --historical-slots
```

API keys are environment variables and must never be committed. Open-Meteo data requires CC BY 4.0 attribution.
