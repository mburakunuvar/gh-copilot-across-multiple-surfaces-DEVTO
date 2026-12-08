# Updated Issues Reference

These are the issues defined by the manually triggered [Setup Demo Issues workflow](.github/workflows/setup-issues.yml). The numbers below indicate workflow order, not GitHub issue numbers.

The workflow checks each issue title and creates any missing issues, so it can be rerun after a partial failure. Labels indicate the intended work or agent; the workflow does not assign GitHub users.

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
- Issues 2 and 4-7 are completed directly on `main`; Issue 3 is the only page task that uses a pull request. Assign it to the GitHub Copilot cloud agent; the student marks the PR ready if it is a draft, reviews the changes and Copilot feedback, and merges it.
- Complete Azure Infra Provisioning-ACA and close the home and child page issues before Azure Deployment.
- Deploy the completed site manually with Azure CLI using the existing app and registry.
- Complete Azure Deployment before Azure Infra Review-ACA.
- Post concise Issue 9 findings as an issue comment; the full report is optional and local-only. The student reviews the summary and closes the issue.
- Clean up Azure resources only after the demo is complete and the live site is no longer needed. Verify the subscription and resource group, and stop if it contains unexpected resources.

## Page implementation rules (Issues 2-7)
- When creating issues manually, use the numbered [issue templates](.github/ISSUE_TEMPLATE/) and retain their implementation constraints.
- Each page issue changes only its own HTML file. Issue 2 must not style or edit the five child pages.
- Work directly on `main` for Issues 2 and 4-7; do not create a branch or pull request. Ensure the repository permits direct pushes. Issue 3 alone uses a pull request.
- Keep each page self-contained: plain HTML with optional CSS in an embedded `<style>` block, ordinary relative navigation links, and no shared stylesheet or other assets.
- Do not add JavaScript, frameworks, packages, build steps, nginx, Docker, or a local server for page development. Preview by opening each HTML file directly in a browser.
- Leave deployment files and Azure resources unchanged during page work. Azure provisioning, deployment, review, and cleanup remain separate exercises.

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