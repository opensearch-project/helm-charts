type: Fixed
current_version: 3.9.0 (Only changed by maintainer before release)
---
Raised the default CPU request and limit from `100m` to `1`. With `100m`, OpenSearch Dashboards did not start listening before the startup probe failed, so the pod restarted in a loop with the default values.
