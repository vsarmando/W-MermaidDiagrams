```mermaid
flowchart LR
  subgraph Denodo[Denodo]
    ORCH[Orchestrator / Scheduler]
    VIEWS[Virtual Views]
  end

  subgraph CacheVersions[Cache Versions]
    SNAP1[(Snapshot_2025_08_01)]
    SNAP2[(Snapshot_2025_08_15)]
  end

  subgraph Environments[Environments]
    SIT[SIT]
    UAT[UAT]
    CERT[CERT]
  end

  ORCH --> SNAP2
  SNAP2 --> VIEWS
  VIEWS --> SIT
  VIEWS --> UAT
  VIEWS --> CERT

  SNAP1 -. "Rollback path" .-> VIEWS

```