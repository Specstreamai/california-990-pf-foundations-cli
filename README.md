# California 990 PF Private Foundations 2026

Structured zero PII sample of IRS Form 990 PF private foundations and institutional grantmakers headquartered in California, including reported assets, focus areas, locations, and public filing URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **12,697 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (12,697 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/private-fund-investor-lists/private-foundations-in-ca
* **Browse all slices in this family:** https://specstream.ai/data/private-fund-investor-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "stripe" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `entity_name` | Verified field from SpecStream |
| `capital_category` | Verified field from SpecStream |
| `focus_label` | Verified field from SpecStream |
| `sponsor_name` | Verified field from SpecStream |
| `location_label` | Verified field from SpecStream |
| `domicile_label` | Verified field from SpecStream |
| `assets_display` | Verified field from SpecStream |
| `service_provider` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
