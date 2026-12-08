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

Propose the signed-in, enabled Azure CLI subscription, the repository's default
branch, **Sweden Central** (`swedencentral`), and resource group `live-demo-ghcp`.
Propose the app/environment names below and a registry name derived from this
repository and subscription. Show all resolved values; students can override
them with one response. Actions deploys committed remote content, not uncommitted
local edits. A local/remote CRLF-versus-LF-only difference is harmless; stop for
actual content differences or a non-starter page. Never reset student work.

**Ask once, then act:** after read-only preflight, show the selected subscription,
branch/commit, region, resource names, scoped identity/roles, existing secret
names to overwrite, and the planned public/cost-incurring changes. Immediately
offer **Approve the displayed plan**, **Change details**, or **Cancel** using an
interactive input tool; otherwise request a short affirmative reply referring
to that displayed plan. Do not require a long copy-paste authorization statement
or ask for credentials in chat. If approved, proceed with provisioning and
workflow dispatch without another approval for the same scope. If details or
permissions change, display the revised plan and obtain approval again. If no
approval is received, wait without changing anything.

The approved scope must include any provider registration, resource creation,
identity/role changes, ACR admin enablement, and setting/overwriting the ten
workflow secrets. Basic ACR, the app's one replica, and any associated Log
Analytics workspace can incur ongoing costs. Workshop client-secret and
registry-admin authentication are not the recommended production design.
Do not delete resources during provisioning.

## Manual fallback: preflight and inputs

Use Bash (Codespaces or Azure Cloud Shell) with `az`, `gh`, `git`, `jq`, `curl`,
`cmp`, `diff`, `sha256sum`, and `base64`. Authenticate with `az login` and
`gh auth login` only if needed. Confirm permission to manage the demo resources,
set repository secrets, and dispatch Actions.

Run from the repository root in the **same Bash session**. Read-only preflight
comes first; do not run the provisioning sections until the proposed values
have been approved. Never enable `set -x` or print credentials.

```bash
set -euo pipefail
REPO=$(gh repo view --json nameWithOwner --jq .nameWithOwner)
DEPLOY_REF=$(gh repo view --json defaultBranchRef --jq .defaultBranchRef.name)
if [ -z "$DEPLOY_REF" ] || [ "$DEPLOY_REF" = "null" ]; then
  echo "No default branch found; push the starter repository before deploying." >&2
  exit 1
fi
ACCOUNT=$(az account show --output json)
if ! printf '%s' "$ACCOUNT" | jq -e '.state == "Enabled"' >/dev/null; then
  echo "The active Azure subscription is not enabled; select an enabled subscription." >&2
  exit 1
fi
SUBSCRIPTION_ID=$(printf '%s' "$ACCOUNT" | jq -er .id)
TENANT_ID=$(printf '%s' "$ACCOUNT" | jq -er .tenantId)
LOCATION="swedencentral"
RESOURCE_GROUP="live-demo-ghcp"
ACR_HASH=$(printf '%s' "$REPO:$SUBSCRIPTION_ID" | sha256sum)
ACR_NAME="ghcpdemo${ACR_HASH:0:10}"
CONTAINERAPPS_ENV="cae-ghcp-demo"
CONTAINER_APP_NAME="ca-ghcp-demo"
SP_NAME="sp-ghcp-demo-${ACR_HASH:0:10}"
WORKFLOW="azure-container-apps.yml"

az account show --query '{subscription:id,tenant:tenantId,name:name,state:state,user:user.name}'
gh auth status
gh workflow view "$WORKFLOW" --repo "$REPO"
gh secret list --repo "$REPO" --app actions --json name --jq '.[].name'
EXPECTED_SHA=$(gh api "repos/$REPO/commits/$DEPLOY_REF" --jq .sha)
az acr check-name --name "$ACR_NAME" --subscription "$SUBSCRIPTION_ID" \
  --query '{available:nameAvailable,reason:reason}' --output json
```

The registry check is read-only. If unavailable, check whether a compatible
registry already exists **in the approved resource group and subscription**.
Never reuse another team's registry. If the name collides elsewhere, propose
another available name before approval; stop on permission errors. Check whether
the proposed resource group, environment, or app already exists and belongs to
this workshop before including reuse in the plan. Use a verified dedicated
service principal if available; otherwise propose the `SP_NAME` above.

Check the remote homepage before approval (this compares the only relevant
checkout difference without modifying either file):

