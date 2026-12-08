# Azure Container Apps demo runbook

## Initial starter deployment

In Copilot Agent Mode, say:

> Deploy this project to Azure Container Apps.

The [aca-infra-provisioner skill](.github/skills/aca-infra-provisioner/SKILL.md)
uses your existing Azure CLI session. If it is not selected automatically, ask
Copilot to use the skill by name.

This deploys the **local raw starter site** unchanged. It does not need GitHub
authentication, an app registration, a client secret, GitHub Actions, or local
Docker. If the starter has meaningful edits, stop and clarify which version to
deploy; CRLF/LF-only differences are fine. Never reset student work.

The CLI builds the existing Dockerfile in Azure. The resource group, Container
Apps environment, Container App, ACR, and possibly a Log Analytics workspace
can incur costs. The app is public on port 80. The CLI may configure registry
authentication; do not display or share registry credentials.

### 1. Preflight and approval

Use Bash with Azure CLI (including the `containerapp` extension), `jq`, `curl`,
and `cmp`. If `az account show` fails, sign in with `az login`. The account needs
permissions to create the resources and build/pull the image. Some CLI versions
may also require role-assignment permissions for registry authentication.

```bash
set -euo pipefail
az account show --query '{name:name,id:id,tenant:tenantId,state:state}' -o table
SUBSCRIPTION_ID=$(az account show --query id -o tsv)
if [ "$(az account show --query state -o tsv)" != Enabled ]; then
  echo "Select an enabled Azure subscription before continuing." >&2
  exit 1
fi
LOCATION=swedencentral
RESOURCE_GROUP=live-demo-ghcp
ENVIRONMENT=cae-ghcp-demo
APP=ca-ghcp-demo
```

Confirm the selected subscription is enabled and inspect existing resources
before reusing them. Check the `Microsoft.App`, `Microsoft.ContainerRegistry`,
and `Microsoft.OperationalInsights` providers and `containerapp` extension.
Ask before installing the extension or registering a provider. Stop on permission
errors or unrelated/incompatible resources; don't interpret every error as
resource absence.

If needed and approved, use `az extension add --name containerapp` and
`az provider register --namespace <namespace> --subscription "$SUBSCRIPTION_ID" --wait`.

Present the selected subscription, names, local source, public ingress, costs,
resources to create or reuse, and any provider/extension changes. Immediately
offer **Approve / Change details / Cancel**. After approval, proceed without
repeating the same question. Do not proceed without approval or if the plan
changes materially.

### 2. Build and deploy

Run from the repository root in the **same Bash session**, after approval. The
temporary context contains only the Dockerfile and HTML files, not the whole
repository. Do not run with shell tracing.

```bash
BUILD_DIR=$(mktemp -d)
trap 'rm -f -- "$BUILD_DIR"/Dockerfile "$BUILD_DIR"/*.html; rmdir -- "$BUILD_DIR"' EXIT
cp -- Dockerfile ./*.html "$BUILD_DIR/"
test -s "$BUILD_DIR/index.html"
az account set --subscription "$SUBSCRIPTION_ID"
az group create --name "$RESOURCE_GROUP" --location "$LOCATION" --output none
az containerapp up --name "$APP" --resource-group "$RESOURCE_GROUP" \
  --location "$LOCATION" --environment "$ENVIRONMENT" \
  --source "$BUILD_DIR" --ingress external --target-port 80
```

`az containerapp up --source` uses the Dockerfile and builds remotely in ACR.
It creates or reuses the environment and registry. The CLI may choose their
actual associated resource names; inspect them rather than guessing. If it
fails, report the error and partial resources; do not automatically delete them.

### 3. Verify and record

In the same shell, check the deployed app and its registry:

