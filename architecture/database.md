# Database Design & Management

The data layer is **relational + search** with **cache** and **time‑series** for metrics.

## 4.1 Core Databases

| DB                | Engine      | Version | Primary Use         | Notes                                  |
| ----------------- | ----------- | ------- | ------------------- | -------------------------------------- |
| **PostgreSQL**    | RDBMS       | 16.x    | OLTP & OLAP         | ACID, JSONB support                    |
| **Elasticsearch** | Search      | 8.x     | Full‑text search    | Used for product search, blog indexing |
| **Redis**         | In‑memory   | 7.x     | Cache & rate‑limits | Separate cluster                       |
| **TimescaleDB**   | Time‑series | 2.x     | Metrics & logs      | Extension on PostgreSQL                |

## 4.2 Prisma Schema

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String?
  role      UserRole @default(USER)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

enum UserRole {
  USER
  ADMIN
  SUPPORT
}
```

- Prisma manages schema, migrations, and client generation (`npm run prisma:generate`).

## 4.3 Schema Best Practices

- **Normalization** to 3NF for transactional data.
- **Partial indexes** on frequently queried columns (`WHERE deleted_at IS NULL`).
- **Foreign keys** with `ON DELETE CASCADE` for dependent data.
- **Partitioning** on `orders` table by month for efficient analytics.

## 4.4 Search Engine

- **Elasticsearch** stores denormalized product data for instant search.
- Sync via **Debezium** Kafka connector or **Prisma** `prisma-client` hooks (`afterCreate`, `afterUpdate`).

## 4.5 Caching Layer

- **Redis** cluster (3 GB RAM, 3 nodes).
- Cache keys:
    - `product:{id}` – product details.
    - `user:{id}` – user profile.
    - `rate_limit:{userId}` – request counters.

## 4.6 Time‑Series

- **TimescaleDB** (PostgreSQL extension) for application metrics (latency, errors).
- Retention policy:
    - 30 days raw data.
    - 1 year aggregated data (monthly).

## 4.7 Migrations

```bash
# Create migration
npx prisma migrate dev --name add_orders_table

# Apply migration
npx prisma migrate deploy

# Generate client
npx prisma generate
```

## 4.8 Backups & Disaster Recovery

| DB            | Backup                                             | Retention |
| ------------- | -------------------------------------------------- | --------- |
| PostgreSQL    | PITR via WAL archiving (`pg_basebackup` + `wal-g`) | 7 days    |
| Elasticsearch | Snapshot API                                       | 30 days   |
| Redis         | RDB snapshot + AOF                                 | 30 days   |

> **Tip** – Store snapshots in **Google Cloud Storage** or **S3** with server‑side encryption.

## 4.9 Security

- **Network** – Private VPC peering; DB only exposed via internal K8s Services.
- **Encryption** – Transparent data encryption at rest (`pgcrypto`).
- **Access Control** – PostgreSQL roles: `app_ro`, `app_rw`, `app_admin`.
- **Secrets** – DB credentials stored in **Vault**; mounted as env vars via K8s Secrets Store CSI.
