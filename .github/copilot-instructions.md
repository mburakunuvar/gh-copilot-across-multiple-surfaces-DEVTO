# Copilot instructions

## Project shape

This repository is an issue-driven GitHub Copilot demo. The site itself is six standalone HTML files: `index.html` links to five topic pages, and each topic page links back to the home page and to official references. Issues 2–7 build these pages independently.

The demo issue templates can be used manually, or `.github/workflows/setup-issues.yml` creates all ten issues and labels when run with `workflow_dispatch`. The remaining exercises are separate from page development: Issues 1 and 8 provision and update an Azure Container Apps deployment, Issue 9 reviews its infrastructure, and Issue 10 cleans it up. `template-azureapp.md` and the ACA skills define those operations; do not involve them in ordinary HTML page changes.

## Build, test, and lint

There are no application build, test, or lint scripts or dependencies configured in the repository. There is no single-test command. For page changes, open the relevant `.html` file directly in a browser and check its relative navigation and reference links; no local server is required.

To create the demo issues in a new repository:

```bash
gh workflow run "Setup Demo Issues" --repo <owner>/<repo>
gh issue list --repo <owner>/<repo>
```

For Azure deployment commands and verification, follow the applicable section of `template-azureapp.md` rather than adding deployment steps to page work.

## Page implementation conventions

- Keep each page issue scoped to its assigned HTML file. Issue 2 edits only `index.html`; each of Issues 3–7 edits only its own topic page.
- Keep pages self-contained and static. Use plain HTML; if page styling is part of the task, put CSS in that file's `<style>` block. Do not add shared stylesheets, scripts, frameworks, packages, build steps, or server configuration for page work.
- Preserve the existing semantic page shape: document metadata, a descriptive `<title>`, one `<main>` with an `<h1>`, concise explanatory text, and sections for official references where appropriate.
- Use relative links between local pages (`index.html` and the five topic pages). Topic pages include a `Back to Home` link. Keep external references pointed to the official source specified by the issue; links opened in a new tab use `target="_blank"` with `rel="noopener noreferrer"`.
- Use the issue template as the scope and content source for the assigned page. Do not update sibling pages, deployment files, or Azure resources unless the issue explicitly calls for it.
