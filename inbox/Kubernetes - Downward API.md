---
up: "[[kube]]"
---
# Kubernetes: Downward API

- [Downward API](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/) in Kubernetes docs
	- a way for containers to learn information about itself
	- 2 methods
		- envvars: [Expose Pod Information to Containers Through Environment Variables](https://kubernetes.io/docs/tasks/inject-data-application/environment-variable-expose-pod-information/)
		- `downwardAPI` volume: [Expose Pod Information to Containers Through Files](https://kubernetes.io/docs/tasks/inject-data-application/downward-api-volume-expose-pod-information/)
	- [§ Information available via `fieldRef`](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/#downwardapi-fieldRef)
	- [§ Information available via `resourceFieldRef`](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/#downwardapi-resourceFieldRef)
	- example: telling a pod which namespace it's running in with envvars

```yaml
env:
- name: NAMESPACE
  valueFrom:
    fieldRef:
      fieldPath: metadata.namespace
```

- example: telling a pod which labels and annotations it has using a `downwardAPI` volume

```yaml
spec:
// ...
	  volumeMounts:
        - name: podinfo
          mountPath: /etc/podinfo
  volumes:
    - name: podinfo
      downwardAPI:
        items:
          - path: "labels"
            fieldRef:
              fieldPath: metadata.labels
          - path: "annotations"
            fieldRef:
              fieldPath: metadata.annotations
```
