
# GitHub Copilot Across Multiple Modes

A hands-on demo showcasing **GitHub Copilot across multiple modes** — CLI, Agent Mode (IDE), Coding Agent (Web UI), and Custom Agents — building, deploying, and managing a mini web application driven entirely by GitHub Issues.

---

## About This Demo

This demo walks through a realistic developer workflow driven by GitHub Issues. Each issue is assigned to a different Copilot mode — **Copilot CLI**, **Agent Mode (IDE)**, **Coding Agent (Web UI)**, or a **Custom Agent** — demonstrating how they collaborate across a single project. Deploy the site to Azure using the signed-in Azure CLI.

By the end of the demo, a small web app has been:
- **Built** (home page + five child pages, each tackled by a different Copilot mode)
- **Audited** by a custom infrastructure agent
- **Deployed** to Azure Container Apps using Azure CLI

### Content Pages

| Page | Topic | Source |
|---|---|---|
| **Home** (`index.html`) | Welcome to GH Copilot — overview with navigation to all child pages | — |
| **GH Copilot in VS Code** (`gh-copilot-vscode.html`) | Copilot agent concepts in VS Code | [How AI works in VS Code](https://code.visualstudio.com/docs/agents/concepts/overview) |
| **GH Copilot in Web UI** (`gh-copilot-web-ui.html`) | Cloud agent and code review in GitHub | [About GitHub Copilot cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent), [About GitHub Copilot code review](https://docs.github.com/en/copilot/concepts/agents/code-review) |
| **GH Copilot CLI** (`gh-copilot-cli.html`) | Using Copilot from terminal workflows | [Using GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview) |
| **GH Copilot SDK** (`gh-copilot-sdk.html`) | Integrating Copilot into apps and services | [github/copilot-sdk](https://github.com/github/copilot-sdk?utm_source=blog-cli-sdk-repo-cta&utm_medium=blog&utm_campaign=cli-sdk-jan-2026) |
| **GH Copilot App** (`gh-copilot-app.html`) | Releases and issues for Copilot app | [github/app](https://github.com/github/app) |

---

## Prerequisites

Before running this demo, make sure the following are in place:

- A GitHub repository with **10 issues** (see [Getting Started](#getting-started) below to create them)
- **GitHub Copilot** enabled on the account and the repository
- **Copilot CLI** installed and authenticated — verify with `gh auth status`
- **VS Code** with Copilot Agent Mode for IDE-based issues
- **GitHub.com** access for Coding Agent (Web UI) issues
- **Azure CLI** signed in to a subscription with permission to deploy Container Apps and build images

> 🎬 **The live demo starts at Issue 1.** All issues are worked through during the demo.

---

## Getting Started

Create the demo issues manually using the numbered [issue templates](.github/ISSUE_TEMPLATE/), or use the workflow below. Keep the implementation constraints in each page issue when copying its task into an agent.

After creating a new repo from this template, the **10 demo issues are not created automatically** — GitHub does not trigger workflows on the initial commit from a template.

Run this command once to seed all issues and labels:

```bash
gh workflow run "Setup Demo Issues" --repo <owner>/<your-new-repo>
```

After ~30 seconds, verify the issues were created:

```bash
gh issue list --repo <owner>/<your-new-repo>
```

> 💡 You can also trigger the workflow from the **Actions** tab → **Setup Demo Issues** → **Run workflow**.

---

## Demo Scenarios

### Page development rules (Issues 2-7)

- Build simple, self-contained HTML pages. Optional CSS belongs in a `<style>` block inside each page.
- Each issue edits only its own HTML file. Issue 2 links to the existing child pages; Issues 3-7 handle those pages individually.
- Issue 3 is the only page task that uses a pull request. Issues 2 and 4-7 are done directly on `main`; ensure the student has push access and the repository allows direct pushes to `main`.
- No JavaScript, frameworks, dependencies, shared stylesheets, build steps, or local web server are needed.
- Open the HTML files directly in a browser to preview them and check their links.
- Do not configure nginx, Docker, or Azure as part of page development. The existing container setup is only for the separate Azure exercises (Issues 1, 8, 9, and 10).

### Issue 1 — Azure Infra Provisioning-ACA
**Label**: `init-demo`

Ask Copilot: **Deploy this project to Azure Container Apps.** The
[provisioning skill](.github/skills/aca-infra-provisioner/SKILL.md) uses your
Azure CLI session to deploy the raw starter site. See the [runbook](template-azureapp.md).
No app registration, client secret, GitHub deployment secrets, or local Docker is required.

---

### Issue 2 — Scaffold and Beautify the Home Page
**Label**: `copilot-cli`

Scaffold and beautify only `index.html` as an **Explore GitHub Copilot across multiple modes** overview page with five ordinary navigation links, optionally styled as buttons, linking to these child pages: GH Copilot in VS Code, GH Copilot in Web UI, GH Copilot CLI, GH Copilot SDK, GH Copilot App. Do not edit the child pages in this issue.
After checking the page and its links, commit and push directly to `main`, then close the issue.

---

### Issue 3 — GH Copilot in Web UI Page
**Label**: `coding-agent`

Build a child page for GH Copilot in Web UI, following the home page's structure and style. Assign the issue to the GitHub Copilot cloud agent; the label alone does not assign it. The agent creates a pull request targeting `main`; the student checks the changed file, marks it ready if it is a draft, requests Copilot code review, reviews the feedback, and merges when satisfied. The linked issue closes when the pull request is merged.

---

### Issue 4 — GH Copilot in VS Code Page
**Label**: `agent-mode`

Build a child page for GH Copilot in VS Code, following the same structure and style as the home page. Use Copilot Agent Mode (IDE), then commit and push directly to `main` and close the issue.

---

### Issue 5 — GH Copilot CLI Page
**Label**: `copilot-cli`

Build a child page for GH Copilot CLI, following the same structure and style as the home page. Commit and push directly to `main`, then close the issue.

---

### Issue 6 — GH Copilot SDK Page
**Label**: `copilot-cli`

Build a child page for GH Copilot SDK, following the same structure and style as the home page. Commit and push directly to `main`, then close the issue.

---

### Issue 7 — GH Copilot App Page
**Label**: `copilot-cli`

Build a child page for GH Copilot App, following the same structure and style as the home page. Commit and push directly to `main`, then close the issue.

---

### Issue 8 — Azure Deployment
**Label**: `copilot-cli`

> **⚠️ Prerequisite**: Issues #2–#7 must be closed before deployment. Issue #1 (Azure Infra Provisioning-ACA) must be completed first.

Once the pages are ready, follow the runbook's **Later: deploy the completed site**
section to redeploy with Azure CLI and verify the live site.

---

### Issue 9 — Azure Infra Review-ACA
**Label**: `aca-infra-auditor`

Run an Azure Container Apps infrastructure review using the custom agent `aca-infra-auditor.agent`. Post a concise summary of actionable recommendations as an issue comment; the full report is optional and local-only. Review the summary, then close the issue.

---

### Issue 10 — Clean Up Azure Resources
**Label**: `post-demo`

After the demo is complete, verify the subscription and resource group against `azure_resource.md`. Delete the resource group only if it contains demo resources exclusively; stop if anything unexpected is present.

---

## Multi-Mode Workflow

Issues are spread across four Copilot modes, demonstrating how they work together:

| Mode | Label | Issues |
|---|---|---|
| **Copilot CLI** | `copilot-cli` | 2, 5, 6, 7, 8 |
| **Agent Mode (IDE)** | `agent-mode` | 4 |
| **Coding Agent (Web UI)** | `coding-agent` | 3 |
| **Custom Agent** | `aca-infra-auditor` | 9 |

Issue 8 is deployed manually with Azure CLI after all page issues are complete.
Issue 9 is run manually after deployment is verified. Closing issues does not
trigger deployment.

---

## Quick Reference

| Issue | Task | Label |
|---|---|---|
| 1 | Azure Infra Provisioning-ACA | `init-demo` |
| 2 | Scaffold & Beautify Home Page | `copilot-cli` |
| 3 | GH Copilot in Web UI Page | `coding-agent` |
| 4 | GH Copilot in VS Code Page | `agent-mode` |
| 5 | GH Copilot CLI Page | `copilot-cli` |
| 6 | GH Copilot SDK Page | `copilot-cli` |
| 7 | GH Copilot App Page | `copilot-cli` |
| 8 | Azure Deployment | `copilot-cli` |
| 9 | Azure Infra Review-ACA | `aca-infra-auditor` |
| 10 | Clean Up Azure Resources | `post-demo` |

---

## Repo Contents

| File | Description |
|---|---|
| `README.md` | This file |
| `Dockerfile` | Container image definition for Azure Container Apps deployment |
| `index.html` | Home page — GitHub Copilot overview with navigation |
| `gh-copilot-vscode.html` | Child page — GH Copilot in VS Code |
| `gh-copilot-web-ui.html` | Child page — GH Copilot in Web UI |
| `gh-copilot-cli.html` | Child page — GH Copilot CLI |
| `gh-copilot-sdk.html` | Child page — GH Copilot SDK |
| `gh-copilot-app.html` | Child page — GH Copilot App |
| `template-azureapp.md` | Reusable runbook for Azure Container Apps setup (Issue #1) |
| `azure_resource.md` | Azure resource details (filled in during Issue #1) |
| `.github/workflows/setup-issues.yml` | Creates issues and labels — trigger manually after using the template (see [Getting Started](#getting-started)) |
| `.github/agents/aca-infra-auditor.agent.md` | Custom agent for auditing Azure Container Apps deployments |
