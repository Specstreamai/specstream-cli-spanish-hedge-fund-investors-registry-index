# Spanish Hedge Fund Investors Registry Index CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Spanish Private Fund Investor v2 Directory** (127,120 total rows across Spanish localized private fund investor lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Spanish Hedge Fund Investors Registry Index"
```

## Sample Schema

Columns: `fund_name`, `sec_fund_id`, `strategy`, `adviser`, `adviser_city`, `adviser_state`, `domicile`, `gav_fmt`, `min_inv_fmt`, `auditor`, `administrator`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/es-private-fund-investor-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
