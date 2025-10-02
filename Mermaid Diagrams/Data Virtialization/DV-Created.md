```mermaid
flowchart TB
  subgraph Ingestion & Control Plane
    SSF["EventBridge schedule\nor webhook trigger"] --> SFN["Step Functions\nOrchestration"]
    SFN --> L1[Lambda: Call Vendor API]
    L1 --> S3L["S3 Raw (immutable)\npartitioned by date/version"]
    S3L --> GQ["Glue/EMR/Spark: DQ checks\n(Great Expectations/Deequ)"]
    GQ -->|pass| CUR["S3 Curated (Iceberg/Hudi/Delta)"]
    GQ -->|fail| QTZ[Quarantine S3 + SNS alert]
    CUR --> IDX[DynamoDB/Glue Catalog\nversion index & pointers]
    IDX --> APP[AppConfig/Parameter Store\n'current' version]
  end

  subgraph "Serving Plane (Internal Facade)"
    APIGW["API Gateway (HTTP)\n+ WAF + Cache"] --> L2["Lambda: Read Store"]
    L2 -->|low-latency| DDB[DynamoDB Materialized Views]
    L2 -->|analytical| CUR2["S3 Curated (Iceberg/Hudi/Delta)"]
  end

  subgraph Observability & Governance
    CUR3[Lake Formation\nRow/Col permissions]
    CW[CloudWatch Logs/Alarms\nX-Ray tracing]
    AUD["Catalog/Lineage\n(Glue + OpenLineage)"]
  end

  CUR --- CUR2
  CUR --- CUR3
  S3L -.-> AUD
  SFN -.-> CW
```