---
resource_name: OpenStackClientProviderInstance
resource_name_plural: openstackclientproviderinstances
resource_name_plural_title: OpenStack Client Provider Instances
resource_name_acronym: OSC
crd_path: docs/openstack-client-provider.eda.nokia.com/crds/openstack-client-provider.eda.nokia.com_openstackclientproviderinstances.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# OpenStack Client Provider Instance

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

The OpenStack Client Provider is an operator that continuously inventories virtual machines in an OpenStack cloud. It
authenticates to Keystone using a Kubernetes Secret, polls Nova and Neutron on a configurable interval, and correlates
VM ports with EDA services topology to produce client-table records.

Each record includes the VM MAC and IP address, the [`BridgeDomain`](-{{ ref_app_doc ('services', 'bridgedomain') }}-)
through which the port is reachable, the Nova server identity, and the compute node that hosts the VM. Dual-homed VMs
with more than one Neutron port appear as multiple records, one per port and fixed IP.

The operator is opt-in: it does not run until an `OpenStackClientProviderInstance` CR is created. Create the CR in the
EDA core namespace (`eda-system`). Each instance connects to one OpenStack cloud, monitors a single fabric namespace,
and spawns one operator pod. Discovered VM ports are written to the `networks` Client Table in that namespace.

/// note | Viewing discovered endpoints

Use the **Discovered Networks Endpoints** dashboard in the EDA UI to browse the client table populated by the OpenStack
Client Provider and the [`Network Client Provider`](-{{ ref_app_doc ('services', 'networksclientproviderinstance') }}-).

///

## Instance configuration

Each `OpenStackClientProviderInstance` declares which fabric namespace the operator publishes inventory into through
`spec.namespace` (the EDA namespace for client-table paths and Services plugin CR watches). Create one instance per
OpenStack cloud.

The `authURL` property is the Keystone identity endpoint. The `regionName` property selects the OpenStack region. The
optional `identityInterface` property selects the Keystone catalog interface (`public`, `internal`, or `admin`) and
defaults to `public`.

`authSecretRef` is the name of a Secret in the **EDA core namespace** (the same namespace as this CR, typically
`eda-system`). The operator accepts OpenStack-style `OS_*` keys or lowercase key names.

Currently there are two supported authentication methods:

- Password authentication — `username` / `password` (or `OS_USERNAME` / `OS_PASSWORD`), plus user domain and optional
  project scope
- Application credentials — `application_credential_name` or `application_credential_id` with
  `application_credential_secret`

You may set `domainName`, `domainID`, `projectName`, or `projectID` on the spec of the CR when those values are not in
the Secret. Spec fields fill empty Secret values; they do not override values that are already present in the Secret.

Example Secret for password authentication:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-openstack-creds
  namespace: eda-system
type: Opaque
stringData:
  username: admin
  password: "change-me"
  user_domain_name: Default
  project_name: admin
  project_domain_name: Default
```

The `sync` property selects how the operator keeps EDA state aligned with OpenStack. The supported mode is `Polling`.
Set `sync.polling.fullSyncIntervalSeconds` to the full inventory poll interval, in seconds.

When a VM port has MAC and bridge domain but no Neutron fixed IP, the operator may **borrow an IP** from Network Client
Provider `provider-networks` entries in `spec.namespace`. When candidates include a router, the operator may **borrow the
router** key from the same NCP rows (see [client_table_contract.md](../client_table_contract.md)).

## Operational status

The `status.phase` field reports the health of the operator instance:

- `Ready` — the last inventory poll succeeded and VM ports were published to the client table
- `Error` — the last poll failed; see `status.message` for details

The status also reports `lastSuccessfulSync`, and inventory counts from the last successful poll (`serverCount`,
`portCount`, and `segmentCount`).

Failed polls do not immediately change existing client-table entries. After three consecutive failed polls, the operator
deletes the entries that it wrote on the last successful poll.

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
