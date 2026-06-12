# Cloud Targets

## Google AlloyDB

Requires the **AlloyDB Auth Proxy** for secure connections.

```bash
# Start the proxy
./alloydb-auth-proxy "projects/PROJECT/locations/REGION/clusters/CLUSTER/instances/INSTANCE"

# DSN format
postgresql+psycopg2://user:pass@127.0.0.1:5432/postgres
