# Changelog

## Unreleased

### Breaking changes

- **`CertificateAudit` workflow removed.** Callers must migrate to one of the two replacement workflows:
  - `certchecker-nodecertificateaudit-gvk` (`NodeCertificateAudit` CR) — replaces the TopoNode audit path of `CertificateAudit`.
  - `certchecker-platformcertificateaudit-gvk` (`PlatformCertificateAudit` CR) — replaces the app-discovery (platform pod) audit path of `CertificateAudit`.
  - The old `WorkflowDefinition` name `certchecker-certificateaudit-gvk` no longer exists.
  - The `CertificateAudit` CRD (`certchecker.eda.nokia.com/v1alpha1/certificateaudits`) is removed. Existing CRs will become orphaned after upgrade; migrate before upgrading.

- **`AppDiscoverySentinel` constant removed.** The internal `AppDiscoverySentinel` error-prefix constant (used in `targetresolve` to signal that app discovery required the EDA base namespace) has been deleted along with the old combined workflow. Callers that matched on this sentinel value must migrate to the `PlatformCertificateAudit` workflow.

### Added

- `NodeCertificateAudit` (`certchecker.eda.nokia.com/v1alpha1`) — workflow for auditing TLS certificates on TopoNodes. Supports explicit node lists (`spec.nodes`), label selectors (`spec.nodeSelectors`), and empty-spec for all nodes. WorkflowDefinition name: `certchecker-nodecertificateaudit-gvk`.
- `PlatformCertificateAudit` (`certchecker.eda.nokia.com/v1alpha1`) — workflow for auditing TLS certificates on EDA platform pods. Empty spec audits all discoverable EDA apps in the EDA base namespace (one result per distinct `eda.nokia.com/app` label value). The CR must be in the EDA base namespace. WorkflowDefinition name: `certchecker-platformcertificateaudit-gvk`.
