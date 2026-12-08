---
name: aca-infra-provisioner
description: 'Provision the initial Azure Container Apps infrastructure and deploy this workshop starter site unchanged. Use for "Deploy this project to Azure Container Apps.", initial ACA setup, Issue 1, or Azure Infra Provisioning-ACA. Not for later full-site redeployments, page development, infrastructure audits, or cleanup.'
---

# ACA infrastructure provisioner

Guide students through the initial **Azure Infra Provisioning-ACA** task.
Use Azure CLI and the repository's existing GitHub Actions workflow, not azd,
Bicep, a new application scaffold, or a separate deployment pipeline.

Follow these phases in order: preflight, approval, provisioning, deployment,
verification, and handoff. Do not mark a phase successful without evidence.

## Read first

Resolve these paths relative to this skill:

- [Student runbook](../../../template-azureapp.md): command reference and completion contract.
- [Provisioning issue](../../ISSUE_TEMPLATE/01-azure-setup.md).
- [Deployment workflow](../../workflows/azure-container-apps.yml): authoritative secret names, image tags, and deployment settings.
- [Dockerfile](../../../Dockerfile), [starter homepage](../../../index.html),
  and [resource inventory](../../../azure_resource.md).

Use the runbook's commands in a single Bash session where variables persist.
Never execute its whole checklist blindly: complete each approval/check first.

## 1. Preflight

- Check `az`, `gh`, `git`, `jq`, `curl`, and `cmp`. Check `az account show`,
  `gh auth status`, repository access, workflow availability, and repository
  Actions/secret-management permissions. Request installation/authentication
  only for missing prerequisites; never install tools globally without consent.
- Detect the student's repository with `gh repo view`, not a hardcoded upstream
  owner. Confirm the subscription, tenant, region, resource group, ACR,
  Container Apps environment, app name, deployment branch, and deployment
  service principal to reuse or create. Do not assume one visible subscription
  is the intended subscription.
- Inspect `azure_resource.md` for existing resources, then validate them against
  Azure. Never treat arbitrary CLI errors as "not found." Stop on authorization,
  policy, networking, conflicting-resource, or incompatible-configuration errors.
- Confirm required providers (`Microsoft.App`, `Microsoft.ContainerRegistry`,
  and `Microsoft.OperationalInsights` if logging is used) are registered and the
  `containerapp` CLI extension is available. Register/install missing components
  only after approval, then wait for readiness.
- Resolve the chosen remote branch to a full commit SHA. Compare its
  `index.html` with the local page, including uncommitted changes. It must be
  the student's intended raw starter homepage (currently headed
  `Welcome to the World of GH Copilot`), not a newly generated page.
  If it has been beautified, differs locally/remotely, or the branch moves,
  stop and ask which committed starter version to deploy. Never restore files,
  push content, or silently deploy different content.
- Explain that Actions builds the **remote committed branch**, not the local
  worktree. Preserve every HTML page and the nginx Dockerfile; serving the raw
  homepage still includes its existing linked pages.

## 2. Approval gate

Before any cloud or GitHub mutation, summarize:

- Target repository/branch/commit, subscription, tenant, region, and resource names.
- Resource group, Basic ACR, ACA environment, possible associated Log Analytics
  workspace, and one externally accessible app on port 80. The existing workflow
  runs one replica; this and registry/logging storage may incur ongoing costs.
- Resources/identities to create or reuse, role assignments, ACR admin enablement,
  and all repository secrets to create or overwrite.
- Demo authentication tradeoff: a service-principal client secret and ACR admin
  credentials preserve this workshop's workflow, but are not the recommended
  production OIDC/managed-identity design.

Obtain explicit approval. Do not rotate credentials, overwrite existing secrets,
create identities, grant roles, or enable ACR admin access without consent.
Never grant subscription-wide Contributor/Owner to simplify the exercise.

## 3. Provision and configure

Follow the [runbook](../../../template-azureapp.md):

