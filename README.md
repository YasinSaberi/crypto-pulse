# crypto-pulse
Crypto Pulse is an end-to-end data platform that ingests live cryptocurrency market data, lands it in a versioned data lake, transforms it through a governed Medallion Architecture, and serves the result through an orchestrated, tested, monitored BI layer

## Quickstart

```bash
cp .env.example .env   # then fill in real credentials (never commit .env)
docker compose up -d
```

- PostgreSQL is exposed on `localhost:5432`, MinIO API on `:9000` and its console on `:9001`.
- Both services define healthchecks; check them with `docker compose ps`.
- Compose fails fast with a clear message if `POSTGRES_PASSWORD` or `MINIO_ROOT_PASSWORD` are missing, instead of starting with empty credentials.
