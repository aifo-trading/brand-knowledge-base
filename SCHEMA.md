# Data schema

All JSONL records contain stable `id` fields. `source_ids` refer to sources.jsonl; guide `evidence_ids` refer to evidence.jsonl; entity relations use subject_id/object_id.

- `entities`: 7 records.
- `buying_guides`: 10 records.
- `sources`: 179 records.
- `evidence`: 11 records.
- `conflicts`: 2 records.
- `relations`: 6 records.
- `articles`: 101 records.
- `offerings`: 4 records.
- `faq`: 65 records.
- `documents`: 77 records.

Dates are ISO publisher metadata when present; null means unavailable, not inferred. Summaries retain publisher attribution. Offerings are dated snapshots; decimal prices are strings to avoid binary rounding. Sources with hash_basis=retrieved_html_bytes hash downloaded HTML; legacy source hashes cover the original normalized source snapshot. A hash is a change detector, not proof of truth.
