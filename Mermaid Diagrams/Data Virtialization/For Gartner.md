```mermaid
graph TD
A[Data Sources: Core, Legacy, SaaS, Cloud] --> B[Data Virtualization Layer]
B --> C[Consumers: Analytics, APIs, Apps]
B --> D[Governance: Catalog, Lineage, IAM]
D --> E[Regulatory Controls: BCBS239, GDPR, PCI DSS]
```