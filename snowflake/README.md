# Snowflake Pack for rulebook-ai

A comprehensive rulebook-ai pack for Snowflake development. Install once, get consistent AI coding rules across Cursor, Windsurf, Cline, RooCode, KiloCode, Warp, GitHub Copilot, Claude Code, Codex CLI, and Gemini CLI.

## What This Pack Covers

- **SQL Fundamentals** — Naming conventions, CTEs, MERGE, stored procedures, semi-structured data (VARIANT/FLATTEN)
- **Data Pipelines** — Dynamic Tables, Streams+Tasks, Snowpipe, pipeline architecture patterns
- **Cortex AI** — All 14 AI_* functions, Cortex Search for RAG, model selection, cost awareness
- **Snowpark Python** — DataFrame API, scalar vs vectorized UDFs, stored procedures, pandas on Snowflake
- **dbt on Snowflake** — dynamic_table materialization, Snowflake-specific configs, incremental models
- **Performance** — Cluster keys, Search Optimization Service, warehouse sizing, cost management
- **Security** — RBAC, masking policies, credential management

## Installation

```bash
# Via community index (after PR is merged)
rulebook-ai packs add snowflake

# Or directly from GitHub
rulebook-ai packs add github:jamescha-earley/snowflake-rulebook-pack/snowflake
```

Then sync to generate rules for your AI assistants:

```bash
rulebook-ai project sync
# Or for specific assistants:
rulebook-ai project sync --assistant cursor copilot claude-code
```

## Content Source

All content is grounded in [official Snowflake documentation](https://docs.snowflake.com). Created by [Snowflake DevRel](https://github.com/Snowflake-Labs).
