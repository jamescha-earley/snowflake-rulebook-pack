# Snowflake Debugging and Performance

## Query Performance

### Query Profile (Snowsight)
Use the Query Profile in Snowsight to identify bottlenecks: spilling to local/remote storage, inefficient joins, partition pruning effectiveness.

### QUERY_HISTORY View

```sql
-- Find slow queries
SELECT query_id, query_text, execution_time, bytes_scanned,
    partitions_scanned, partitions_total
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE execution_time > 60000  -- over 60 seconds
    AND start_time > DATEADD('day', -7, CURRENT_TIMESTAMP())
ORDER BY execution_time DESC
LIMIT 20;
```

### Key Metrics to Check
- **Partitions scanned vs total**: low ratio = good pruning, high = add cluster keys or rewrite WHERE clause
- **Bytes spilled to local/remote storage**: indicates warehouse too small for the query
- **Compilation time**: if high, simplify the query or break into CTEs
- **Queue time**: if high, increase warehouse size or use multi-cluster

### Cluster Key Diagnostics

```sql
-- Check clustering quality
SELECT SYSTEM$CLUSTERING_INFORMATION('my_table', '(event_date, region)');
-- Look for: average_overlaps (lower is better), average_depth (lower is better)
```

## Cost Analysis

### Warehouse Metering

```sql
-- Credit usage by warehouse (last 30 days)
SELECT warehouse_name,
    SUM(credits_used) AS total_credits,
    SUM(credits_used_compute) AS compute_credits,
    SUM(credits_used_cloud_services) AS cloud_credits
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE start_time > DATEADD('day', -30, CURRENT_TIMESTAMP())
GROUP BY warehouse_name
ORDER BY total_credits DESC;
```

### Resource Monitors

```sql
CREATE RESOURCE MONITOR etl_monitor
    WITH CREDIT_QUOTA = 100
    TRIGGERS ON 75 PERCENT DO NOTIFY
             ON 90 PERCENT DO SUSPEND
             ON 100 PERCENT DO SUSPEND_IMMEDIATE;

ALTER WAREHOUSE etl_wh SET RESOURCE_MONITOR = etl_monitor;
```

### Cost per Query

```sql
SELECT query_id, query_text,
    (execution_time / 1000 / 3600) * credits_per_hour AS est_credits
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time > DATEADD('day', -1, CURRENT_TIMESTAMP())
ORDER BY execution_time DESC
LIMIT 10;
```

## Common Error Patterns

### "Object does not exist"
- Check `USE DATABASE/SCHEMA` context or fully qualify names.
- Check role has appropriate grants: `SHOW GRANTS ON TABLE db.schema.table;`
- Check case sensitivity — quoted identifiers are case-sensitive.

### "Numeric value is not recognized"
- Semi-structured VARIANT data not cast properly.
- Fix: `src:field::NUMBER(10,2)` instead of using VARIANT directly.

### Stored Procedure "Invalid identifier"
- Missing colon prefix on variables/parameters in SQL body.
- Fix: `:variable_name` not `variable_name` inside SQL statements.

### "Cannot change column type"
- Snowflake does not support ALTER COLUMN type changes.
- Workaround: recreate table with new schema, COPY data.

### Task Not Running
- Tasks start SUSPENDED — check `ALTER TASK ... RESUME`.
- Check `WHEN` condition: `SYSTEM$STREAM_HAS_DATA()` returns false if stream is empty.
- Check warehouse availability and privileges.

## Dynamic Table Debugging

```sql
-- Check refresh history
SELECT * FROM TABLE(INFORMATION_SCHEMA.DYNAMIC_TABLE_REFRESH_HISTORY(
    NAME => 'my_db.my_schema.my_dt'))
ORDER BY data_timestamp DESC LIMIT 10;

-- Check graph dependencies
SELECT * FROM TABLE(INFORMATION_SCHEMA.DYNAMIC_TABLE_GRAPH_HISTORY())
WHERE name = 'MY_DT';
```

## Cortex AI Debugging

### Token Cost Estimation

```sql
-- Estimate cost before processing a table
SELECT SUM(AI_COUNT_TOKENS('claude-4-sonnet', review_text)) AS total_tokens
FROM reviews;
```

### Use TRY_COMPLETE for Error Handling

```sql
-- Returns NULL on error instead of failing the query
SELECT TRY_COMPLETE('claude-4-sonnet', review_text) AS summary FROM reviews;
```

## Data Pipeline Debugging

### Stream Health

```sql
-- Check if stream has data
SELECT SYSTEM$STREAM_HAS_DATA('my_stream');

-- Check stream offset and staleness
SHOW STREAMS LIKE 'my_stream';
```

### Pipe Health

```sql
-- Check pipe status and load history
SELECT SYSTEM$PIPE_STATUS('my_pipe');
SELECT * FROM TABLE(INFORMATION_SCHEMA.COPY_HISTORY(
    TABLE_NAME => 'raw_events', START_TIME => DATEADD('hour', -24, CURRENT_TIMESTAMP())))
ORDER BY last_load_time DESC;
```
