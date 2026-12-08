---
name: "Issue 1 — Azure Infra Provisioning-ACA"
about: "Deploy the raw starter site to one Azure Container App"
title: "Azure Infra Provisioning-ACA"
labels: "init-demo"
---

## Task
Deploy the existing raw starter site as one container on Azure Container Apps.
Do not modify or beautify `index.html` or the child pages.

### Start with Copilot

> Deploy this project to Azure Container Apps.

Use the repository-local `aca-infra-provisioner` skill at
`.github/skills/aca-infra-provisioner/SKILL.md` and the `template-azureapp.md` runbook.
If automatic selection does not occur, explicitly ask Copilot to use the skill.

### Steps
1. Use the active `az login` subscription, Sweden Central, and resource group `live-demo-ghcp` by default; override them if needed.
2. Confirm the local files are the raw starter site. Review the proposed public app, required resources, and ongoing costs, then choose **Approve**, **Change details**, or **Cancel**.
3. Use Azure CLI to build and deploy the local site directly. The CLI creates or reuses the app, Container Apps environment, registry, and potentially a logging workspace.
4. Verify the live HTTPS homepage matches the deployed starter snapshot, and update `azure_resource.md` with actual nonsecret resource details.

No app registration, client secret, GitHub Actions, GitHub secrets, or local Docker is required.

### Completion
- Record the live URL, resource details, and content verification.
- Ask before committing/pushing, posting evidence, or closing this issue; do not assume its GitHub number is 1.
- Leave page development, later full-site deployment, and resource cleanup to their separate workshop tasks.
