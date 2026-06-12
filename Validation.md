

`validate.py` compares the source and target databases after migration.

## Methods

1. **Row count** — Confirms identical row counts per table
2. **Checksum** (optional) — Computes a hash of row data to detect content differences

## Validated Results

| Target | Tables | Row Count | Result |
|--------|--------|-----------|--------|
| Google AlloyDB | 1 | src=5, tgt=5 | ✅ PASS |
| Azure SQL | 13 | src=3,308, tgt=3,308 | ✅ PASS |
| Amazon Aurora | 11 | src=3,308, tgt=3,308 | ✅ PASS |
