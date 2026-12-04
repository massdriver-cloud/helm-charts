# Massdriver Chart 0.5.0

**Massdriver:** 2.8.0 · **UI:** 2.2.0

This release ships Massdriver 2.8.0 and UI 2.2.0 with per-organization encryption at rest, the Constellation environment map, deployment attestations with compliance findings and provenance, the stash and widgets, runtimes and applications, Slack, ServiceNow and PagerDuty event destinations, and integration run history.

## Massdriver 2.8.0

- **Per-organization encryption at rest.** Instance secrets, event destination credentials, integration credentials and resource payloads are encrypted with keys that belong to each organization. No setup is needed: every organization gets its keys at upgrade, and existing values are encrypted at boot. Keys rotate weekly, and retired keys are kept for `MD_ENCRYPTION_KEY_RETENTION_DAYS` (default 30) so restored backups can still be read. Each key's data key is stored in the Massdriver bucket under `row-level-encryption/`. See [Encryption at Rest](https://docs.massdriver.cloud/platform-operations/self-hosted/secret-encryption).
- **Deployment attestations.** Each deployment is served as an OCI repository that accepts attestations. Massdriver reads SARIF compliance findings (with the line, resource and rule guide link for each finding, honoring SARIF kinds and suppressions) and CycloneDX inventories from them, and generates the provenance of every completed deployment itself.
- **The stash.** A key-value store on projects, environments, components, instances and deployments, read and written through the V2 API and streamed as events. Well-known `md/v1/` keys, such as `md/v1/health`, `md/v1/freshness` and an instance's cloud inventory, drive widgets in the UI. A deployment can read the stash of the instances it depends on.
- **Annotations.** Per-user notes and widgets pinned to platform entities, through the alpha V2 API.
- **Runtimes and applications.** Platform engineers can list the runtimes they offer, see how many applications and instances use each runtime version, and find applications that still build on an older runtime version. Instances can be filtered by runtime, and `Bundle.runtimeAccessGroups` shows who can use the runtime of each version.
- **Slack, ServiceNow and PagerDuty event destinations.** Event destinations can deliver to Slack, ServiceNow and PagerDuty as well as HTTP, with a headline for each event type. Each adapter returns a UI schema for its configuration, and you can send a test event to a destination.
- **Event destination health.** Event destinations report their lag, pending count and hourly delivery counts, and an event is sent when a destination falls behind and when it catches up. Paused destinations still receive deliveries, and destinations can select events by type and attributes.
- **Renamed event types.** Event types that kept internal names are renamed: `resource_type.stored` is now `resource_type.published`, `resource.stored` is now `resource.provisioned`, `group_membership.joined` and `groups_service_accounts.added` are now `group_membership.added`, `group_membership.deleted` and `groups_service_accounts.removed` are now `group_membership.removed`, and `group_invitation.uninvited` is now `group_invitation.revoked`. Stored events are renamed during the upgrade. Events name the actor, group member, group and alarm they refer to.
- **Integration run history.** Integrations report their capabilities and keep a record of each run.
- **Changed dependencies.** Massdriver shows which of an instance's dependencies changed since its last provision.
- **Force-unlock an instance's state.** A new mutation releases a stuck state lock.
- **Release channel upgrades deploy only running instances.** Instances that were never deployed, are decommissioned, or have a pending decommission are skipped.
- **Dependencies that change from many to one.** When a bundle version turns a dependency from many to one, its connections are removed and the user picks one source. A release channel upgrade that does this waits for the user instead of deploying.
- **Refused deploys keep the stored params.** A deploy refused by params, secrets or connection checks no longer saves the submitted params on the instance.
- **Steps finish when their deployment ends.** Steps still running when a deployment ends are set to canceled or failed.
- **Alarm definitions stay as registered.** A cloud alarm changing state no longer overwrites the name, statistic and threshold a bundle registered, so alarms no longer show as drift.
- **Instance versions.** `Instance.deployedVersion` returns the last completed provision, and `Instance.lastAppliedVersion` returns the last provision that ran.
- **Deployment filters.** The V2 deployments query filters by deployment ID prefix and created time.
- **Policy condition typeahead.** Suggests `md-*` attribute values for policy conditions and counts the instances each value matches.
- **Group access view.** See what one group can do on each environment and instance.
- **Resource type producers and consumers.** See the bundles that produce and consume a resource type.
- **`md-organization` default tag.** Organizations can opt in to tagging cloud resources with their identifier.
- **Edit your name.** Users can set their first and last name, unless their account is provisioned through SCIM.
- **Costs per currency.** Cost summaries are returned per currency, and AWS cost reports are streamed and look up tags in each resource's region.
- **UI notices.** New projects, environments and deployments show notices in the UI.
- **Audit log retention.** Set `MD_AUDIT_LOG_RETENTION_DAYS` to drop audit log events older than that many days. Unset, every event is kept.
- **Background work settings.** `MD_ENVIRONMENT_DEPLOY_CONCURRENCY`, `MD_EVENT_DESTINATIONS_DELIVERY_CONCURRENCY`, `MD_INTEGRATION_RUN_CONCURRENCY` and `MD_DEPLOYMENT_LOG_COMPACTION_CONCURRENCY` set how much background work each pod runs at once. The defaults match previous behavior.
- **Trace sampling.** When an OTLP endpoint is set, Massdriver exports traces with errors, traces slower than `OTEL_TRACES_SLOW_MS` (default 1000), and 1 in `OTEL_TRACES_KEEP_ONE_IN` (default 4) of the rest. Set `OTEL_TRACES_KEEP_ONE_IN` to 1 to export every trace. GraphQL subscription deliveries and background jobs are traced, and events carry W3C trace context.
- **Faster queries.** Environment diagram and Constellation data, environment costs, dependency resolution and caller policies load in fewer queries.
- **Idle websocket connections close after 2 minutes.**
- **Maintenance:** dependency updates.

