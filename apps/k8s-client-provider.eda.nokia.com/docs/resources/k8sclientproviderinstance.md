---
resource_name: K8sClientProviderInstance
resource_name_plural: k8sclientproviderinstances
resource_name_plural_title: K8s Client Provider Instances
resource_name_acronym: KC
crd_path: docs/k8s-client-provider.eda.nokia.com/crds/k8s-client-provider.eda.nokia.com_k8sclientproviderinstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# K8s Client Provider Instance

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

The K8s Client Provider is an operator that continuously inventories Pods and Kubernetes nodes. It authenticates to the
cluster API using a Kubernetes Secret, watches Pods, NetworkAttachmentDefinitions, and kubernetes-nmstate
`NodeNetworkState`, and correlates attachments with EDA services topology to produce `networks` Client Table records.

Each pod record includes the Pod MAC and IP address, the [`BridgeDomain`](-{{ ref_app_doc ('services',
'bridgedomain') }}-) through which the attachment is reachable, the namespace-qualified Pod name, the Kubernetes node
that hosts the Pod, and the host interface used by the attachment. Pods with more than one network attachment appear as
multiple records, one per attachment and IP.


The operator is opt-in: it does not run until a `K8sClientProviderInstance` CR is created. Create the CR in the EDA core
namespace. Each instance connects to one Kubernetes cluster, monitors a single EDA namespace, and spawns one operator
pod. Discovered endpoints are written to the `networks` Client Table in that namespace.

/// note | Viewing discovered endpoints

Use the **Discovered Networks Endpoints** dashboard in the EDA UI to browse the client table populated by the K8s
Client Provider and the [`Network Client Provider`](-{{ ref_app_doc ('services', 'networksclientproviderinstance') }}-).

///

## Instance configuration

Each `K8sClientProviderInstance` declares which EDA namespace the operator publishes inventory into through the
`namespace` property. Create one instance per Kubernetes cluster.

The `k8sClusterURI` property is the Kubernetes API URL, including the `http://` or `https://` scheme and optional port.

The `authSecretRef` refers to a `Secret` in the EDA core namespace. The Secret must contain a `usertoken` key with a
token that can read Pods, nodes, NetworkAttachmentDefinitions, Connect Network Attachment status, and
`NodeNetworkState` on the target cluster.

Example Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-k8s-creds
  namespace: eda-system
type: Opaque
stringData:
  usertoken: "..."
```

TLS settings:

- `k8sClusterTLSEnabled` enables TLS. Default is `true`.
- `k8sClusterSkipTLSVerify` skips verification of the API server certificate. Default is `false`.
- `k8sClusterTLSCertificate` is the CA certificate used to verify the API server. Required when TLS is enabled and skip
  verify is `false`. Do not set a certificate when TLS is disabled.

## Examples

/// tab | YAML

```yaml
-{{ include_snippet(resource_name) }}-
```

///

/// tab | `kubectl`

```bash
cat << 'EOF' | kubectl apply -f -
-{{ include_snippet(resource_name) }}-
EOF
```

///

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{
app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer (crd_path, collapsed=False) }}-
