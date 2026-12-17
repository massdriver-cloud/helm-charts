# Massdriver Chart 0.4.4

**Massdriver:** 2.10.0 · **UI:** 2.2.2

This is a chart-only release. Massdriver and UI images are unchanged from 0.4.3.

## Chart

- **Configurable GraphQL query complexity.** A new value, `massdriver.graphqlMaxComplexity`, sets the maximum complexity allowed for a single V2 GraphQL query. Queries above the limit are rejected. It defaults to `10000` and must be at least 1.
- **Chart icon.** The chart has an icon on Artifact Hub.

## Upgrading

- No values changes are required. The default limit is the same as before.
- To change the limit, set `massdriver.graphqlMaxComplexity`:

  ```yaml
  massdriver:
    graphqlMaxComplexity: 25000
  ```