## UI 2.2.0

- **The Constellation.** A live map of your environments that grows as you explore, with environment costs, a search and view options it remembers, PNG export, a tour, and a replay of events you can scrub through. From a replay you can write up an alarm as a post-mortem.
- **Compliance and attestations.** Deployments show a compliance badge and a pass/fail bar with the failed rules and each scanner's pass, fail and suppressed counts. Plan-scan findings appear inline in the bundle file browser, pointing at their lines, resource and rule guide, with a picker to search, filter and choose the deployment.
- **Provenance and inventory.** Widgets show a deployment's provenance and attested compliance, and an Inventory tab lists an instance's cloud resources with full cloud IDs.
- **Signals, stash and widgets.** The instance Metadata tab is now Signals, showing stash values, notes, custom signals and widgets. Scorecards, health and freshness appear on canvas cards, and the canvas shows where widgets can go.
- **Runtimes.** Runtime catalog, version adoption colored by how many majors behind each version is, and runtimes on bundles and instances.
- **Environment on-call and leaderboard cards**, and links on instances.
- **Alarm blast radius.** The environment canvas highlights an alarm's blast radius, including upstream alarms on the full chain.
- **Changed dependencies.** Dependency handles changed since the last deploy are marked.
- **Notice bell.** A notification bell shows deployment notices and new projects and environments.
- **Event destinations.** The Event destinations tab is in Organization Settings, with forms for each adapter, how far behind each destination is, and a chart of delivered and failed events over the last 24 hours.
- **Integration runs.** Integrations show their run records.
- **Policy conditions.** Values for `md-*` conditions are suggested as you type, with how many instances each matches.
- **`md-organization`** is listed as a default tag option.
- **Environment defaults picker** hides development versions.
- **Fixes:** parameter defaults that use `$ref`, alarm names loading when an instance card opens, and smoother remote cursors on the environment canvas.
- **Maintenance:** dependency updates.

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

- **Back up Postgres and the Massdriver bucket together.** Encrypted values can be read only with the keys under `row-level-encryption/` in the Massdriver bucket. Keep that prefix free of expiration or lifecycle rules, and turn on object versioning if your storage supports it. If you move to a different storage backend, copy the whole bucket.
- **Key retention and backups.** A restored Postgres backup can decrypt only values whose keys still exist. If you keep Postgres backups longer than 30 days, set `MD_ENCRYPTION_KEY_RETENTION_DAYS` in `massdriver.additionalEnvs` to at least your backup retention.
- **Rolling back to 2.7.0 or earlier.** Versions before 2.8.0 read only plaintext values, which 2.8.0 clears. Before rolling back, restore the plaintext values on 2.8.0 by following [Rolling back to a version from before encryption](https://docs.massdriver.cloud/platform-operations/self-hosted/secret-encryption#rolling-back-to-a-version-from-before-encryption). If you roll back without the restore, the older version reads empty values: deployments get empty secrets, and event destinations and integrations have no credentials. Rolling back between versions that both have encryption needs no restore.
- **Event destination filters.** If an event destination or a downstream consumer matches on a renamed event type, update it to the new name.
- **Trace volume.** If you set `otel.otlp.endpoint`, Massdriver now samples traces as described above. To keep exporting every trace, add `OTEL_TRACES_KEEP_ONE_IN: "1"` to `massdriver.additionalEnvs`.
- **New settings.** The encryption key retention, audit log retention and background work settings above are set through `massdriver.additionalEnvs`.
