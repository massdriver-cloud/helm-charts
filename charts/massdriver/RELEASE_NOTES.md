# Massdriver Chart 0.4.2

**Massdriver:** 2.9.0 · **UI:** 2.2.1

This release ships Massdriver 2.9.0 and UI 2.2.1 with fixes to AWS cost reports.

## Massdriver 2.9.0

- **AWS costs without cost allocation tags.** Each line item takes `md-instance` from the report's cost allocation column when it has a value there. The Resource Groups Tagging API supplies the rest, including resources the report names by instance ID, volume ID or bucket name. The `md-package` column is no longer read.
- **Savings Plan and Reserved Instance usage.** Covered usage is priced at its effective cost.
- **AWS cost report at any path.** Massdriver finds the report's manifest anywhere in the bucket. During the first 5 days of a month it also reads last month's report again, because AWS keeps revising it.
- **Run history for AWS costs.** A failed tag lookup fails the run. A successful run records how much cost it attributed and how many resources with cost have no `md-instance` tag.
- **Integration events.** Creating, changing, enabling, disabling and deleting an integration is recorded as an event. Credentials are left out.
- **`Deployment.rollbackOf`.** The V2 API returns the deployment that a rollback came from.
- **Adding a member to a group.** An organization member who is in no group is added to the group directly, instead of getting an invitation.
- **Inventory cloud IDs.** An inventory resource's cloud ID comes only from its CycloneDX `bom-ref`.
- **Integration run summary.** `IntegrationRun.message` is now `IntegrationRun.summary` in the V2 API. It holds a failed run's error or what a successful run attributed.

## UI 2.2.1

- **Integration runs.** A run's result shows in a Summary column instead of an Error column.

## Upgrading

- `IntegrationRun.message` is removed from the V2 API. Clients must select `summary`.
- The AWS cost integration's IAM role or user needs `tag:GetResources`. The integration module grants it.
- AWS costs are attributed only to resources tagged `md-instance`. Organizations that still use the legacy default tags tag resources only with `md-package`, and get no AWS costs.
