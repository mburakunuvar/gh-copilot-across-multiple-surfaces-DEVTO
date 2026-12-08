# Initial Azure Container Apps provisioning

## Student entry point

In Copilot Agent Mode, enter:

> Deploy this project to Azure Container Apps.

The repository-local [aca-infra-provisioner skill](.github/skills/aca-infra-provisioner/SKILL.md)
guides the initial **Azure Infra Provisioning-ACA** task. If automatic selection
does not occur, enter:

> Use the aca-infra-provisioner skill to deploy this project's starter site.

The older prompt `address issue #1 Azure Infra Provisioning-ACA (Pre-demo) based on template-azureapp.md`
is also understood, but find the actual issue by title rather than assuming its number.

## Scope and approvals

Deploy the existing raw `index.html` and existing linked HTML pages with the
current nginx Dockerfile and **Azure Container Apps CI/CD** workflow. Do not
beautify pages, scaffold an application, introduce azd/Bicep, or change the
deployment pipeline. Later full-site deployment is a separate workshop task.

Confirm the repository, remote branch/commit, subscription, tenant, region,
resource names, and identity before execution. Actions deploys committed remote
content, not uncommitted local edits. Stop if the remote homepage is no longer
the intended starter page or differs from the local page; do not reset student work.

Obtain approval before provisioning, provider registration, identity/role changes,
enabling ACR admin access, or setting/overwriting repository secrets. Basic ACR,
the app's one replica, and any associated Log Analytics workspace can incur costs.
This exercise retains client-secret and registry-admin authentication for workshop
compatibility; production deployments should prefer OIDC and managed identity.
Do not delete resources during provisioning.

## Manual fallback: preflight and inputs

Use Bash with `az`, `gh`, `git`, `jq`, `curl`, and `cmp` available. Authenticate
with `az login` and `gh auth login` if needed. Confirm permission to manage the
demo resources, set repository secrets, and dispatch Actions.

Run the following sections in the **same shell session**. Replace all placeholder
values first. Never enable `set -x` or print credentials.

```bash
set -euo pipefail
REPO=$(gh repo view --json nameWithOwner --jq .nameWithOwner)
SUBSCRIPTION_ID="<subscription-id>"
LOCATION="<region>"
RESOURCE_GROUP="<resource-group>"
ACR_NAME="<globally-unique-registry-name>"
CONTAINERAPPS_ENV="<environment-name>"
CONTAINER_APP_NAME="<app-name>"
DEPLOY_REF="<remote-branch>"
WORKFLOW="azure-container-apps.yml"

az account show --query '{subscription:id,tenant:tenantId,name:name}'
gh auth status
gh workflow view "$WORKFLOW" --repo "$REPO"
gh secret list --repo "$REPO"
EXPECTED_SHA=$(gh api "repos/$REPO/commits/$DEPLOY_REF" --jq .sha)
```

Inspect the remote `index.html` at `EXPECTED_SHA` and compare it with the local
file before approving deployment. Confirm that it is the raw starter page, not
the later beautified homepage. Reconfirm if the selected branch changes.

Check `az extension show --name containerapp` and provider registration:

```bash
az provider show --namespace Microsoft.App --query registrationState -o tsv
az provider show --namespace Microsoft.ContainerRegistry --query registrationState -o tsv
az provider show --namespace Microsoft.OperationalInsights --query registrationState -o tsv
```

If needed, after approval use `az extension add --name containerapp` and
`az provider register --namespace <namespace> --wait`. Do not suppress errors or
assume an authorization failure means a resource is absent.

## Provision approved resources

Inspect existing resources before creation/reuse; validate subscription, names,
region, Basic registry SKU, environment, and any existing app ownership/configuration.
Do not overwrite incompatible resources.

```bash
az account set --subscription "$SUBSCRIPTION_ID"
az group create --name "$RESOURCE_GROUP" --location "$LOCATION" --output none
az acr create --name "$ACR_NAME" --resource-group "$RESOURCE_GROUP" \
  --location "$LOCATION" --sku Basic --output none
az acr update --name "$ACR_NAME" --resource-group "$RESOURCE_GROUP" \
  --admin-enabled true --output none
az containerapp env create --name "$CONTAINERAPPS_ENV" \
  --resource-group "$RESOURCE_GROUP" --location "$LOCATION" --output none
RG_ID=$(az group show --name "$RESOURCE_GROUP" --query id -o tsv)
ACR_ID=$(az acr show --name "$ACR_NAME" --resource-group "$RESOURCE_GROUP" --query id -o tsv)
ACR_LOGIN_SERVER=$(az acr show --name "$ACR_NAME" --resource-group "$RESOURCE_GROUP" \
  --query loginServer -o tsv)
TENANT_ID=$(az account show --query tenantId -o tsv)
```

## Deployment identity and secrets

Prefer an approved existing dedicated service principal. It needs resource
management permissions on this resource group and image-push permissions on
this registry. Do not use subscription-wide Contributor/Owner. Check inherited
assignments and the registry's permission mode before adding roles.

