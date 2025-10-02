``` mermaid
architecture-beta
  %% Groups
  group vendor(cloud)[External Vendor]
  group aws(cloud)[AWS BPPR]
  group denodo(server)[Denodo Virtualization Layer] in aws
  group envs(cloud)[Test Environments] in aws

  %% Services
  service v_api(internet)[Vendor API Feed] in vendor
  service v_layer(server)[Virtual Views Policies] in denodo
  service sit(server)[SIT] in envs
  service uat(server)[UAT] in envs
  service cert(server)[CERT] in envs

  %% Edges (live pass-through)
  v_api:R -- L:v_layer
  v_layer:R -- L:sit
  v_layer:R -- L:uat
  v_layer:R -- L:cert
```