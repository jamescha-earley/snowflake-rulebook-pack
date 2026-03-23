# Snowflake Architecture Planning

When planning Snowflake solutions, follow these architectural guidelines.

## Pipeline Architecture

### Decision Framework
- **Batch transformations** → Dynamic Tables (declarative, auto-refresh)
- **CDC with procedural logic** → Streams + Tasks
- **File ingestion from cloud storage** → Snowpipe
- **Low-latency row-level ingestion** → Snowpipe Streaming SDK
- **End-to-end pattern** → Snowpipe → Dynamic Table chain

### Multi-Step Pipeline Design
Chain Dynamic Tables for staged transformations:
1. Raw ingestion (Snowpipe or external tables)
2. Cleaning/validation (Dynamic Table, short lag)
3. Business logic/aggregation (Dynamic Table, moderate lag)
4. Consumption layer (Dynamic Table or materialized view)

Set `TARGET_LAG` progressively: tighter at the top (data freshness), looser at the bottom (cost efficiency).

## Warehouse Strategy

- Separate warehouses per workload: ETL, analytics, data science, Cortex AI.
- Size by query complexity, not data volume. Start X-Small, scale up.
- `AUTO_SUSPEND = 60`, `AUTO_RESUME = TRUE` for cost control.
- Multi-cluster warehouses for concurrency scaling.

## Storage Architecture

- **Transient tables** for staging and temporary data (no Fail-safe, lower storage cost).
- **Zero-copy cloning** for dev/test environments: `CREATE SCHEMA dev CLONE prod;`
- **Iceberg tables** for open-format interoperability with Spark, Flink, Trino.
- **Time Travel** (1-90 days) for point-in-time recovery.

## Data Sharing Architecture

- `CREATE SHARE` for zero-copy cross-account sharing.
- Snowflake Marketplace for data exchange.
- Secure views and secure UDFs for controlling shared data access.

## Schema Design

- Use `snake_case` identifiers consistently.
- Separate databases by environment (raw, staging, analytics).
- Use database roles for fine-grained object-level access control.
- Functional roles: loader → transformer → analyst.

## Cortex AI Architecture

- Use AI Functions (SQL) for batch processing on tables.
- Use REST API (Complete API, Embed API, Agents API) for low-latency interactive apps.
- Use Cortex Search for RAG: search service + AI_COMPLETE for generation.
- Set `PRIMARY KEY` on Cortex Search services for optimized incremental refresh.
- Use dedicated warehouses (no larger than MEDIUM) per search service.

## dbt Project Structure

- Staging models (`stg_*`): rename, type-cast source columns.
- Intermediate models: complex joins, business logic.
- Mart models: final business-facing tables.
- Use `dynamic_table` materialization for streaming/near-real-time marts.
- Use `incremental` for large fact tables.
- Use `copy_grants=true` to avoid permission issues when dbt replaces objects.
