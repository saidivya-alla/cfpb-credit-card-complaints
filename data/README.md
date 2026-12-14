# Data

Not stored in this repository (file size). To reproduce:

1. Open https://www.consumerfinance.gov/data-research/consumer-complaints/ and choose *Search the data*.
2. Filters: **Product = Credit card**; **Date received = 01/01/2025 – 12/31/2025**.
3. Click **Download data** → *Filtered results* → CSV, and save it to `data/raw/` (create the folder).
4. Expected size: about 90,000 rows (89,978 when downloaded on 13 Dec 2026). CFPB updates records over time, so counts can change slightly.

Field definitions: https://cfpb.github.io/api/ccdb/fields.html
