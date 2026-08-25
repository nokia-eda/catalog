# OpenStack Client Provider Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                                      |
|----------------------|------------------------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-            |
| **Supported OS**     | -{{ supported_os_versions() }}-                      |
| **Catalog**          | [Nokia/catalog/openstack-client-provider ][manifest] |
| **Source Code**      | <small>coming soon</small>                           |

[//]: # (Note: you should fill in the hyperlink to your published manifest in your public catalog)
[manifest]: https://docs.eda.dev/

The OpenStack Client Provider connects OpenStack clouds to EDA. It authenticates to Keystone, polls Nova and Neutron,
and publishes virtual machine endpoints into the `networks` Client Table. It then correlates OpenStack
workloads with fabric discovery from the [`Network Client Provider`](-{{ ref_app_doc ('services',
'networksclientproviderinstance') }}-).

To run the operator, an `OpenStackClientProviderInstance` has to be created. Each
instance connects to one OpenStack cloud, monitors a single EDA namespace, and spawns one operator pod. 

This application requires the [Services](-{{ ref_app_doc ('services', 'index.md') }}-) application, which provides the
`networks` Client Table and the virtual network resources used to resolve OpenStack networks to EDA topology.

The application provides the following components:

/// tab | Operators
<div class="grid" markdown>
<div markdown>

* [`OpenStack Client Provider`](./resources/openstackclientproviderinstance.md)

</div>
</div>
///

## Use with the Network Client Provider

For a complete experience, the Network Client Provider should also be enabled in the namespace.
