# Complex ConfigMaps From Zarf Variables

This Zarf package deploys one Helm chart that creates ConfigMaps from complex YAML passed through Zarf variables.

`APP_CONFIG_YAML` is required. Helm parses it with `fromYaml`, converts it to pretty JSON, and writes it to `matrix-config.json` in `matrix-structured-config-1`.

`HOST_ALIASES_YAML` is optional. When provided, Helm parses it the same way and writes it to `matrix-config.json` in `matrix-structured-config-2`. When omitted, the second ConfigMap is skipped.

## Files

- `zarf.yaml`: Defines `APP_CONFIG_YAML` and `HOST_ALIASES_YAML`.
- `examples/app-config-variable.yaml`: Required app config YAML.
- `examples/host_overrides.yaml`: Optional host aliases YAML.
- `charts/structured-configmap/templates/configmap.yaml`: Required app config ConfigMap.
- `charts/structured-configmap/templates/configmap_1.yaml`: Optional host aliases ConfigMap.

## Deploy App Config Only

```bash
zarf package create . --confirm

APP_CONFIG_YAML="$(cat examples/app-config-variable.yaml)"

zarf package deploy zarf-package-matrix-structured-configmap-*.tar.zst \
  --confirm \
  --set-variables APP_CONFIG_YAML="$APP_CONFIG_YAML"
```

## Deploy App Config And Host Aliases

```bash
zarf package create . --confirm

APP_CONFIG_YAML="$(cat examples/app-config-variable.yaml)"
HOST_ALIASES_YAML="$(cat examples/host_overrides.yaml)"

zarf package deploy zarf-package-matrix-structured-configmap-*.tar.zst \
  --confirm \
  --set-variables APP_CONFIG_YAML="$APP_CONFIG_YAML" \
  --set-variables HOST_ALIASES_YAML="$HOST_ALIASES_YAML"
```

## Inspect

```bash
kubectl get configmap matrix-structured-config-1 \
  -n matrix-example \
  -o jsonpath='{.data.matrix-config\.json}' | jq .

kubectl get configmap matrix-structured-config-2 \
  -n matrix-example \
  -o jsonpath='{.data.matrix-config\.json}' | jq .
```


[Templating in Helm](https://helm.sh/docs/chart_template_guide/function_list/)