---
name: aca-infra-provisioner
description: 'Provision Azure Container Apps and deploy the unchanged local starter site for Issue 1. Use for "Deploy this project to Azure Container Apps." or initial ACA setup, not later full-site deployment, auditing, or cleanup.'
---

# ACA infrastructure provisioner

Deploy the existing local starter site with the student's Azure CLI session.
Follow the [runbook](../../../template-azureapp.md); read the
[Dockerfile](../../../Dockerfile), [homepage](../../../index.html), and
[resource inventory](../../../azure_resource.md) first.

Do not edit the pages or create an app registration, client secret, GitHub
Actions workflow, GitHub secrets, or separate deployment identity. Do not use
`--repo`, which sets up GitHub Actions. Local Docker is not required.

## Preflight

- Check `az`, `curl`, `cmp`, and an authenticated, enabled subscription from
  `az account show`. Ask the student to sign in only if needed.
- Propose that active subscription, `swedencentral`, resource group
  `live-demo-ghcp`, environment `cae-ghcp-demo`, and app `ca-ghcp-demo`.
  Allow overrides. Check the `containerapp` extension and required providers.
- Inspect the raw local starter files. If the homepage has meaningful edits or
  is no longer the starter, stop and ask; CRLF/LF-only differences are harmless.
  Never reset, overwrite, or silently deploy another version. Local source, not
  a remote Git commit, is the deployment source.
- Inspect existing resources before reuse. Stop on permission errors, name
  collisions, or incompatible/unrelated resources; do not assume an error
  means a resource is absent. Never overwrite an unrelated app or registry.

## Approval

Show the selected subscription, region and names, the local source, public
port 80, and the proposed resources: resource group, Container Apps environment,
app, ACR for the remote image build, and the Log Analytics workspace the CLI
may create. Explain ongoing costs and any required provider/extension setup.
The CLI may configure registry authentication; never print its credentials.
It may require permissions for resource creation and registry image pulls.

Immediately offer **Approve**, **Change details**, or **Cancel** using the
available user-input tool. If unavailable, request a short affirmative reply.
On approval, proceed without repeated prompts for the approved scope. If the
plan changes materially, obtain approval for the revised plan. Decline or no
answer means no mutations.

## Deploy and verify

- Follow the runbook to stage only the existing Dockerfile and root HTML files,
  then run `az containerapp up --source` with the approved resource names.
  It builds in Azure; do not upload the entire repository or unrelated files.
- Retrieve actual resource details, wait for the app, and verify HTTPS 200 and
  exact response-body equality with the staged `index.html`. Check external
  ingress on port 80. Never report success for a default nginx page.
- Update nonsecret `azure_resource.md` fields only after verification and report
  the live URL and actual resources. On failure, report the error and any
  partially created resources. Never delete Azure resources automatically.
- Ask before committing/pushing documentation, posting issue evidence, or
  closing an issue. Later full-site deployment follows the runbook's separate
  redeployment section; it reuses the existing app and registry.

If automatic selection does not occur, say:
`Use the aca-infra-provisioner skill to deploy this project's starter site.`