For a **new**, explicitly approved identity only, the following captures its
credential without printing it. Application creation requires directory
permissions; role assignment requires appropriate Azure RBAC permissions. If
either is denied, stop and request the specific administrator action.

```bash
SP_JSON=$(az ad sp create-for-rbac --name "<unique-workshop-identity-name>" \
  --role Contributor --scopes "$RG_ID" --output json)
CLIENT_ID=$(printf '%s' "$SP_JSON" | jq -er .appId)
printf '%s' "$SP_JSON" | jq -erj .password | \
  gh secret set AZURE_CLIENT_SECRET --repo "$REPO"
unset SP_JSON
```

For an existing identity, set `CLIENT_ID` to its application ID and enter its
client secret directly in GitHub **Settings > Secrets and variables > Actions**.
Never paste it into chat or rotate a credential just to retrieve a new value.
If secret transfer fails after creating an identity, report the partial state;
do not silently create another identity.

Inspect `roleAssignmentMode` and assign the registry-scoped push role appropriate
to that mode, after approval:

```bash
az acr show --name "$ACR_NAME" --resource-group "$RESOURCE_GROUP" \
  --query roleAssignmentMode -o tsv
SP_OBJECT_ID=$(az ad sp show --id "$CLIENT_ID" --query id -o tsv)
# LegacyRegistryPermissions: AcrPush
# AbacRepositoryPermissions: Container Registry Repository Writer
PUSH_ROLE="<role-for-the-confirmed-registry-mode>"
az role assignment create --assignee-object-id "$SP_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal --role "$PUSH_ROLE" \
  --scope "$ACR_ID" --output none
az role assignment list --assignee "$SP_OBJECT_ID" --scope "$RG_ID" \
  --include-inherited --query '[].{role:roleDefinitionName,scope:scope}'
az role assignment list --assignee "$SP_OBJECT_ID" --scope "$ACR_ID" \
  --include-inherited --query '[].{role:roleDefinitionName,scope:scope}'
```

For an existing identity, ensure its approved resource-group Contributor
assignment (or equivalent required permissions) exists too. Allow bounded
propagation retries; stop on persistent denial instead of widening scope.

After confirming any existing secrets may be overwritten, set the other nine
secrets. The tenth, `AZURE_CLIENT_SECRET`, was set above or securely in GitHub.
Registry credentials are piped directly to GitHub without displaying values.

```bash
printf '%s' "$CLIENT_ID" | gh secret set AZURE_CLIENT_ID --repo "$REPO"
printf '%s' "$TENANT_ID" | gh secret set AZURE_TENANT_ID --repo "$REPO"
printf '%s' "$SUBSCRIPTION_ID" | gh secret set AZURE_SUBSCRIPTION_ID --repo "$REPO"
printf '%s' "$ACR_LOGIN_SERVER" | gh secret set ACR_LOGIN_SERVER --repo "$REPO"
az acr credential show --name "$ACR_NAME" --resource-group "$RESOURCE_GROUP" \
  --query username -o tsv | tr -d '\r\n' | gh secret set ACR_USERNAME --repo "$REPO"
az acr credential show --name "$ACR_NAME" --resource-group "$RESOURCE_GROUP" \
  --query 'passwords[0].value' -o tsv | tr -d '\r\n' | gh secret set ACR_PASSWORD --repo "$REPO"
printf '%s' "$RESOURCE_GROUP" | gh secret set AZURE_RESOURCE_GROUP --repo "$REPO"
printf '%s' "$CONTAINER_APP_NAME" | gh secret set AZURE_CONTAINERAPP_NAME --repo "$REPO"
printf '%s' "$CONTAINERAPPS_ENV" | gh secret set AZURE_CONTAINERAPPS_ENVIRONMENT --repo "$REPO"
gh secret list --repo "$REPO"
```

Check all ten names exist before dispatch. Secret listings do not validate their
values; workflow authentication and deployment must succeed as well.

## Dispatch and correlate the workflow

Do not select an arbitrary latest run. Record existing IDs, dispatch once, and
require exactly one new dispatch run matching the approved branch and commit.
Pause concurrent manual dispatches for this repository during this step. If
multiple matches appear, stop and identify the correct run rather than guessing.

