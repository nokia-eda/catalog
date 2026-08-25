---
resource_name: NutanixEDAManagedBridgeDomain
resource_name_plural: nutanixedamanagedbridgedomains
resource_name_plural_title: Nutanix EDA Managed Bridge Domains
resource_name_acronym: NE
crd_path: docs/nutanix.eda.nokia.com/crds/nutanix.eda.nokia.com_nutanixedamanagedbridgedomains.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Nutanix EDA Managed Bridge Domain

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

A description of this resource should go here.

## Dependencies

..

## Referenced resources

..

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

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{ app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer(crd_path, collapsed=False) }}-
