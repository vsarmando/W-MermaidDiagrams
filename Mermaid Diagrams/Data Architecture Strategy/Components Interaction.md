```mermaid
flowchart TD
    subgraph Sources[Data Sources]
        A1[Core Banking]
        A2[Payments]
        A3[CRM / Customer Data]
        A4[External Data & APIs]
    end

    subgraph Foundation[Strategic Components]
        EDW["Enterprise Data Warehouse (EDW)
        Operational Reporting"]
        EDL["Enterprise Data Lake (EDL)
        Analytics & AI"]
        MDM["Master Data Management (MDM)
        Golden Records"]
        ODP["Operational Data Platform (ODP)
        Real-time Streaming"]
        SL["Semantic Layer
        Business Abstraction & Virtualization"]
    end

    subgraph Consumers[Business & Analytics Consumers]
        C1[Regulatory & Compliance Reports]
        C2[Customer 360 & Personalization]
        C3[AI/ML Models & Pipelines]
        C4[Business Dashboards & Self-Service Analytics]
    end

    %% Data flows
    Sources --> MDM
    Sources --> EDW
    Sources --> EDL
    Sources --> ODP

    MDM --> EDW
    MDM --> EDL
    ODP --> EDW
    ODP --> EDL

    EDW --> SL
    EDL --> SL
    MDM --> SL
    ODP --> SL

    SL --> Consumers
```