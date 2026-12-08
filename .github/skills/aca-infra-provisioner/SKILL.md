---
name: aca-infra-provisioner
description: 'Provision the initial Azure Container Apps infrastructure and deploy this workshop starter site unchanged. Use for "Deploy this project to Azure Container Apps.", initial ACA setup, Issue 1, or Azure Infra Provisioning-ACA. Not for later full-site redeployments, page development, infrastructure audits, or cleanup.'
---

# ACA infrastructure provisioner

Deploy the workshop starter using Azure CLI and the existing GitHub Actions
workflow. Do not edit HTML, scaffold an app, add azd/Bicep, or create another
deployment pipeline.

## Read first

- [Runbook](../../../template-azureapp.md): commands and verification.
- [Issue template](../../ISSUE_TEMPLATE/01-azure-setup.md).
- [Deployment workflow](../../workflows/azure-container-apps.yml): secret names and image settings.
- [Dockerfile](../../../Dockerfile), [homepage](../../../index.html), and
  [resource inventory](../../../azure_resource.md).

Run the runbook in order in one Bash session. Do not execute provisioning commands
before approval.

## 1. Resolve defaults without a questionnaire

Check the runbook's tools, Azure CLI authentication, GitHub authentication,
repository access, workflow availability, and required providers/CLI extension.
Ask for sign-in only when missing; do not install tools without consent.

Propose these overridable defaults:

| Setting | Default |
|---|---|
| Subscription | Enabled subscription from `az account show` |
| Repository and branch | Current GitHub repository and its default branch |
| Region | `swedencentral` (Sweden Central) |
| Resource group | `live-demo-ghcp` |
| Environment / app | `cae-ghcp-demo` / `ca-ghcp-demo` |
| ACR / deployment identity | Repository/subscription-derived names from the runbook |

Use the student's repository, not a hardcoded upstream owner. Inspect existing
workshop resources and identities before proposing reuse. Check ACR availability.
Stop on access/policy errors or incompatible resources; do not interpret every
failed lookup as absence or silently change subscriptions.

Resolve the remote branch to a full commit SHA. Check that its homepage is the
intended raw starter and compare it with the local page. **CRLF/LF-only differences
are harmless:** report them briefly and continue without rewriting files. Ask
only for real content differences, a changed deployment ref, or other unresolved
conflicts. Actions deploys the remote commit, not local uncommitted changes.

## 2. Ask once, then continue

Show one compact plan containing:

- Repository, branch/commit, subscription name/ID, tenant, region, resource names.
- Basic ACR, ACA environment (and possible logging workspace), public app on
  port 80 with one replica, and ongoing cost warning.
- Identity to create/reuse, resource-group Contributor and registry-scoped push
  role, provider registration/extension installation if needed, ACR admin access,
  and the ten workflow secret names. Identify any existing secrets to overwrite.
- Client-secret/ACR-admin authentication is for this demo, not production.

**Immediately use the user-input tool** to offer **Approve the displayed plan**,
**Change details**, or **Cancel**. Do not end with "blocked awaiting approval."
If no input tool exists, request a short affirmative reply referring to the
displayed plan, never a long verbatim paragraph or credentials.

On approval, continue provisioning and workflow dispatch without another prompt
for already-approved operations. On changes, revise the plan and request approval.
On decline/cancel/no answer, make no mutations. Ask again only for a material
change of target, permissions, identity, or secret overwrites. Never grant
subscription-wide Contributor/Owner or rotate credentials to simplify the demo.

## 3. Provision and deploy

Follow the runbook:

1. Select the approved subscription; register missing providers/install the
   extension if approved. Create or reuse compatible workshop resources.
2. Enable ACR admin. Reuse an approved deployment identity, or create a new
   dedicated one only after checking that its name is unused. Do not run
   `create-for-rbac` against an existing identity and reset its credential.
3. Assign resource-group management access and the registry push role appropriate
   to its permission mode. Directory/RBAC permission denials require a precise
   administrator action, not broader permissions or an automatic retry loop.
4. Transfer credentials directly into the ten GitHub secrets without printing
   them, shell tracing, credential files, or secret values in chat. Preserve
   existing approved secrets when reuse is sufficient.
5. Recheck the approved SHA, dispatch the existing workflow once with explicit
   repository/ref, and correlate the new run by ID, event, branch, and SHA.
   Never select an unrelated latest run; stop on ambiguity.
6. Watch with `--exit-status` and require `success`. On failure, inspect that
   run's failed logs without exposing secrets and report the blocker/partial state.

Do not pre-create a sample app: the workflow builds nginx and creates the app.
Never delete resources automatically after a failure.

## 4. Verify and hand off

Use bounded readiness/HTTPS retries from the runbook. Require the expected
commit-tagged image, ready revision, external ingress on port 80, and HTTPS 200
with a body **byte-for-byte identical to the remote committed homepage**.
Line-ending tolerance applies only to local preflight, not live verification.
A default nginx welcome page is not success.

After verification, update actual nonsecret values in `azure_resource.md` and
report the commit, successful workflow URL, live URL, and resource names.
Find the provisioning issue by title, not a fixed GitHub number. Ask before
committing/pushing, posting evidence, or closing it. Page development, later
redeployments, audits, and post-demo deletion are separate tasks.

This self-contained demo follows the preflight/approval/verification pattern of
[Azure Skills](https://github.com/microsoft/azure-skills); no plugin is required.
If automatic selection fails, students can explicitly request:
`Use the aca-infra-provisioner skill to deploy this project's starter site.`
