```mermaid
flowchart LR
  subgraph BankVPC["Bank AWS Account • VPC (Private)"]
    ALB[Internal ALB]
    DEN1[Denodo Node A]
    DEN2[Denodo Node B]
    AUR["(Aurora PostgreSQL Cache)"]
    S3["(S3 Staging / Files)"]
    CIAM[SSO / IAM]
  end

  subgraph Vendors[Vendor / Partner]
    VSQL["(Vendor SQL Server)"]
    VAPI[[Vendor API]]
  end

  subgraph Mgmt[Mgmt / Tooling]
    SM[Solution Manager]
    MON[Monitoring / SIEM]
  end

  VSQL --> DEN1
  VSQL --> DEN2
  VAPI --> DEN1
  VAPI --> DEN2

  DEN1 --> AUR
  DEN2 --> AUR
  DEN1 --> S3
  DEN2 --> S3

  SM --> DEN1
  SM --> DEN2
  DEN1 --> ALB
  DEN2 --> ALB
  ALB --> CIAM
  DEN1 --> MON
  DEN2 --> MON

```