```bash
VERIFIED=false
for attempt in {1..12}; do
  APP_JSON=$(az containerapp show --name "$APP" --resource-group "$RESOURCE_GROUP" -o json)
  if printf '%s' "$APP_JSON" | jq -e \
    '.properties.provisioningState == "Succeeded" and
     (.properties.latestRevisionName | type == "string" and length > 0) and
     .properties.latestRevisionName == .properties.latestReadyRevisionName and
     .properties.configuration.ingress.external == true and
     .properties.configuration.ingress.targetPort == 80 and
     (.properties.configuration.ingress.fqdn | type == "string" and length > 0)' >/dev/null; then
    FQDN=$(printf '%s' "$APP_JSON" | jq -er .properties.configuration.ingress.fqdn)
    if STATUS=$(curl --silent --show-error --fail --connect-timeout 10 --max-time 20 \
      --output "$BUILD_DIR/response.html" --write-out '%{http_code}' "https://$FQDN/"); then
      if [ "$STATUS" = 200 ] && cmp -s "$BUILD_DIR/index.html" "$BUILD_DIR/response.html"; then
        VERIFIED=true
        break
      fi
    fi
  fi
  echo "Waiting for the ready app and matching homepage (attempt $attempt)." >&2
  sleep 5
done
if [ "$VERIFIED" != true ]; then
  echo "Live homepage did not match the deployed snapshot." >&2
  exit 1
fi
printf 'Verified: https://%s/\n' "$FQDN"
REGISTRY_SERVER=$(printf '%s' "$APP_JSON" | jq -er \
  '.properties.template.containers[0].image | split("/")[0] | select(length > 0)')
az acr list -o json | jq -e --arg server "$REGISTRY_SERVER" \
  '[.[] | select(.loginServer == $server)] | if length == 1 then .[0] | {name,loginServer,resourceGroup,location} else error("Expected one matching ACR") end'
printf '%s' "$APP_JSON" | jq '{environment: .properties.managedEnvironmentId, image: .properties.template.containers[0].image}'
```

Require successful provisioning, external ingress targeting port 80, and a
ready revision as well as the exact HTTP response match. Record the actual
subscription, resource group, app, environment, registry name/login server,
region, and URL in [azure_resource.md](azure_resource.md) only after success.
Remove the temporary context:

```bash
rm -f -- "$BUILD_DIR"/Dockerfile "$BUILD_DIR"/*.html
rmdir -- "$BUILD_DIR"
trap - EXIT
```

Report the URL and resource names. Ask before committing/pushing documentation,
posting issue evidence, or closing an issue. Resource cleanup is a separate
post-demo task.

## Later: deploy the completed site

Once the page issues are complete, use the same signed-in Azure subscription,
resource group, environment, app, and registry recorded in `azure_resource.md`.
Confirm the completed local files and obtain approval before updating the app.
Do not run the initial-provisioning skill, create another registry, or trigger
GitHub Actions.

Set `SUBSCRIPTION_ID`, `RESOURCE_GROUP`, `ENVIRONMENT`, and `APP` to the recorded
values. Set `REGISTRY_SERVER` to the recorded ACR login server. Confirm these
values refer to the original workshop resources before updating the app.

```bash
set -euo pipefail
az account set --subscription "$SUBSCRIPTION_ID"
APP_JSON=$(az containerapp show --name "$APP" --resource-group "$RESOURCE_GROUP" -o json)
printf '%s' "$APP_JSON" | jq -e --arg server "$REGISTRY_SERVER" \
  '.properties.template.containers[0].image | startswith($server + "/")'
printf '%s' "$APP_JSON" | jq -e --arg env "$ENVIRONMENT" \
  '.properties.managedEnvironmentId | ascii_downcase | endswith("/managedenvironments/" + ($env | ascii_downcase))'
az acr show --name "${REGISTRY_SERVER%%.*}" --query '{name:name,loginServer:loginServer,resourceGroup:resourceGroup}' -o json
BUILD_DIR=$(mktemp -d)
trap 'rm -f -- "$BUILD_DIR"/Dockerfile "$BUILD_DIR"/*.html; rmdir -- "$BUILD_DIR"' EXIT
cp -- Dockerfile ./*.html "$BUILD_DIR/"
test -s "$BUILD_DIR/index.html"
az containerapp up --name "$APP" --resource-group "$RESOURCE_GROUP" \
  --environment "$ENVIRONMENT" --registry-server "$REGISTRY_SERVER" \
  --source "$BUILD_DIR" --ingress external --target-port 80
```

Repeat the verification above against this new snapshot, then open the live
homepage and verify all five navigation links. Remove the temporary context.
If registry authentication or build fails, report the error; don't silently
create a new registry, switch subscriptions, or configure GitHub secrets.

Reference: [Microsoft's local-source Container Apps quickstart](https://learn.microsoft.com/azure/container-apps/quickstart-code-to-cloud).
