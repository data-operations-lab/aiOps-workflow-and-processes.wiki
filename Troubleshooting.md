# Troubleshooting

## ODBC driver not found


**Fix:** Install ODBC Driver 17 or 18 for SQL Server and confirm it appears in `odbcinst -q -d`.

---

## AlloyDB connection refused


**Fix:** Ensure the AlloyDB Auth Proxy is running and listening on `127.0.0.1:5432`.

---

## Checksum mismatch

Row counts match but checksums differ.

**Possible causes:**
- Floating-point precision differences between engines
- Timestamp truncation or timezone handling
- Collation or encoding differences

**Next steps:** Inspect a sample of rows to identify the diverging column.
