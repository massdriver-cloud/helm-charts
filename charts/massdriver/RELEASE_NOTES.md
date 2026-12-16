# Massdriver Chart 0.4.3

**Massdriver:** 2.10.0 · **UI:** 2.2.2

This release ships Massdriver 2.10.0 and UI 2.2.2 with dependencies that take many resources, GitLab and Bitbucket sign-in, project and environment icons, deployment retention, and a 3D Constellation view.

## Massdriver 2.10.0

- **Dependencies that take many resources.** Several links and remote references can feed one dependency that takes many resources. Moving, copying and forking an instance keeps every one of them, and links that were waiting connect as soon as a dependency has room. `$md.enum` expressions read a many dependency as a map. A dependency that takes one resource and is covered by more than one link stays empty, and a deploy that requires it is refused with an error that names the links.
- **GitLab and Bitbucket sign-in.** People can sign in with GitLab.com, a self-managed GitLab or Bitbucket Cloud. Configure them as `oidc` providers `gitlab` and `bitbucket`.
- **Project and environment icons.** Projects and environments have an `icon` in the V2 API. Upload a PNG, JPEG, GIF or WebP image of up to 1 MB with `setProjectIcon` or `setEnvironmentIcon`, and remove it with `removeProjectIcon` or `removeEnvironmentIcon`. Images are kept in blob storage.
- **Deployment retention.** Set `MD_DEPLOYMENT_RETENTION_DAYS` to prune deployments older than that many days. Unset keeps every deployment. The newest deployment, the newest completed one, unfinished ones and rollback sources are never pruned.
- **Traffic per connection.** Each connection has its own stash, and traffic between two instances is stored there, so each line shows its own numbers.
- **Copies keep the target's params.** Copy, promote and fork no longer overwrite the target's `$md.enum` picks and `$md.copyable: false` values.
- **`$md.enum` with no options.** Deploying an instance whose `$md.enum` field has no options no longer fails with a server error.
- **Events.**
  - `repo.published` names the bundle version it announces.
  - Deleting a component records `instance.deleted` for event destinations.
  - Unlinking components sends `connection.deleted` for each connection it removes.
  - Deleting a group records each member's removal.
  - The environment deleted event is sent only when the delete succeeds.
- **Alarms.**
  - Alarm states whose message is longer than 255 characters are stored.
  - GCP and Azure resolve notifications record the time the alarm resolved, so an alarm's current state is always the latest one.

## UI 2.2.2

- **Constellation 3D view.** The Constellation map opens in a 3D view, with each environment's instances standing on it. A Map view menu switches back to top-down. The map shows the whole organization when it fits, and an Inside strip shows how a selected environment's instances connect.
- **Many dependencies on the canvas.** A dependency that takes many resources has one handle that shows how many resources it has, and the Dependencies tab lists each one with its source and lets you remove it.
- **Lineage highlighting.** Selecting or hovering an instance dims everything outside its dependencies and consumers.
- **Project and environment icons.** Pick an icon for a project or environment, and see it in lists.
- **Sign-in errors.** A failed sign-in tells you why. GitLab appears in account linking.
- **Redesigned screens.** The deployment dialog, repo tabs, runtime pages, event destinations, instance panel tabs, notes, widgets and the notification bell are redesigned.
- **Fixes.** Each line shows traffic from its own connection, a resource's grants list shows every page, a resource's type links to its repo at that version, side tabs move to the top in a narrow window, and keyboard users can reach every tab. Fixes to Constellation, event destinations, notes, widgets, deployment findings, runtimes, the instance panel, the environment canvas and the notification bell.
- **Maintenance:** dependency updates.

## Upgrading

- No values changes are required.
- To enable GitLab or Bitbucket sign-in, add an `oidc` entry with `provider: gitlab` or `provider: bitbucket` and its OAuth URLs, client ID and secret.
- To prune old deployments, set `massdriver.additionalEnvs.MD_DEPLOYMENT_RETENTION_DAYS` to a whole number of days, 1 or more.
