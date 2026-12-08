---
name: "Issue 3 — GH Copilot in Web UI Page"
about: "Build the GH Copilot in Web UI child page"
title: "GH Copilot in Web UI Page"
labels: "coding-agent"
---

## Task
Build a child page for **GH Copilot in Web UI**.

- Title: **GH Copilot in Web UI**
- File name: `gh-copilot-web-ui.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Include links to:
	- https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent
	- https://docs.github.com/en/copilot/concepts/agents/code-review

## Implementation constraints
- Edit only `gh-copilot-web-ui.html`. Keep it a simple, self-contained static HTML page.
- Optional styling must use a `<style>` block inside this HTML file. Match the home page visually without creating a shared stylesheet or editing other pages.
- Include an ordinary relative `<a href="index.html">Back to Home</a>` link.
- No JavaScript, frameworks, packages, build steps, nginx, Docker, or local server setup is needed for this task. Do not change deployment files or Azure resources.
- Verify by opening this HTML file directly in a browser and checking the home and official reference links. Do not install tooling to preview or test the page.

## Assigned to
GitHub Copilot cloud agent on GitHub.com. The student assigns Copilot to this issue; the label alone does not assign it.

## Completion
1. The cloud agent creates a pull request targeting `main` and links it to this issue with a closing reference, such as `Closes #<issue-number>`. The agent does not merge it.
2. The student checks the changed file, marks the pull request ready if it is a draft, requests Copilot code review, and reviews the feedback.
3. The student merges the pull request when satisfied. GitHub closes this issue when the linked pull request is merged.
