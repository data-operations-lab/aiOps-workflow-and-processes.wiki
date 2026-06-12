
---

## Architecture.md

```markdown
# Architecture

The pipeline is split into discrete stages so each component can be tested, swapped, or extended independently.


## Scripts Overview

| File | Purpose |
|------|---------|
| `migrate.py` | Main ETL orchestrator — runs the full pipeline |
| `etl_core.py` | Extract, transform, load engine with retry logic |
| `cloud_targets.py` | Cloud connection factory for all three targets |
| `schema_export.py` | DDL export and MSSQL → PostgreSQL type conversion |
| `validate.py` | Post-migration row count and checksum validation |
