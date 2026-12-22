type: Fixed
current_version: 3.9.0 (Only changed by maintainer before release)
---
The NetworkPolicy now selects the OpenSearch pods and `networkPolicy.http.enabled` works. With `networkPolicy.create: true` the transport port is now closed, except for OpenSearch pods and pods with the `<uname>-transport-client: "true"` label in the same namespace.
