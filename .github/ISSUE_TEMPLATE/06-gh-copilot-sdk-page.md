---
name: "Issue 6 — GH Copilot SDK Page"
about: "Build the GH Copilot SDK child page"
title: "GH Copilot SDK Page"
labels: "copilot-cli"
---

## Task
Build a child page for **GH Copilot SDK**.

- Title: **GH Copilot SDK**
- File name: `gh-copilot-sdk.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Use https://github.com/github/copilot-sdk?utm_source=blog-cli-sdk-repo-cta&utm_medium=blog&utm_campaign=cli-sdk-jan-2026 for content.

## Implementation constraints
- Edit only `gh-copilot-sdk.html`. Keep it a simple, self-contained static HTML page.
- Optional styling must use a `<style>` block inside this HTML file. Match the home page visually without creating a shared stylesheet or editing other pages.
- Include an ordinary relative `<a href="index.html">Back to Home</a>` link.
- No JavaScript, frameworks, packages, build steps, nginx, Docker, or local server setup is needed for this task. Do not change deployment files or Azure resources.
- Verify by opening this HTML file directly in a browser and checking the home and official reference links. Do not install tooling to preview or test the page.

## Assigned to
GitHub Copilot CLI

## Completion
Work directly on `main`; do not create a branch or pull request. Pull the latest `main` before editing, then commit and push the change to `main`. After checking the page and its links, close this issue.
