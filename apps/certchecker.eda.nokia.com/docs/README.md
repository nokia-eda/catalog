**CertChecker** supports TLS certificate review on EDA-managed topology nodes and EDA platform components. Two workflow resources are provided:

- **`NodeCertificateAudit`** (`certchecker.eda.nokia.com/v1alpha1`) — audits TLS certificates on TopoNodes in a user namespace. Create a CR with `spec.nodes` or `spec.nodeSelectors` to target specific nodes; an empty `spec: {}` selects all TopoNodes in the namespace.
- **`PlatformCertificateAudit`** (`certchecker.eda.nokia.com/v1alpha1`) — audits TLS certificates on EDA platform pods (pods labeled for certificate checks in the EDA base namespace). The CR must be created in the EDA base namespace (`eda-system`); CRs in tenant namespaces are silently ignored. An empty `spec: {}` audits all discoverable EDA apps (one result per distinct `eda.nokia.com/app` label value).

Certificate checking is performed by the **cert-checker** service in the EDA core platform. CertChecker orchestrates that work and records the outcomes—**cert-checker** must be available in the environment where audits run.

Large target sets are paged automatically: workflows and `edactl cert audit` send at most **10 logical targets** per cert-checker `AuditCertStream` gRPC call and merge the streamed results.

## NodeCertificateAudit

The spec selects **which TopoNodes to audit**:

- **All TopoNodes:** An empty `spec: {}` or omitted fields selects all TopoNodes in the CR namespace.
- **Explicit nodes:** Set `nodes` (a list of TopoNode names) to audit specific nodes.
- **Label selectors:** Set `nodeSelectors` (Kubernetes label selector strings) to match nodes by label.

Both fields may be combined; results are deduplicated.

## PlatformCertificateAudit

The spec is intentionally empty (`spec: {}`). Target selection always audits all
discoverable EDA apps in the EDA base namespace — one result per distinct
`eda.nokia.com/app` label value.

The CR **must** be placed in the EDA base namespace (`eda-system`). CRs in other namespaces are permanently pending.

## Status and results

`status.targetResults` lists one row per target: whether the check **succeeded**, any **per-target error** message, the **endpoint** that was checked, and—for successful checks—**certificate information** (validity period, subject and issuer, subject alternative names, serial number and fingerprint, algorithms, trust-related flags, time remaining, and optional **chain** entries when provided).

`PlatformCertificateAudit` results also include `podName` (the `namespace/pod` identity of the audited pod).

If something goes wrong **before or during** the overall audit connection (for example connectivity to cert-checker), `status.rpcError` describes that failure.

## Requirements

- **cert-checker** deployed and reachable from where the audit workflow runs, with the same trust and connectivity expectations as other internal EDA services.
- For **PlatformCertificateAudit**, the EDA base namespace and labeled pods must be visible to the workflow.
- For **NodeCertificateAudit**, the named or selected TopoNodes must exist in the namespace of the CR.
