# Apache Ignite SQL Caching - 2.17.0 Setup

This repo includes a configured copy of Apache Ignite 2.17.0 for **SQL query caching** integration.

## ⚠️ Download Dependencies Manually

To reduce repo size, the following files are excluded:
- All  files inside 
- Ignite optional modules like , , and PostgreSQL JDBC drivers

Download and place them under:
```
ignite/libs/
ignite/libs/optional/ignite-indexing/
ignite/libs/postgresql-*.jar
```

## 🔧 Configuration & Startup

1. Configure cache XML: 
2. Start Ignite:
```bash
ignite/bin/ignite.sh ignite/config/cache-config.xml
```

## 🧠 Integration Notes

- Ignite used for query schema caching in a pipeline with Hive, Hudi, Trino, and dbt.
- dbt macro can register table schema.
- Trino warms up cache with query.

## 📦 Directory Structure

- `ignite/config/`: Your XML cache config
- `ignite/libs/`: Place dependencies here
- `ignite/work/`: Temporary runtime data (ignored)
