---
name: "Issue 2 — Scaffold and Beautify the Home Page"
about: "Scaffold and beautify index.html as an Explore GitHub Copilot overview"
title: "Scaffold and Beautify the Home Page"
labels: "copilot-cli"
---

## Task
Scaffold and beautify the existing `index.html` as an **Explore GitHub Copilot** overview page with:
- Title: **Explore GitHub Copilot across multiple modes**
- Explore GitHub Copilot across multiple modes — IDE, Web UI, CLI, SDK, and App.
- Five navigation buttons linking to:
  1. **GH Copilot in VS Code** → `gh-copilot-vscode.html`
  2. **GH Copilot in Web UI** → `gh-copilot-web-ui.html`
  3. **GH Copilot CLI** → `gh-copilot-cli.html`
  4. **GH Copilot SDK** → `gh-copilot-sdk.html`
  5. **GH Copilot App** → `gh-copilot-app.html`

The five topic pages already exist. Link to them, but leave their content and styling to their own issues.

## Implementation constraints
- Edit only `index.html`. Keep it a simple, self-contained static HTML page.
- Optional styling must use a `<style>` block inside this HTML file. Do not create a shared stylesheet or other assets.
- Use ordinary relative `<a>` links for navigation; they may be styled as buttons.
- No JavaScript, frameworks, packages, build steps, nginx, Docker, or local server setup is needed for this task. Do not change deployment files or Azure resources.
- Verify by opening `index.html` directly in a browser and checking all five navigation links. Do not install tooling to preview or test the page.

## Assigned to
GitHub Copilot CLI

## Completion
Work directly on `main`; do not create a branch or pull request. After checking the page and its links, commit and push the change to `main`, then close this issue.
