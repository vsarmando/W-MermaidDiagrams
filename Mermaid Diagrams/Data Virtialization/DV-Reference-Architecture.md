```mermaid
flowchart LR
  %% Groups
  subgraph Vendors[External Vendor Sources]
    V_SQL[(SQL Server / RDBMS)]
    V_API[[Vendor API / OData / REST]]
    V_FILES[(Files / S3 Objects)]
  end

  subgraph Denodo[Denodo Virtualization Layer]
    VDP[VDP: Virtual Views & Policies]
    SM[Solution Manager / Ops]
  end

  subgraph Cache[Cache Store]
    AUR[(Aurora PostgreSQL Cache)]
  end

  subgraph Envs[Test Environments]
    SIT[SIT]
    UAT[UAT]
    CERT[CERT]
  end

  %% Edges
  V_SQL --> VDP
  V_API --> VDP
  V_FILES --> VDP

  VDP --> AUR
  AUR --> SIT
  AUR --> UAT
  AUR --> CERT
```

```mermaid
architecture-beta
  %% Groups
  group vendors(cloud)[External Vendor Sources]
  group dv(server)[Denodo Virtualization Layer]
  group cache(database)[Cache Store]
  group envs(cloud)[Test Environments]

  %% Services / Stores
  service sqlsrv(database)[SQL Server RDBMS] in vendors
  service api(internet)[Vendor API OData REST] in vendors
  service files(storage)[Flat Files S3 Objects] in vendors

  service vdp(server)[VDP Virtual Views Policies] in dv
  service sm(server)[Solution Manager Ops] in dv

  service aurora(database)[Aurora PostgreSQL Cache] in cache

  service sit(app)[SIT] in envs
  service uat(app)[UAT] in envs
  service cert(app)[CERT] in envs

  %% Edges
  sqlsrv:R -- L:vdp
  api:R -- L:vdp
  files:R -- L:vdp

  vdp:B -- T:aurora
  aurora:R -- L:sit
  aurora:R -- L:uat
  aurora:R -- L:cert
```