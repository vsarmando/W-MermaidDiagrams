```mermaid
flowchart LR
  subgraph Sources[Sources]
    S_DB[(SQL Server)]
    S_API[[REST / SOAP API]]
  end

  subgraph Denodo[Denodo]
    Policies[Transforms • Masking • Governance]
    Views[Virtual Views]
  end

  subgraph Cache[Cache]
    CacheV[(Cache Tables • Versioned)]
  end

  subgraph Consumers[Consumers]
    SIT[SIT]
    UAT[UAT]
    CERT[CERT]
  end

  %% Real-time (dashed bypass)
  S_DB -. "Live query (bypass cache)" .-> Views
  S_API -. "Live query (bypass cache)" .-> Views

  %% Cached path (primary)
  S_DB --> Policies --> CacheV --> Views
  S_API --> Policies
  Views --> SIT
  Views --> UAT
  Views --> CERT

```

```mermaid
architecture-beta
  group vendors(cloud)[Sources]
  group dv(server)[Denodo]
  group stores(database)[Cache]
  group envs(cloud)[Consumers]

  service src_db(database)[SQL Server] in vendors
  service src_api(internet)[REST SOAP API] in vendors

  service views(server)[Virtual Views] in dv
  service policies(server)[Transforms Masking Governance] in dv

  service cache_v(database)[Cache Tables Versioned] in stores

  service sit(app)[SIT] in envs
  service uat(app)[UAT] in envs
  service cert(app)[CERT] in envs

  %% Real-time path
  src_db:R -- L:views
  src_api:R -- L:views

  %% Cached path
  src_db:R -- L:policies
  src_api:R -- L:policies
  policies:R -- L:cache_v
  cache_v:R -- L:views
  views:R -- L:sit
  views:R -- L:uat
  views:R -- L:cert
```