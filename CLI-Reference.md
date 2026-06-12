
---

## CLI-Reference.md

```markdown
# CLI Reference

## schema_export.py

Exports DDL from the source database and converts MSSQL types to PostgreSQL.

| Argument | Required | Description |
|----------|----------|-------------|
| `--source` | Yes | Source database connection string |
| `--target` | Yes | Target platform (`alloydb`, `azure`, `aurora`) |
| `--output` | Yes | Output file for generated SQL |

---

## migrate.py

Runs the full ETL pipeline.

| Argument | Required | Description |
|----------|----------|-------------|
| `--source` | Yes | Source database connection string |
| `--target` | Yes | Target platform |
| `--target-dsn` | Yes | Target database connection string |
| `--batch-size` | No | Rows per batch (default: 1000) |

---

## validate.py

Verifies migration success via row counts and optional checksums.

| Argument | Required | Description |
|----------|----------|-------------|
| `--source` | Yes | Source database connection string |
| `--target-dsn` | Yes | Target database connection string |
| `--checksum` | No | Enable checksum validation |
