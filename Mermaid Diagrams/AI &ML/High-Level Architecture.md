```mermaid
flowchart TD

  %% =============== SECTIONS ===============
  subgraph D["Data Sources"]
    S3[("Object Store<br>(S3 / ADLS / GCS)")]
    DB[("Data Warehouse<br>(SQL / Delta / Lakehouse)")]
    Stream[("Streams<br>(Kafka / Kinesis / EventHub)")]
  end

  subgraph K8s["Kubernetes Cluster (Kubeflow)"]
    direction TB
    subgraph KP["Kubeflow Pipelines"]
      Prep["Data Prep / Feature Eng"]
      Train["Distributed Training<br>(PyTorch / TensorFlow)"]
      Eval["Validation & Evaluation"]
    end
    Katib["Katib (Hyperparameter Tuning)"]
    K8sMon["K8s Metrics (cluster autoscale, pods)"]
  end

  subgraph MF["MLflow (Tracking + Registry)"]
    direction TB
    Track["Tracking Server<br>params / metrics / artifacts"]
    Reg["Model Registry<br>versioning / stages"]
  end

  subgraph SERVE["Model Serving & Apps"]
    direction TB
    KServe["KServe (KFServing)<br>InferenceService CRD"]
    TorchServe["TorchServe<br>REST / gRPC / CPU / GPU / Autoscale"]
    Apps["Clients / Services<br>APIs / Batch Jobs / BI / Apps"]
  end

  subgraph OBS["Observability"]
    Prom["Prometheus / Grafana"]
    Logs["Logs / Tracing (ELK / CloudWatch / Stackdriver)"]
  end

  %% =============== DATA FLOW ===============
  S3 --> Prep
  DB --> Prep
  Stream --> Prep

  Prep --> Train
  Train <--> Katib
  Train --> Eval

  %% MLflow instrumentation inside pipeline steps
  Prep -. "log params / metrics / artifacts" .-> Track
  Train -. "log metrics / artifacts" .-> Track
  Eval  -. "log metrics / artifacts" .-> Track

  %% Register best model
  Eval --> Reg

  %% CD / Deployment
  Reg -- "promote to Staging / Prod" --> KServe
  KServe -- "runs" --> TorchServe

  %% Inference path
  Apps <--> TorchServe

  %% Monitoring
  TorchServe --> Prom
  K8sMon --> Prom
  TorchServe --> Logs
  K8sMon --> Logs

  %% Feedback loop for retraining
  Prom -. "drift / quality alerts" .-> KP
```