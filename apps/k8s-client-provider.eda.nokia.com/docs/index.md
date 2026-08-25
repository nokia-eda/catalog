# K8s Client Provider Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                               |
|----------------------|-----------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-     |
| **Supported OS**     | -{{ supported_os_versions() }}-               |
| **Catalog**          | [Nokia/catalog/k8s-client-provider ][manifest] |
| **Source Code**      | <small>coming soon</small>                    |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

The K8s Client Provider connects Kubernetes clusters to EDA. It authenticates to the cluster API, watches Pods and node
network state, and publishes pod and hypervisor endpoints into the `networks` Client Table. It then correlates
Kubernetes workloads with fabric discovery from the [`Network Client Provider`](-{{ ref_app_doc ('services',
'networksclientproviderinstance') }}-).

To run the operator, a `K8sClientProviderInstance` has to be created. Each instance connects to one Kubernetes cluster,
monitors a single EDA namespace, and spawns one operator pod.

This application requires the [Services](-{{ ref_app_doc ('services', 'index.md') }}-) application, which provides the
`networks` Client Table and the virtual network resources used to resolve Kubernetes attachments to EDA topology. The
target Kubernetes cluster must run the [Cloud Connect](-{{ ref_app_doc ('connect', 'index.md') }}-) Kubernetes plugin.

The application provides the following components:

/// tab | Operators
<div class="grid" markdown>
<div markdown>

* [`K8s Client Provider`](./resources/k8sclientproviderinstance.md)

</div>
</div>
///

## Use with the Network Client Provider

For a complete experience, the Network Client Provider should also be enabled in the namespace.
