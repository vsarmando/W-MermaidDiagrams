```mermaid
sequenceDiagram
  autonumber
  participant DS as Data Scientist
  participant KFP as Kubeflow Pipelines
  participant Katib as Katib (HPO)
  participant MLFT as MLflow Tracking
  participant MFR as MLflow Registry
  participant CD as CI/CD (ArgoCD/Jenkins)
  participant KS as KServe (InferenceService)
  participant TS as TorchServe
  participant App as Client/App
  participant Mon as Monitoring (Prom/Grafana)

  DS->>KFP: Trigger pipeline (prep → train → eval)
  KFP->>MLFT: Log params/metrics/artifacts per step
  KFP->>Katib: Launch HPO experiments
  Katib-->>KFP: Best hyperparams / trials summary
  KFP->>MLFT: Log final metrics & model artifact
  KFP->>MFR: Register model (vX) & set stage=Staging

  DS->>MFR: Review metrics, add comments, approve
  MFR-->>CD: Promotion event (Staging→Production)
  CD->>KS: Update InferenceService spec (Prod vX)
  KS->>TS: Start/rollout TorchServe with new model

  App->>TS: Inference requests (REST/gRPC)
  TS-->>App: Predictions

  TS->>Mon: Emit metrics (latency, throughput, errors)
  KS->>Mon: Pod autoscale & infra metrics
  Mon-->>DS: Alerts (SLO, drift, data quality)
  DS->>KFP: Retraining pipeline on feedback
```