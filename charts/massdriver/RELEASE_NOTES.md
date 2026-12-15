# Massdriver Chart 0.4.3

**Massdriver:** 2.9.0 · **UI:** 2.2.1

A patch release that accepts GitLab and Bitbucket as sign-in providers. Massdriver and UI versions are unchanged.

## Platform

- **`gitlab` in the `oidc` list.** The chart accepts `provider: "gitlab"`, for GitLab.com and self-managed GitLab.
- **`bitbucket` in the `oidc` list.** The chart accepts `provider: "bitbucket"`, for Bitbucket Cloud.

## Upgrading

- Massdriver 2.9.0 does not have GitLab or Bitbucket sign-in. Add either provider only with a Massdriver version whose release notes list it.
- No changes to `values-custom.yaml` are required.
