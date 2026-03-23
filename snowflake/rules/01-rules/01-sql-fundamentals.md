# Snowflake SQL Fundamentals

## Architecture

Snowflake separates storage (columnar micro-partitions), compute (elastic virtual warehouses), and services (metadata, security, optimization). This separation means you scale compute independently from storage.

## SQL Coding Standards

- Use `snake_case` for all identifiers (tables, columns, schemas). Avoid double-quoted identifiers — they create case-sensitive names that require constant quoting.
- Use CTEs (`WITH` clauses) for readability over deeply nested subqueries.
- Use `CREATE OR REPLACE` for idempotent DDL in scripts.
- Use `COPY INTO` for bulk loading from stages, not INSERT for large datasets.
- Use `MERGE` for upsert patterns:

```sql
MERGE INTO target t USING source s ON t.id = s.id
WHEN MATCHED THEN UPDATE SET t.name = s.name, t.updated_at = CURRENT_TIMESTAMP()
WHEN NOT MATCHED THEN INSERT (id, name, updated_at) VALUES (s.id, s.name, CURRENT_TIMESTAMP());
```

## Stored Procedures — Colon Prefix

In SQL stored procedures (BEGIN...END blocks), variables and parameters must use colon `:` prefix inside SQL statements. Without the colon, Snowflake treats them as column identifiers and raises "invalid identifier" errors.

```sql
CREATE PROCEDURE my_proc(p_id INT) RETURNS STRING LANGUAGE SQL AS
BEGIN
    LET result STRING;
    SELECT name INTO :result FROM users WHERE id = :p_id;
    RETURN result;
END;
```

## Semi-Structured Data

- Use VARIANT, OBJECT, and ARRAY types for JSON, Avro, Parquet, ORC.
- Access nested fields with colon notation: `src:customer.name::STRING`.
- Always cast extracted values explicitly: `src:price::NUMBER(10,2)`.
- Use LATERAL FLATTEN to unnest arrays:

```sql
SELECT f.value:name::STRING AS name
FROM my_table, LATERAL FLATTEN(input => src:items) f;
```

- Flatten semi-structured into relational columns when data contains dates, numbers as strings, or arrays — enables micro-partition pruning.
- VARIANT null vs SQL NULL: JSON `null` is stored as the string "null". Use `STRIP_NULL_VALUE = TRUE` on load.

## Time Travel and Data Protection

- Time Travel retains historical data (default 1 day, up to 90 on Enterprise+):

```sql
SELECT * FROM my_table AT(TIMESTAMP => '2024-01-15 10:00:00'::TIMESTAMP);
SELECT * FROM my_table BEFORE(STATEMENT => '<query_id>');
```

- Use `UNDROP TABLE/SCHEMA/DATABASE` to recover dropped objects.
- Zero-copy cloning: `CREATE TABLE clone CLONE source;`

## Access Control

- Follow least-privilege RBAC. Use database roles for object-level grants.
- Functional roles: loader (write raw), transformer (read raw, write analytics), analyst (read analytics).
- Use masking policies for PII columns and row access policies for multi-tenant isolation.
- Never hardcode credentials — use environment variables or Snowflake's secrets manager.
