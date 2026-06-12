## 1. Export the schema

python schema_export.py \
  --source "mssql+pyodbc://user:pass@localhost/dbname?driver=ODBC+Driver+17+for+SQL+Server" \
  --target alloydb \
  --output schema.sql