```bash
CURRENT_SHA=$(gh api "repos/$REPO/commits/$DEPLOY_REF" --jq .sha)
test "$CURRENT_SHA" = "$EXPECTED_SHA"
BEFORE_IDS=$(gh run list --repo "$REPO" --workflow "$WORKFLOW" \
  --event workflow_dispatch --branch "$DEPLOY_REF" --limit 50 \
  --json databaseId --jq '[.[].databaseId]')
gh workflow run "$WORKFLOW" --repo "$REPO" --ref "$DEPLOY_REF"

RUN_ID=""
for attempt in {1..12}; do
  RUNS=$(gh run list --repo "$REPO" --workflow "$WORKFLOW" \
    --event workflow_dispatch --branch "$DEPLOY_REF" --limit 50 \
    --json databaseId,headSha)
  MATCHES=$(printf '%s' "$RUNS" | jq --arg sha "$EXPECTED_SHA" \
    --argjson before "$BEFORE_IDS" \
    '[.[] | select(.headSha == $sha) | .databaseId | select(. as $id | $before | index($id) | not)]')
  COUNT=$(printf '%s' "$MATCHES" | jq length)
  if [ "$COUNT" -gt 1 ]; then
    echo "Ambiguous dispatch runs; identify the correct run before continuing." >&2
    exit 1
  fi
  if [ "$COUNT" -eq 1 ]; then
    RUN_ID=$(printf '%s' "$MATCHES" | jq -r '.[0]')
    break
  fi
  sleep 5
done
if [ -z "$RUN_ID" ]; then
  echo "No correlated run found. Check Actions and branch SHA; do not dispatch again blindly." >&2
  exit 1
fi
gh run watch "$RUN_ID" --repo "$REPO" --interval 10 --exit-status
RUN=$(gh run view "$RUN_ID" --repo "$REPO" --json conclusion,headSha,url)
printf '%s' "$RUN" | jq -e --arg sha "$EXPECTED_SHA" \
  '.conclusion == "success" and .headSha == $sha'
printf '%s' "$RUN" | jq -r .url
```

If watch fails, inspect `gh run view "$RUN_ID" --repo "$REPO" --log-failed`.
Stop on failed/cancelled runs and report partial resources and the blocking error.

## Verify revision and starter content

```bash
APP=$(az containerapp show --name "$CONTAINER_APP_NAME" \
  --resource-group "$RESOURCE_GROUP" -o json)
printf '%s' "$APP" | jq -e \
  '.properties.provisioningState == "Succeeded" and
   .properties.latestRevisionName == .properties.latestReadyRevisionName and
   .properties.configuration.ingress.external == true and
   .properties.configuration.ingress.targetPort == 80'
REVISION=$(printf '%s' "$APP" | jq -er .properties.latestReadyRevisionName)
EXPECTED_IMAGE="$ACR_LOGIN_SERVER/ghcp-demo-site:${EXPECTED_SHA:0:7}"
az containerapp revision show --name "$CONTAINER_APP_NAME" \
  --resource-group "$RESOURCE_GROUP" --revision "$REVISION" -o json | \
  jq -e --arg image "$EXPECTED_IMAGE" \
    '.properties.template.containers[0].image == $image'
FQDN=$(printf '%s' "$APP" | jq -er '.properties.configuration.ingress.fqdn | select(length > 0)')

VERIFY_DIR=$(mktemp -d)
trap 'rm -f -- "$VERIFY_DIR/expected.html" "$VERIFY_DIR/actual.html"; rmdir -- "$VERIFY_DIR"' EXIT
gh api "repos/$REPO/contents/index.html?ref=$EXPECTED_SHA" \
  --jq .content | base64 --decode > "$VERIFY_DIR/expected.html"
VERIFIED=false
for attempt in {1..12}; do
  if HTTP_STATUS=$(curl --silent --show-error --fail \
    --connect-timeout 10 --max-time 20 \
    --output "$VERIFY_DIR/actual.html" --write-out '%{http_code}' "https://$FQDN/"); then
    if [ "$HTTP_STATUS" = "200" ] && cmp -s "$VERIFY_DIR/expected.html" "$VERIFY_DIR/actual.html"; then
      VERIFIED=true
      break
    fi
    echo "Homepage status/content does not match the deployed starter commit (attempt $attempt)." >&2
  else
    echo "Homepage request failed (attempt $attempt)." >&2
  fi
  sleep 5
done
if [ "$VERIFIED" != true ]; then
  echo "Starter homepage verification failed; do not mark provisioning complete." >&2
  exit 1
fi
printf 'Verified HTTP 200 and matching starter content: https://%s/\n' "$FQDN"
rm -f -- "$VERIFY_DIR/expected.html" "$VERIFY_DIR/actual.html"
rmdir -- "$VERIFY_DIR"
trap - EXIT
```

If revision readiness is still converging, recheck it with a bounded retry before
the GET checks; never ignore an image/revision mismatch. An nginx default page
with HTTP 200 does not pass.

## Completion evidence

Only after all checks pass, update [azure_resource.md](azure_resource.md) with
actual nonsecret subscription, resource group, app, environment, registry, login
server, region, live URL, and FQDN values. Report:

- Deployed commit and successful correlated workflow run URL.
- Container App, environment, registry, resource group, and region.
- HTTPS live URL, HTTP 200, and exact starter-homepage content match.
- Ongoing cost reminder and any remaining blockers.

Find the provisioning issue by exact title, not a fixed number:

```bash
gh issue list --repo "$REPO" --state all --limit 100 \
  --json number,title,state \
  --jq '.[] | select(.title == "Azure Infra Provisioning-ACA")'
```

Ask before committing/pushing resource documentation, posting completion evidence,
or closing the actual provisioning issue. Preserve unrelated work. Cleanup is a
separate post-demo task and must not run while the live site is needed.