```bash
REMOTE_HOMEPAGE=$(mktemp)
trap 'rm -f -- "$REMOTE_HOMEPAGE"' EXIT
gh api "repos/$REPO/contents/index.html?ref=$EXPECTED_SHA" \
  --jq .content | base64 --decode > "$REMOTE_HOMEPAGE"
if ! grep -Fq '<h1>Welcome to the World of GH Copilot</h1>' "$REMOTE_HOMEPAGE"; then
  echo "Remote homepage is not the raw workshop starter; stop and confirm the intended commit." >&2
  exit 1
fi
if ! cmp -s "$REMOTE_HOMEPAGE" index.html; then
  if diff --strip-trailing-cr --brief "$REMOTE_HOMEPAGE" index.html >/dev/null; then
    echo "Only CRLF/LF line endings differ; deploying the remote starter unchanged."
  else
    echo "Local and remote homepages differ beyond line endings; stop and confirm the intended commit." >&2
    exit 1
  fi
fi
rm -f -- "$REMOTE_HOMEPAGE"
trap - EXIT
```

Changing the checkout's line endings is not necessary. Resolve the proposed
subscription, names, remote SHA, identity, and existing secrets into the one
approval request before continuing. If the user overrides the subscription,
recompute the registry suffix and validate the new target.

Check `az extension show --name containerapp` and provider registration:

```bash
az provider show --namespace Microsoft.App --subscription "$SUBSCRIPTION_ID" --query registrationState -o tsv
az provider show --namespace Microsoft.ContainerRegistry --subscription "$SUBSCRIPTION_ID" --query registrationState -o tsv
az provider show --namespace Microsoft.OperationalInsights --subscription "$SUBSCRIPTION_ID" --query registrationState -o tsv
```

Check the proposed subscription explicitly, even when it overrides the active
one; avoid changing the CLI context just for preflight. For an override, verify
that `az account list` shows the selected subscription as enabled and obtain
its tenant ID before displaying the revised plan. If needed, after approval
use `az extension add --name containerapp` and
`az provider register --namespace <namespace> --subscription "$SUBSCRIPTION_ID" --wait`.
Do not suppress errors or assume an authorization failure means a resource is absent.

## Provision approved resources

Inspect existing resources before creation/reuse; validate subscription, names,
region, Basic registry SKU, environment, and any existing app ownership/configuration.
Do not overwrite incompatible resources.

```bash
az account set --subscription "$SUBSCRIPTION_ID"
TENANT_ID=$(az account show --query tenantId -o tsv)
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
```

## Deployment identity and secrets

Prefer an approved existing dedicated service principal. It needs resource
management permissions on this resource group and image-push permissions on
this registry. Do not use subscription-wide Contributor/Owner. Check inherited
assignments and the registry's permission mode before adding roles.

For a **new**, explicitly approved identity only, the following captures its
credential without printing it. Application creation requires directory
permissions; role assignment requires appropriate Azure RBAC permissions. If
either is denied, stop and request the specific administrator action. Check the
proposed name first: `create-for-rbac` can reset credentials on an existing
identity, so it must not be used as a harmless existence check.

```bash
EXISTING_APPS=$(az ad app list --display-name "$SP_NAME" --query '[].appId' -o json)
if [ "$(printf '%s' "$EXISTING_APPS" | jq length)" -ne 0 ]; then
  echo "Deployment application already exists; reuse it with approval instead of resetting credentials." >&2
  exit 1
fi
SP_JSON=$(az ad sp create-for-rbac --name "$SP_NAME" \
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
REGISTRY_MODE=$(az acr show --name "$ACR_NAME" --resource-group "$RESOURCE_GROUP" \
  --query roleAssignmentMode -o tsv)
case "$REGISTRY_MODE" in
  LegacyRegistryPermissions) PUSH_ROLE="AcrPush" ;;
  AbacRepositoryPermissions) PUSH_ROLE="Container Registry Repository Writer" ;;
  *) echo "Unsupported registry permission mode: $REGISTRY_MODE" >&2; exit 1 ;;
esac
SP_OBJECT_ID=$(az ad sp show --id "$CLIENT_ID" --query id -o tsv)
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

With secret overwrites already covered by the deployment approval, set the other nine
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
if [ "$CURRENT_SHA" != "$EXPECTED_SHA" ]; then
  echo "Deployment branch changed; approve the new commit before dispatching." >&2
  exit 1
fi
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
READY=false
for attempt in {1..12}; do
  APP=$(az containerapp show --name "$CONTAINER_APP_NAME" \
    --resource-group "$RESOURCE_GROUP" -o json)
  if printf '%s' "$APP" | jq -e \
    '.properties.provisioningState == "Succeeded" and
     (.properties.latestRevisionName | type == "string" and length > 0) and
     .properties.latestRevisionName == .properties.latestReadyRevisionName and
     .properties.configuration.ingress.external == true and
     .properties.configuration.ingress.targetPort == 80' >/dev/null; then
    READY=true
    break
  fi
  echo "Waiting for the deployed app revision and ingress (attempt $attempt)." >&2
  sleep 5
done
if [ "$READY" != true ]; then
  echo "Container App did not become ready; inspect the revision before continuing." >&2
  exit 1
fi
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

Never ignore an image/revision mismatch. An nginx default page with HTTP 200
does not pass.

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
