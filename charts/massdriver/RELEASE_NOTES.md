# Massdriver Chart 0.4.3

**Massdriver:** 2.9.0 · **UI:** 2.2.1

A patch release that accepts GitLab as a sign-in provider. Massdriver and UI versions are unchanged.

## Platform

- **`gitlab` in the `oidc` list.** The chart accepts `provider: "gitlab"`, for GitLab.com and self-managed GitLab.

## Upgrading

- Massdriver 2.9.0 does not have GitLab sign-in. Add a `gitlab` provider only with a later Massdriver version.
- No changes to `values-custom.yaml` are required.
