```mermaid
flowchart LR
    A["Data Sources<br/>(Core, CRM, Logs, APIs)"] --> B(Ingest<br/>Batch/Streaming)
    B --> C[Data Lake in S3<br/>RAW Data + Encrypted]
    C --> D[Delta/Iceberg<br/>Transactional Tables]
    D --> E(Data Processing Glue/Spark)
    E --> F[Curated Zone<br/>Govern Data]
    F --> G[Consumption BI/AI<br/>Redshift, Athena, QuickSight]
    F --> H[APIs / Microservices<br/>EventBridge, API Gateway]
```