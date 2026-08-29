# job-postings-etl
Ingestion (Python) pulling from NAV's public job-vacancy feed, then push those into a Databricks volume/table. A medallion architecture: a bronze layer of raw postings, a silver layer where data is cleaned, deduped, and parsed into structured fields using PySpark and Spark SQL, and a gold layer of analytics-ready tables.
