# AWS Glue vs IDMC

 ``` mermaid
 flowchart TD
    Start((Start)) --> A
    A --> B
    B -- Yes --> Glue1[AWS Glue]
    B -- No --> C{Is the integration cross-cloud, hybrid, or on-premises?}
    C -- Yes --> IDMC1[Informatica IDMC]
    C -- No --> D{Need advanced governance, lineage, or MDM?}
    D -- Yes --> IDMC2[Informatica IDMC]
    D -- No --> E{Is cost a primary concern and workload serverless or event-driven?}
    E -- Yes --> Glue2[AWS Glue]
    E -- No --> F{Need low-code or no-code for business users?}
    F -- Yes --> IDMC3[Informatica IDMC]
    F -- No --> G{Part of enterprise data strategy such as data fabric or mesh?}
    G -- Yes --> IDMC4[Informatica IDMC]
    G -- No --> H{Need tight integration with AWS services like S3 or Redshift?}
    H -- Yes --> Glue3[AWS Glue]
    H -- No --> I{Require real-time streaming or complex orchestration?}
    I -- Yes --> IDMC5[Informatica IDMC]
    I -- No --> Glue4[AWS Glue]

    %% Definitions
    A[Where is the data located and going?]
    B{Are all data sources and targets within AWS?} 

```