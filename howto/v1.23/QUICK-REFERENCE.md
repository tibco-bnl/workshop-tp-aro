# TIBCO Platform 1.23.0 Quick Reference (ARO)

Use this page alongside the [1.23.0 release notes](../../releases/v1.23.0), the shared [ARO CP + DP setup guide](../how-to-cp-and-dp-openshift-aro-aks-setup-guide), and the [official 1.23.0 documentation](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/Default.htm).

## Upgrade sequence from 1.22.0

1. Back up PostgreSQL, Helm values, Kubernetes secrets, and record `helm history`; confirm required `tp-scc` grants remain present.
2. For custom registries, push the 1.23.0 images from the official artifact manifests before upgrading.
3. Run the official [1.23.0 upgrade assistant](https://github.com/TIBCOSoftware/tp-helm-charts/tree/main/scripts/1.23.0). It requires a deployed Control Plane at `app_version` 1.22.0.
4. Upgrade decoupled Control Plane capability charts using the exact artifact versions.
5. Upgrade Data Plane infrastructure and capabilities through the Control Plane UI; prefer its generated commands and validate the selected registry, ingress/Gateway API options, and service-account SCC grants.
6. Verify chart versions and workload health.

The assistant requires Bash 4+, yq 4.45.4+, Helm 3.17+ and jq 1.8+ for Helm flows, and kubectl for readiness checks. It defines no 1.23-specific value transformations; review the new `tibco-cp-base` values (see the [release notes](../../releases/v1.23.0#aro-requirements-and-operator-notes)) and custom-registry image contents before use. The upgrade migrates the subscription's container registry to a global registry named `subscription` (the default); a Data Plane with its own registry gets `dp-<data plane name>`.

## 1.23.0 reference chart versions

| Chart | Version |
|---|---:|
| `tibco-cp-base` | 1.23.0 |
| `tibco-cp-bw` / `tibco-cp-flogo` / `tibco-cp-devhub` | 1.23.0 |
| `tibco-cp-hawk` / `tibco-cp-messaging` | 1.23.7 / 1.23.8 |
| `tibco-cp-mcp-hub` / `tp-mcp-gateway` | 1.23.0 / 1.23.0 |
| `tibco-cp-ai-agent` (new) | 1.23.0 |
| `tibco-cp-bc` / `bcce` (new) | 1.0.0 / 1.8.0 |
| `tibco-cp-addon-eventprocessing` | 1.23.0 |
| `dp-configure-namespace` / `dp-core-infrastructure` | 1.23.5 / 1.23.5 |
| `tibco-developer-hub` | 1.23.8 |
| `tp-dp-monitor-agent` / `o11yservice` | 1.23.11 / 1.23.33 |
| `jaeger` / `opentelemetry-collector` | 4.8.5 / 0.156.10 |
| EMS / ActiveSpaces charts | `msg-ems-tp` 1.23.8 / `msg-activespaces-tp` 1.23.8 |

Consult all 1.23.0 artifact files for charts not listed here and for the exact images to mirror.

## 1.23 operations to account for

- Requirements: Kubernetes 1.37 certified; **PostgreSQL 17.x** for self-hosted Control Plane (16 in 1.22); OpenShift Router (`ocp-v4.0`) remains the only supported ingress for OpenShift Data Planes.
- Data Plane registration: the registry is chosen on the **Container Registry** step (turn on **Show Advanced**): a **Global Registry** (default preselected) or **Add custom registry** for this Data Plane (Name, Host without repository, Repository; Username/Password, a **Kubernetes pull secret** created in all Data Plane namespaces, or **No authentication**). See the [official 1.23 registration guide](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/UserGuide/registering-an-existing-kubernetes-cluster.htm) and [Managing Multiple Container Registries](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/UserGuide/managing-global-container-registries.htm).
- Hybrid connectivity is still enabled by default; if you disable it, set **Reachable DP URL** to the Data Plane `cpdpproxy` service URL (for example, `http://cpdpproxy.<dp-ns>.svc.cluster.local`) only when that endpoint resolves and is reachable from the Control Plane. It is not the OpenShift router domain.
- Select the OpenShift Router route resource for this ARO example when offered by the form; validate controller service DNS, generated host/FQDN, and `tp-scc` grants.
- If you add more than one global registry, push the images to every registry.
- Alerts: custom PromQL rules with up to five actions; license and OAuth token expiration alerts; BW5/BW6 Containers **App Status == Not Ready** and **Restart Count** categories (the Not Ready email omits the status, BW-23566).
- TESSA write operations are removed. Self-hosted TESSA uses the `tibco-cp-ai-agent` chart.
- If you enable `tp-cp-prometheus.server.persistentVolume`, use a block (Azure Disk) storage class; the chart comments say Azure Files/NFS is not supported for the Prometheus TSDB.
- Retain the OpenShift default router and validate `tp-scc` grants for the service accounts used by each capability, including any new capability such as BusinessConnect (Container).

## Known issue checks

- PCP-25998: log download 404 on a not-yet-upgraded Data Plane after a Control Plane upgrade; upgrade the Data Plane and its observability capability.
- PCP-27651: Capability Provisioner and Fluent Bit sidecar error logs after upgrading Data Plane infrastructure (BW6 Containers); no workaround documented.
- PCP-9344: upgrade capabilities after upgrading infrastructure components.
- MCP Hub: use Upgrade, not Redeploy, for a FULL gateway on external PostgreSQL (PCP-26770); give gateways unique names per Data Plane (PCP-26961).

Review the [official known issues](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/Release-Notes/known-issues.htm) before upgrading.
