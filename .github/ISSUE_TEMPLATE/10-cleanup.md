---
name: "Issue 10 — Clean Up Azure Resources"
about: "Delete all Azure resources after the demo is complete"
title: "Clean Up Azure Resources"
labels: "post-demo"
---

## Task
After the demo is complete, delete all Azure resources to avoid unnecessary costs.

### Steps
1. Use `azure_resource.md` to identify the demo subscription and resource group. In the Azure Portal, select that subscription and verify the resource group name.
2. Check that the resource group contains only resources created for this demo. If it contains anything unexpected, stop and ask before deleting.
3. Delete the verified resource group and confirm.
4. Verify the Container App, Container Apps environment, Container Registry, and associated demo resources are removed.

> ⚠️ Only do this after the demo is fully complete and you no longer need the live URL.
