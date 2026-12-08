---
name: "Issue 1 — Azure Infra Provisioning-ACA"
about: "Deploy blank pages to one Azure Container App"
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
1. Confirm the target repository, remote starter commit, subscription, region, and resource names.
2. Approve costs and changes, then provision the resource group, Basic ACR, and ACA environment.
3. Configure the scoped deployment identity, enable ACR admin access, and securely set the workflow's ten repository secrets. Never paste secrets into chat.
4. Dispatch the existing **Azure Container Apps CI/CD** workflow on the approved branch and wait for the correlated run to succeed.
5. Verify the expected image/revision and HTTPS HTTP 200 with content matching the starter `index.html` at the deployed commit.
6. Update `azure_resource.md` with actual nonsecret resource details.

### Completion
- Record the deployed commit, successful workflow run URL, live URL, and content verification.
- Ask before committing/pushing, posting evidence, or closing this issue; do not assume its GitHub number is 1.
- Leave page development, later full-site deployment, and resource cleanup to their separate workshop tasks.
