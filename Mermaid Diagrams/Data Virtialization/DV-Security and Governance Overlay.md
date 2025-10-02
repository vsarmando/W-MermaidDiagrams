```mermaid
flowchart LR
  subgraph Controls[Controls]
    IAM[AWS IAM / SSO]
    DLP[Masking • Tokenization]
    POL["Row/Column Policies (RLS)"]
  end

  subgraph Network[Network]
    VPC["AWS VPC (Private Subnets)"]
    KMS[KMS • TLS • mTLS]
  end

  subgraph Denodo[Denodo]
    VDP[VDP Engine]
    SOL[Solution Manager / CI‑CD]
  end

  subgraph Audit[Logs & Audit]
    LOGS[(Access Logs / Query Audit)]
    LINEAGE[(Lineage & Metadata)]
  end

  IAM --> VDP
  DLP --> VDP
  POL --> VDP
  VPC --> VDP
  KMS --> VDP
  SOL --> VDP
  VDP --> LOGS
  VDP --> LINEAGE
```