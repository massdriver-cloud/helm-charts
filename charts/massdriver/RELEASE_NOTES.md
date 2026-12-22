# Massdriver Chart 0.4.5

**Massdriver:** 2.10.0 · **UI:** 2.2.2

A patch release that lets the Massdriver Role read pods, events and pod logs. Massdriver and UI versions are unchanged.

## Platform

- **Massdriver can read pods, events and pod logs.** The Massdriver Role now includes `get`, `list` and `watch` on `pods` and `events`, and `get` on `pods/log`. Massdriver uses them to follow the pods of a deployment's workflow. The access is read-only and limited to the release namespace.

## How to upgrade

Follow the [standard update steps](https://docs.massdriver.cloud/platform-operations/self-hosted/install#updating-your-installation):

```bash
helm repo update
helm upgrade massdriver massdriver/massdriver \
  -n massdriver \
  -f values-custom.yaml
```

No changes to `values-custom.yaml` are required.

## Upgrade notes

- **RBAC change.** The Massdriver Role gains read-only access to `pods`, `events` and `pods/log` in the release namespace. Subchart versions and all values are unchanged.
