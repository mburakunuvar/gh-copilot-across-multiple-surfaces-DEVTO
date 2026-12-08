# Updated Issues Reference

These are the issues defined by the manually triggered [Setup Demo Issues workflow](.github/workflows/setup-issues.yml). The numbers below indicate workflow order, not GitHub issue numbers.

The workflow skips creating all issues if an open or closed issue has "Azure Infra Provisioning-ACA" in its title. Labels indicate the intended work or agent; the workflow does not assign GitHub users.

## Issue titles and labels
1. Azure Infra Provisioning-ACA (`init-demo`)
2. Scaffold and Beautify the Home Page (`copilot-cli`)
3. GH Copilot in Web UI Page (`coding-agent`)
4. GH Copilot in VS Code Page (`agent-mode`)
5. GH Copilot CLI Page (`copilot-cli`)
6. GH Copilot SDK Page (`copilot-cli`)
7. GH Copilot App Page (`copilot-cli`)
8. Azure Deployment (`copilot-cli`)
9. Azure Infra Review-ACA (`aca-infra-auditor`)
10. Clean Up Azure Resources (`post-demo`)

## Order of work
- Start Azure Infra Provisioning-ACA with **"Deploy this project to Azure Container Apps."**
  The [provisioning skill](.github/skills/aca-infra-provisioner/SKILL.md) proposes
  the active Azure CLI subscription, Sweden Central, and `live-demo-ghcp`, then
  asks for one deployment approval. It deploys the local starter without GitHub
  deployment secrets or Actions. See the [runbook](template-azureapp.md).
- Complete Azure Infra Provisioning-ACA and close the home and child page issues before Azure Deployment.
- Deploy the completed site manually with Azure CLI using the existing app and registry.
- Complete Azure Deployment before Azure Infra Review-ACA.
- Clean up Azure resources only after the demo is complete and the live site is no longer needed.

## Home page button targets
1. GH Copilot in VS Code -> gh-copilot-vscode.html
2. GH Copilot in Web UI -> gh-copilot-web-ui.html
3. GH Copilot CLI -> gh-copilot-cli.html
4. GH Copilot SDK -> gh-copilot-sdk.html
5. GH Copilot App -> gh-copilot-app.html

## Child page source links
- GH Copilot in VS Code: https://code.visualstudio.com/docs/agents/concepts/overview
- GH Copilot in Web UI:
	- https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent
	- https://docs.github.com/en/copilot/concepts/agents/code-review
- GH Copilot CLI: https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview
- GH Copilot SDK: https://github.com/github/copilot-sdk?utm_source=blog-cli-sdk-repo-cta&utm_medium=blog&utm_campaign=cli-sdk-jan-2026
- GH Copilot App: https://github.com/github/app