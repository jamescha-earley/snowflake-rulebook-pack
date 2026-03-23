# Snowflake Implementation Patterns

## Snowpark Python

### Session Setup

```python
from snowflake.snowpark import Session
import os

session = Session.builder.configs({
    "account": os.environ["SNOWFLAKE_ACCOUNT"],
    "user": os.environ["SNOWFLAKE_USER"],
    "password": os.environ["SNOWFLAKE_PASSWORD"],
    "role": "my_role",
    "warehouse": "my_wh",
    "database": "my_db",
    "schema": "my_schema"
}).create()
```

Never hardcode credentials. Use environment variables or Snowflake's secrets manager.

### DataFrame API

DataFrames are lazy — operations build a query plan, executed on `collect()`/`show()`.

```python
from snowflake.snowpark.functions import col, sum as sum_, when, lit

df = session.table("orders")
result = (
    df.filter(col("status") == "completed")
    .group_by("region")
    .agg(sum_("amount").alias("total_revenue"))
    .sort(col("total_revenue").desc())
)
result.show()  # Executes the query
```

### Scalar UDFs

```python
from snowflake.snowpark.functions import udf
from snowflake.snowpark.types import StringType

@udf(name="classify_tier", replace=True, return_type=StringType())
def classify_tier(amount: float) -> str:
    if amount > 10000: return "enterprise"
    elif amount > 1000: return "business"
    return "starter"
```

### Vectorized UDFs — Use for Batch/ML Workloads

10-100x faster than scalar UDFs. Required for ML inference.

```python
import pandas as pd
from snowflake.snowpark.functions import udf

@udf(name="predict_churn", replace=True, packages=["scikit-learn", "pandas"])
def predict_churn(features: pd.Series) -> pd.Series:
    import pickle, sys
    model = pickle.load(open(sys.path[0] + "/model.pkl", "rb"))
    return pd.Series(model.predict(features.values.reshape(-1, 1)))
```

### UDTFs (Table Functions)

```python
from snowflake.snowpark.functions import udtf
from snowflake.snowpark.types import StructType, StructField, StringType

class Tokenizer:
    def process(self, text: str):
        for token in text.split():
            yield (token,)
```

### Stored Procedures

```python
from snowflake.snowpark.functions import sproc

@sproc(name="daily_etl", replace=True, packages=["snowflake-snowpark-python"])
def daily_etl(session: Session) -> str:
    raw = session.table("raw_events")
    cleaned = raw.filter(raw["event_type"].is_not_null())
    cleaned.write.mode("overwrite").save_as_table("cleaned_events")
    return f"Processed {cleaned.count()} rows"
```

### Anti-Patterns

- Do NOT use `collect()` on large DataFrames — process server-side.
- Do NOT use Python loops over rows — use DataFrame operations or vectorized UDFs.
- Do NOT use scalar UDFs for ML inference — use vectorized UDFs.

## dbt on Snowflake

### Dynamic Table Materialization

```sql
{{ config(
    materialized='dynamic_table',
    snowflake_warehouse='transforming',
    target_lag='1 hour'
) }}

SELECT
    customer_id,
    SUM(amount) AS lifetime_value,
    MAX(order_date) AS last_order_date
FROM {{ ref('stg_orders') }}
GROUP BY 1
```

### Incremental Models

```sql
{{ config(materialized='incremental', unique_key='event_id') }}

SELECT event_id, event_type, user_id, event_timestamp
FROM {{ source('raw', 'events') }}
{% if is_incremental() %}
WHERE event_timestamp > (SELECT MAX(event_timestamp) FROM {{ this }})
{% endif %}
```

### Snowflake-Specific Configs

```sql
-- Transient tables (no Fail-safe, lower storage cost)
{{ config(materialized='table', transient=true) }}

-- Query tags for cost tracking
{{ config(query_tag='finance_team_daily') }}

-- Copy grants — preserve access when dbt replaces objects
{{ config(copy_grants=true) }}

-- Warehouse override per model
{{ config(snowflake_warehouse='large_wh') }}
```

### dbt Anti-Patterns

- Do NOT use `{{ this }}` without `{% if is_incremental() %}` guard.
- Do NOT skip `dbt test` — data quality issues compound downstream.
- Do NOT use `table` materialization for large fact tables — use `incremental` or `dynamic_table`.

## SQL Implementation Patterns

### Bulk Loading

```sql
COPY INTO raw_events FROM @my_stage
    FILE_FORMAT = (TYPE = 'JSON' STRIP_NULL_VALUE = TRUE)
    ON_ERROR = 'CONTINUE';
```

### Window Functions

```sql
SELECT user_id, event_timestamp,
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_timestamp) AS event_seq,
    LAG(event_timestamp) OVER (PARTITION BY user_id ORDER BY event_timestamp) AS prev_event
FROM events;
```

### Temporary and Transient Tables

```sql
-- Temporary: session-scoped, auto-dropped
CREATE TEMPORARY TABLE staging AS SELECT * FROM @stage;

-- Transient: persistent but no Fail-safe (lower storage cost)
CREATE TRANSIENT TABLE etl_staging (...);
```
