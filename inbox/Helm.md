- A package manager for [[kube]]

## Dependencies

- "child" charts in the `charts` subdirectory
- explicit, external dependencies listed in `Chart.yaml`. For example:
	  
```yaml
dependencies:
- name: "dependency-chart-name"
  version: "1.0.0" # Chart version
```

- You can set the values passed to dependency charts by prefixing the value key with the dependency chart name. For example:

```yaml
# dependency-chart-name values.yaml
foo: "bar"
	  
# parent values.yaml
dependency-chart-name:
foo: "baz"
```

## Known issues

-  "Scientific notation problem" - image tags that contain only numerals get converted to `float64`
	- https://github.com/helm/helm/issues/3001
	- https://github.com/helm/helm/issues/1707

## Template functions

- `omit` - takes a dict, and one or more keys, returning all kvps that do not have the given keys