1. Select the approved subscription; create or validate the resource group,
   Basic ACR, and Container Apps environment in the selected region.
2. Enable ACR admin access **before** retrieving its credentials.
3. Reuse an approved deployment identity, or create a dedicated service principal
   with Contributor scoped to the demo resource group. Creating an application
   requires directory permissions; assigning roles requires role-assignment
   permissions. If unavailable, stop and give the student the precise
   administrator action needed.
4. Check the registry permission mode. Grant only the appropriate registry push
   role at registry scope: `AcrPush` for legacy RBAC, or
   `Container Registry Repository Writer` for RBAC+ABAC. Confirm permissions and
   allow bounded propagation retries; never keep granting broader roles.
5. Set the workflow's ten secrets. Transfer generated credentials directly to
   `gh secret set` through stdin, with no shell tracing, secret output, tracked
   credential files, or secret values in chat/issue comments. For an existing
   identity, the student can enter its client secret in GitHub's secure settings
   UI; never ask them to paste it into chat. Secret names can be listed, but
   existing secret values cannot be read back.

Validate reused resource locations, environment identity, SKU, ingress settings,
and registry configuration. Stop before changing an unrelated existing app.
Report errors and partial state explicitly; never delete resources automatically.

## 4. Deploy the starter commit

- Confirm the approved remote branch still points to the expected SHA.
- Record existing dispatch run IDs, dispatch
  `Azure Container Apps CI/CD` with an explicit `--repo` and `--ref`, and
  discover the new run using the runbook's bounded correlation procedure.
- Require exactly one new `workflow_dispatch` run for the approved branch/SHA.
  Never select merely the latest run. On concurrent ambiguity, stop and ask the
  student to identify their run. Do not dispatch repeatedly to resolve discovery
  delays.
- Wait using `gh run watch --exit-status`; require conclusion `success`.
  For failure, inspect that run's failed logs without exposing credentials.
  Do not continue to successful handoff for failed/cancelled runs.
- The workflow already builds nginx, pushes a commit-tagged image, and creates
  the Container App. Do not pre-create a sample app or substitute a public demo image.

## 5. Verify the actual outcome

Use the runbook's bounded checks. Require:

1. Successful correlated workflow run with the approved `headSha`.
2. Successful ACA provisioning, matching latest/ready revision, and the expected
   ACR image `ghcp-demo-site:<first-seven-commit-characters>`.
3. External ingress targeting port 80 and a nonempty HTTPS FQDN.
4. HTTPS GET returns HTTP 200 **and** its body exactly matches `index.html`
   retrieved from the deployed commit. An HTTP-200 nginx welcome page is a failure.

Do not weaken checks after a failure. Diagnose the selected run/revision and
report remaining blockers. Remove only temporary files created by this execution.

## 6. Handoff

- After verification, update only actual nonsecret values in
  [azure_resource.md](../../../azure_resource.md).
- Report resource names, region, deployed commit, workflow run URL, live URL,
  successful response/content comparison, and remaining cost/cleanup reminder.
- Find the provisioning issue by exact title `Azure Infra Provisioning-ACA`;
  workshop order does not guarantee GitHub issue number 1.
- Obtain confirmation before committing, pushing, posting issue evidence, or
  closing the issue. If permitted, include only resource documentation in the
  commit and preserve unrelated student changes.
- Keep page development, later full-site redeployment, infrastructure auditing,
  and post-demo resource deletion out of this skill.

## Reference and invocation

This is an original workshop-specific workflow informed by Microsoft's
[Azure Skills](https://github.com/microsoft/azure-skills) preflight, approval,
validation, deployment, and handoff pattern. No Azure Skills plugin installation
is required. Do not invoke the generic azd preparation/deployment pipeline for
this CLI/Actions exercise.

Natural-language skill selection is model-dependent. If the deployment prompt
does not select this skill, explicitly say:
`Use the aca-infra-provisioner skill to deploy this project's starter site.`
