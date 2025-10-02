``` mermaid 
flowchart LR
  %% ================================
  %% Real-time virtualization (no persistence)
  %% ================================
  subgraph A["**Real-time Virtualization** <br>*(No Persistence)*"]
    direction LR
    V1[(Vendor Data Source)]
    D1["**Denodo Virtual Layer**<br>*(Virtual Views, Masking, Transforms)*"]
    E1[SIT]
    E2[UAT]
    E3[CERT]

    V1 -- "JDBC/REST/Files <br>*(Live queries)*" --> D1
    D1 --> E1
    D1 --> E2
    D1 --> E3
  end

  %% Spacer
  X(( ))

  %% ================================
  %% Cached snapshot (controlled refresh)
  %% ================================
  subgraph B["**Cached Snapshot** <br>*(Controlled Refresh)*"]
    direction LR
    V2[(Vendor Data Source)]
    D2["**Denodo Virtual Layer** <BR>*(Orchestration, Policies)*"]
    C[("**Denodo Cache Store** <BR>*(e.g., RDBMS / S3 / Redshift)*")]
    F1[SIT]
    F2[UAT]
    F3[CERT]

    V2 -- "Ingest for snapshot" --> D2
    D2 -- "Cache load" --> C
    C -- "Serve frozen snapshot" --> F1
    C --> F2
    C --> F3
    D2 -. "Refresh policy<br>(manual/schedule/versioned)" .-> C
  end
```