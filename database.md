# SaaS Database Planning & Architecture

A bulletproof database design strategy ensuring scalability, strict tenant isolation, performance, and data safety.

---

## 1. Database Selection
- **Primary Database**: PostgreSQL.
  * *Why*: Relational safety, outstanding support for JSONB (semi-structured data), transactional integrity (ACID), and robust security features (Row-Level Security).
- **ORM / Query Builder**: Prisma, Drizzle ORM, or Kysely.
  * *Recommendation*: **Drizzle ORM** (for SQL-like control, high performance, and type-safety) or **Prisma** (for rapid development and easy schemas).

---

## 2. Multi-Tenancy Isolation Models
Select the correct model based on compliance requirements and budget:

| Strategy | Isolation | Cost | Maintenance Complexity | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Database-per-Tenant** | Maximum | High | High (Migrating 100+ DBs is hard) | Enterprise, Strict HIPAA/GDPR |
| **Schema-per-Tenant** | High | Medium | Medium (Separate schemas in 1 DB) | B2B SaaS, Mid-market |
| **Shared Schema (RLS)** | Logical | Low | Low (Single database, single schema) | Standard B2B/B2C SaaS |

### Recommended: Shared Schema with PostgreSQL Row-Level Security (RLS)
Apply a `tenant_id` column to every workspace-scoped table. Configure RLS policies to prevent tenants from reading/writing other tenants' data:
```sql
ALTER TABLE workspace_data ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON workspace_data
  USING (tenant_id = current_setting('app.current_tenant_id', true));
```

---

## 3. Database Schema Design Patterns
- **Standard Audit Columns**: Every table should contain:
  * `id`: UUIDv4 (or ULID/UUIDv7 for ordered indexing).
  * `created_at`: TIMESTAMP WITH TIME ZONE DEFAULT NOW().
  * `updated_at`: TIMESTAMP WITH TIME ZONE DEFAULT NOW() (with triggers to auto-update).
  * `deleted_at`: TIMESTAMP WITH TIME ZONE (for soft deletes, if required).
- **Indexing Strategy**:
  * Auto-index primary keys and foreign keys.
  * Composite index on `(tenant_id, created_at)` for paginated listings.
  * Partial indexes for active statuses (e.g., index active subscriptions only).

---

## 4. Migrations & Schema Evolution
- **Zero-Downtime Migrations**:
  * Never rename or drop columns directly on a production system.
  * Use the **Expand and Contract pattern**:
    1. Add the new column (nullable/default value).
    2. Write to both old and new columns.
    3. Backfill old data to new column.
    4. Update reader code to use the new column.
    5. Stop writing to the old column and remove it.

---

## 5. Cache Strategy & High Availability
- **Redis Cache Layer**:
  * Cache database queries that are read frequently but updated rarely (e.g., tenant configurations, subscription tiers).
  * Rate-limiting key-value storage.
  * Session storage.
- **Backups & Disaster Recovery**:
  * Daily automated snapshots with 30-day retention.
  * Point-in-Time Recovery (PITR) for transaction log replay.
  * Multi-region read replicas for failover capability.
