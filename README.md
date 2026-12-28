# Deploy workflows

Reusable GitHub workflows for deploying to Vercel and Cloudflare Workers
with credentials resolved from Doppler via OIDC. No static secrets
live in GitHub.

Both workflows share the same skeleton: authenticate to Doppler as a
service-account identity using the GitHub Actions OIDC token, fetch the
deploy credentials, and deploy. The Cloudflare workflow also fetches the
app's Doppler config, builds the app when asked to, and pushes the runtime
secrets with `wrangler secret bulk` before deploy. The deploy environment is
derived from the triggering event, never passed by the caller. Both deploy
previews for pull requests and production for a `push` to the caller
repository's default branch. Unsupported events (`schedule`,
non-default-branch pushes, fork pull requests) are rejected before credentials
are loaded. `cloudflare-deploy.yml` also accepts a `workflow_dispatch` on the
default branch; the other workflows reject it.

| Workflow | Guide |
| -------- | ----- |
| `.github/workflows/vercel-deploy.yml` | `specs/doppler-vercel.md` |
| `.github/workflows/cloudflare-deploy.yml` | `specs/doppler-cloudflare.md` |

## Vercel deploy

The workflow fetches `VERCEL_TOKEN`, `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID`
from the `deploy-configs` config of the given Doppler project(s), and runs
`vercel deploy` — the build happens remotely on Vercel with the env vars
synced there by Doppler Vercel integrations. App secrets never pass through
GitHub Actions.

`VERCEL_TOKEN` and `VERCEL_ORG_ID` come from the shared `webops-shared-prod`
project (`deploy-configs` config), defined in the workflow — one place to
rotate them across apps. The app project only holds its `VERCEL_PROJECT_ID`,
always read from `deploy-configs` (one Vercel project, one ID). The workflow
never fetches `prd` or `preview`.

Pull requests deploy Vercel previews (no `--prod`); a default-branch push
deploys production (`--prod`). The production identity's OIDC subject binding
(`ref:refs/heads/main`, see Doppler setup) is defense in depth on top of the
workflow's own event checks.

### Usage

```yaml
name: Deploy to Vercel

on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: vercel-deploy-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read
  deployments: write
  id-token: write
  pull-requests: write

cache-mode: none

jobs:
  deploy:
    uses: yearn/yearn-gha/.github/workflows/vercel-deploy.yml@<approved-sha> # pin to the approved full commit SHA
    with:
      project: my-app
      identity-id: ${{ github.event_name == 'pull_request' && vars.DOPPLER_PREVIEW_IDENTITY_ID || vars.DOPPLER_PRODUCTION_IDENTITY_ID }}
```

Caller workflows must grant `id-token: write` (OIDC login to Doppler) and
`pull-requests: write` (preview URL comments), in addition to `contents: read`
and `deployments: write`. Reusable workflows cannot elevate beyond the
caller's token permissions. Configure `DOPPLER_PREVIEW_IDENTITY_ID` and
`DOPPLER_PRODUCTION_IDENTITY_ID` as Actions repository variables in each
caller. Use two identities; the `pull_request` vs
`ref:refs/heads/<default>` subject binding is what stops a PR from deploying
production.

### Inputs

| Name          | Required | Default | Description                                                                 |
| ------------- | -------- | ------- | --------------------------------------------------------------------------- |
| `project`     | yes      | —       | Doppler project containing `VERCEL_PROJECT_ID` in `deploy-configs`.         |
| `identity-id` | yes      | —       | Doppler service-account identity for the event; loads shared + app `deploy-configs`. |
| `preview-deployment-name` | no | `preview` | GitHub deployment environment for pull request deploys. Match it to any required deployment in branch protection. |
| `production-deployment-name` | no | `production` | GitHub deployment environment for default-branch deploys. |

### Outputs

| Name             | Description                                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| `deployment-url` | Preview or production URL returned by Vercel (changes every commit).                                 |
| `pr-alias-url`   | Stable `https://<project>-pr-<number>.vercel.app` alias pointing at the PR's latest deploy. Empty outside PRs. |

Consume it from a downstream job with
`${{ needs.deploy.outputs.deployment-url }}`.

### Doppler setup

1. Create the shared `webops-shared-prod` project with `VERCEL_TOKEN` and
   `VERCEL_ORG_ID` in the `deploy-configs` config, and a project per app with
   `VERCEL_PROJECT_ID` in `deploy-configs`.
   Keep ONLY those creds in `deploy-configs` — the workflow exports every
   secret in that config onto the runner.
   Set `VERCEL_TOKEN` visibility to Masked. The fetch action registers
   GitHub log redaction only for values that are not Unmasked; an Unmasked
   token shows in plaintext if it reaches a log.
2. App secrets live in `prd` and `preview` and reach Vercel via one
   integration per env (`preview` → Vercel Preview, `prd` → Vercel
   Production), with Sensitive on. Do not attach a Vercel integration to
   `deploy-configs`.
3. Create separate preview and production service-account identities with
   OIDC. Both use discovery/issuer URL
   `https://token.actions.githubusercontent.com`. Audience must match the
   token the fetch action requests (no custom audience; typically
   `https://github.com/<org>` — confirm against a real token).
   - Preview identity subject: `repo:<org>/<repo>:pull_request`. Add claims
     `job_workflow_ref: yearn/yearn-gha/.github/workflows/vercel-deploy.yml@<approved-sha>`
     and `event_name: pull_request`.
   - Production identity subject:
     `repo:<org>/<repo>:ref:refs/heads/main` (replace `main` if the default
     branch differs). Add claims
     `job_workflow_ref: yearn/yearn-gha/.github/workflows/vercel-deploy.yml@<approved-sha>`,
     `event_name: push`, and `ref: refs/heads/<default-branch>`.

   Grant each identity read access only to the configs it will fetch:

   | Identity | Shared project | App project |
   | -------- | -------------- | ----------- |
   | Preview (`pull_request`) | `webops-shared-prod` / `deploy-configs` | `<app>` / `deploy-configs` |
   | Production (`push`) | `webops-shared-prod` / `deploy-configs` | `<app>` / `deploy-configs` |

   Do not grant the deploy identities access to `prd` or `preview`.
4. Pass the event-appropriate identity ID as `identity-id` in the caller, as
   shown above. The same identity authenticates both the shared
   (`webops-shared-prod`) and app project fetches.

#### Residual risk

Preview and production runs both read the same `deploy-configs` configs.
Those configs hold only `VERCEL_PROJECT_ID` (app) and `VERCEL_TOKEN` +
`VERCEL_ORG_ID` (shared) today; anything later added there is exported to
the runner by the same action.

### Migration from Vercel-managed env vars

1. Set up the Vercel integration in Doppler.
2. Create one integration per env:
   - `preview` → Vercel Preview
   - `prd` → Vercel Production
   Do not attach `deploy-configs` to any Vercel environment.
3. Import or re-enter live Vercel values. Sensitive Vercel values often
   import empty — re-enter them in Doppler after the import.
4. Diff Doppler against Vercel (keys and values) before treating the sync as
   authoritative.
5. Enable one integration at a time after verifying the target, key set, and
   values.
6. Put deploy credentials (`VERCEL_TOKEN`, `VERCEL_ORG_ID`,
   `VERCEL_PROJECT_ID`) in `deploy-configs` as described in Doppler setup —
   not in `prd` or `preview`.

Do the same steps for the preview environment if needed.

## Cloudflare Workers deploy

Two jobs, the same split as `vercel-deploy.yml`, where the code that holds the
deploy token never runs repository code:

- `build` checks out the event's commit, installs with bun
  (`--frozen-lockfile`), runs the app's build with its Doppler config
  (`<project>` / `prd` or `preview`) as the environment, bundles the worker
  with the app's own wrangler (`wrangler deploy --dry-run --outdir`), and
  uploads the assets directory and bundle as an artifact. It has no
  Cloudflare credential, and its Doppler identity reads only the app config.
- `deploy` runs in the `cloudflare-preview` or `cloudflare-production` GitHub
  environment. It checks out only the wrangler config from the caller's
  default branch, installs the wrangler pinned in this workflow
  (`WRANGLER_VERSION`), pushes runtime secrets with `wrangler secret bulk`
  and runs `wrangler deploy <bundle> --no-bundle` against the artifact. No
  pull request checkout, install or script runs there, so a pull request
  cannot change the worker name, routes, bindings or the wrangler binary.
  Production reads `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` from
  `<project>` / `cloudflare-deploy-configs`; previews read them from
  `webops-shared-prod` / `cloudflare-preview-deploy-configs`.

The environment changes the deploy job's OIDC subject to
`repo:<org>/<repo>:environment:<name>`. The build job cannot mint that
subject, so pull request code can reach `<project>` / `preview` and nothing
else. GitHub creates both environments on first use.

Callers must ship a bun or npm lockfile and a wrangler devDependency (used for
the build-side bundle only). The lockfile is looked up in `working-directory`
first, then at the repository root; a bun lockfile wins over
`package-lock.json`. An npm caller installs with `npm ci`, using the npm version
in its `packageManager` field when set. The workflow is deploy-only: run smoke
tests in a `needs: deploy` job in the caller (see
`examples/rpc-read-proxy/deploy.yml`).

Pull requests deploy previews; a push to the caller repository's default
branch, or a `workflow_dispatch` on it, deploys production. Fork pull requests,
`schedule`, and any other branch are rejected before Doppler authentication.

To allow manual deploys, add `workflow_dispatch:` to the caller's triggers and
leave the `event_name` claim off its two production identities. Anyone with
write access to the repository can start one, so set required reviewers on the
`cloudflare-production` environment.

A preview is a [Worker Preview](https://developers.cloudflare.com/workers/previews/)
named `pr-<number>` of the `<project>-preview` Worker, deployed with
`wrangler preview` and redeployed on every push to the pull request. It is
served at `https://pr-<number>-<project>-preview.<subdomain>.workers.dev`. A
`comment` job posts that URL on the pull request, and closing the pull request
deletes the preview. The wrangler config on the default branch must define a
`preview` environment without routes; the deploy job writes it out as the
`previews` block wrangler reads, and fails if it has any route:

```jsonc
{
  "name": "my-site",
  "compatibility_date": "2026-08-04",
  "assets": { "directory": "./dist", "not_found_handling": "single-page-application" },
  "workers_dev": false,
  "routes": [{ "pattern": "my-site.yearn.fi/*", "zone_name": "yearn.fi" }],
  "env": {
    "preview": { "workers_dev": true, "routes": [], "triggers": { "crons": [] } }
  }
}
```

The config comes from the default branch, so a pull request's own config
changes (new bindings, flags, the first wrangler config of a migration) reach
previews only after they merge; until a config exists on the default branch
the deploy job fails with that message. Bindings in the `preview` environment
must not point at production data.

The build is the `build:cloudflare` script in the app's `package.json`, run
as `bun run build:cloudflare`; an app without that script falls back to the
`build-command` input. Either runs in `working-directory` with the Doppler
config exported as its environment, which is how `NEXT_PUBLIC_*` and `VITE_*`
values reach a frontend build. The values are exported inside that one step,
not through `GITHUB_ENV`. The artifact is kept for one day and is readable by
anyone with read access to the repository, like the deployed site itself; do
not inline server-only secrets at build time. Worker runtime secrets are
fetched in the deploy job, drop the Doppler meta keys (`DOPPLER_PROJECT`,
`DOPPLER_CONFIG`, `DOPPLER_ENVIRONMENT`), fail if none remain, and go to
`wrangler secret bulk`. The sync is additive: a key removed from Doppler stays
on the worker until deleted by hand. On a first preview deploy wrangler can
read the new worker back as missing (10007); the deploy retries up to three
times, a minute apart. Production Workers must be bootstrapped before
creating their scoped tokens. See `specs/doppler-cloudflare.md` for the full
risk discussion.

A worker with no runtime secrets — every binding declared in its wrangler
config — sets `sync-secrets: false`. The deploy job then fetches no app
config. `project` remains required because `<project>` /
`cloudflare-deploy-configs` contains the API token restricted to that
production Worker (see `examples/uptime-kuma-status/deploy.yml`). A static
site sets `sync-secrets: false`, keeps `project` and has a build: the config
is fetched for the build and nothing is pushed (see
`examples/cloudflare-site/deploy.yml`). With `sync-secrets` left at its
`true` default, a config that resolves empty still fails the deploy — that
check is what catches a wrong `project`.

The Cloudflare configs are deliberately separate from the Vercel
`deploy-configs` so neither platform's deploy exports the other's
credentials onto its runner.

### Usage

```yaml
name: Deploy to Cloudflare Workers

on:
  pull_request:
    types: [opened, synchronize, reopened, closed]
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write
  pull-requests: write

cache-mode: none

jobs:
  deploy:
    uses: yearn/yearn-gha/.github/workflows/cloudflare-deploy.yml@<approved-sha> # pin to the approved full commit SHA
    with:
      project: my-worker
      identity-id: ${{ github.event_name == 'pull_request' && vars.DOPPLER_CF_PREVIEW_IDENTITY_ID || vars.DOPPLER_CF_PRODUCTION_IDENTITY_ID }}
      build-identity-id: ${{ github.event_name == 'pull_request' && vars.DOPPLER_CF_PREVIEW_BUILD_IDENTITY_ID || vars.DOPPLER_CF_PRODUCTION_BUILD_IDENTITY_ID }}
```

The `closed` type is what deletes the preview; without it previews accumulate
on the `<project>-preview` Worker until Cloudflare drops the oldest. A production-only caller drops the
`pull_request` trigger and passes its production identity. A monorepo runs
one job per app with a matrix over `project` and `working-directory` (see
`examples/cloudflare-monorepo/deploy.yml`).

Deploys are serialized by the reusable workflow itself (one job-level
concurrency group per worker; production runs are never cancelled, a
preview run is superseded by the next push), so callers need no concurrency
block. Do not add one with `cancel-in-progress: true`: it would cancel a
production upload.

Callers grant `contents: read`, `id-token: write` and `pull-requests: write`
(the preview URL comment). A production-only caller grants
`pull-requests: write` too: reusable workflows cannot elevate beyond the
caller's token permissions, and the `comment` job requests it. Configure
`DOPPLER_CF_PREVIEW_IDENTITY_ID`, `DOPPLER_CF_PREVIEW_BUILD_IDENTITY_ID`,
`DOPPLER_CF_PRODUCTION_IDENTITY_ID` and
`DOPPLER_CF_PRODUCTION_BUILD_IDENTITY_ID` as Actions repository variables in
each caller. Each is an identity on its own Cloudflare-specific Doppler
service account; do not reuse the service account used by
`vercel-deploy.yml`. Do not set `environment:` on the caller job: the
reusable workflow sets it on the deploy job.

### Inputs

| Name          | Required | Default | Description                                                          |
| ------------- | -------- | ------- | -------------------------------------------------------------------- |
| `project`     | yes      | —       | Doppler project holding the Worker-scoped production deploy config and the app's `prd` / `preview` configs. Also names the preview Worker `<project>-preview`. |
| `sync-secrets` | no      | `true`  | Whether the worker has runtime secrets to push. `false` skips the push step; without a build it also skips the config fetch. |
| `build-command` | no     | —       | Fallback build command (e.g. `bun run build`) for an app whose `package.json` has no `build:cloudflare` script; ignored when the script exists. Runs in `working-directory` with the Doppler config as its environment. |
| `working-directory` | no | `.`     | Directory holding the wrangler config, relative to the repository root. |
| `identity-id` | yes      | —       | Doppler identity for the deploy job (`cloudflare-preview` / `cloudflare-production` environment subject). Reads the deploy config and, with `sync-secrets`, the app config. |
| `build-identity-id` | when the app builds | — | Doppler identity for the build job (`pull_request` or default-branch subject). Reads only the event's app config. |
| `node-version-file` | no | —     | File naming the Node version for the build job (e.g. `.nvmrc`), relative to the repository root. Empty builds on Node 22. |

### Outputs

| Name             | Description                                              |
| ---------------- | -------------------------------------------------------- |
| `deployment-url` | Production or preview URL from wrangler. Empty for a worker with no `workers.dev` subdomain or route; the first target only for a multi-route worker. |

### Doppler setup

1. Bootstrap the production Worker and its routes or custom domains with a
   separately controlled administrator credential. Then create an
   account-owned token with **Individual Workers Editor**, scoped to that
   existing Worker only. It must have no zone, route, or account-wide Worker
   permission. In `<project>` / `cloudflare-deploy-configs`, store that token
   as `CLOUDFLARE_API_TOKEN` (Masked), the production account as
   `CLOUDFLARE_ACCOUNT_ID`, and its revocation ID as
   `CLOUDFLARE_API_TOKEN_ID`. The steady-state workflow can update code and
   secrets but cannot create/delete Workers or change a route/custom-domain
   connection.
2. In `webops-shared-prod` / `cloudflare-preview-deploy-configs`, store the
   same three keys for previews. The token has **Individual Workers Editor**
   on the `<project>-preview` Workers only, so it cannot reach a production
   Worker. That role creates, updates and deletes the previews of a Worker but
   not the Worker itself: create `<project>-preview` once per project and add
   it to the token before the first pull request. Give it no zone permissions.
3. Keep each app's config in `<project>` / `prd` and `<project>` / `preview`
   (visibility Masked). With `sync-secrets` every value there is pushed to
   the worker; with a build every value is the build's environment.
   A worker with no runtime secrets and no build skips this step: its caller
   sets `sync-secrets: false`. It still has a project and production deploy
   config. Do not create an empty `prd` config for it.
4. Create four Cloudflare-specific service accounts per repository; Doppler
   grants access per service account, so two identities on one account are
   not isolated.
   - Production deploy: subject
     `repo:<org>/<repo>:environment:cloudflare-production`, reads
     `<project>` / `cloudflare-deploy-configs` and, when the app uses it,
     `<project>` / `prd`.
   - Production build: subject `repo:<org>/<repo>:ref:refs/heads/<default>`,
     reads only `<project>` / `prd`.
   - Preview deploy: subject `repo:<org>/<repo>:environment:cloudflare-preview`,
     reads `webops-shared-prod` / `cloudflare-preview-deploy-configs` and
     `<project>` / `preview`.
   - Preview build: subject `repo:<org>/<repo>:pull_request`, reads only
     `<project>` / `preview`.

   Bind every identity to this workflow's approved SHA with
   `job_workflow_ref`; see `specs/doppler-cloudflare.md` for every claim.
5. Pass the event-appropriate identities as `identity-id` and
   `build-identity-id` and always pass the Doppler project as `project`. Use
   `sync-secrets: false` for a Worker with no runtime secrets.

# Claude code review

Reusable GitHub workflow (`.github/workflows/claude-code-review.yml`) that runs
an automated Claude review on pull requests with
[`anthropics/claude-code-action`](https://github.com/anthropics/claude-code-action).
It is callable only through `workflow_call` — the caller supplies the trigger —
and authenticates with a Claude Code OAuth token resolved from Doppler via
OIDC. No static secret lives in the caller.

Reviews are on demand. A collaborator comments `/review` or
`/review-workflow` on a pull request, and the caller workflow dispatches
the reusable workflow. The first token selects the skill:
`/review` runs `review-pr` (single pass; better for small diffs);
`/review-workflow` runs `review-pr-lean` (fan-out; its prep runs on the
runner, outside the sandbox). The workflow
checks out the PR head, installs `review-pr`, `review-pr-lean`, and
`npm-policy` from `yearn/webops-skills` at a pinned SHA, and reads the
review from the action's result text. A follow-up step posts that body
with `gh pr comment`. The action prompt is only the invocation plus CI
constraints; it is not an inlined rubric. The tool allowlist grants no
Write/Edit, no `WebFetch`, and no comment tools.

The built-in Bash sandbox (enabled in `settings`) is the only boundary on
Bash. It confines every Bash command and child process: it denies writes to
`.git/config` and `.git/hooks`, strips `GITHUB_TOKEN`/`GH_TOKEN` from
subprocesses, masks the workflow token in the checkout's `.git/config`,
denies reads of the runner file-command directory, and blocks all network
access. It also auto-approves commands, so the `Bash(...)` entries in
`--allowedTools` describe intent, not an enforced boundary — observed runs
run `cat`, which is not allowlisted.

Because the sandbox has no network and no token, a step before the action
prefetches what the skills would otherwise fetch with `gh` into
`.pr-context/` in the workspace: `pr.json`, `issues.json`, `pr.diff`,
`diffstat.txt`, `changed-files.txt`, `blame-commits.txt`, and `audit.json`
(`bun audit` or `npm audit`, only when a manifest or lockfile changed). The prompt
points the skill at that directory and sets `run-checks=false`, since
dependencies are not installed.

Claude's own `Read`/`Grep`/`Glob` are not sandboxed. `settings` deny rules
keep them out of `/proc`, `/sys`, the runner file-command directory, and
`.config`. The pinned action writes an authenticated remote URL into
`.git/config` before Claude starts. Relative and absolute Read deny rules now
protect that file from Read; Grep/Glob coverage was not exercised by the recorded
runtime probe. Bash retains its separate credential-mask configuration, but
successful Bash masking also remains unverified by that probe.
Before posting, the workflow requires exactly one complete `sentinel` or
`unreadable` diagnostic and rejects raw or base64-encoded credential values.
The diagnostic is model-reported and cannot prove isolation or prevent a token
from reaching a model request. File-reader access is not assumed to inherit
the Bash sandbox's substitution.

Anything other than a `/review` or `/review-workflow` comment on a pull
request fails before the action runs. Because `issue_comment` runs with
repository secrets no matter who comments, only commenters with `write`,
`maintain`, or `admin` permission are accepted, and fork pull requests
are rejected.

Full operating guide: `specs/claude-code-review.md`.

## Usage

Copy `examples/claude-code-review/review.yml` — the canonical caller and the
single source of truth for the trigger `if`, concurrency, and permissions —
and replace `@<approved-sha>` with the approved full commit SHA. The snippet
is not duplicated here on purpose: an embedded copy drifts.

Caller workflows must grant `id-token: write` (OIDC login to Doppler) and
`pull-requests: write` (posting review comments), in addition to
`contents: read`. Reusable workflows cannot elevate beyond the caller's token
permissions; the workflow passes its own `github.token` to the action so
GitHub operations stay within these permissions.

## Doppler setup

The Claude Code OAuth token is stored once, as `CLAUDE_CODE_OAUTH_TOKEN` in
the `claude-review` config of the shared `webops-shared-prod` project. The
workflow authenticates to Doppler as a service-account identity with the
GitHub Actions OIDC token and fetches it at run time; no caller repository
holds an Actions secret.

Keep ONLY that token in `claude-review` — the fetch action exports every
secret in the config onto the runner. That is also why the review does not
reuse `deploy-configs`: sharing it would put `VERCEL_TOKEN` on review runners
and the OAuth token on deploy runners. Set the token's visibility to Masked;
the fetch action registers GitHub log redaction only for values that are not
Unmasked.

Create the identity with OIDC (discovery/issuer URL
`https://token.actions.githubusercontent.com`), trust the caller repositories
in the org, and grant it read access to `webops-shared-prod` /
`claude-review` only. Confirm `DOPPLER_IDENTITY_ID` in the reusable workflow
matches that identity. The identity is org-trusted: any workflow in a trusted
repo that grants `id-token: write` can fetch the token, not only this
reusable workflow. The `/review` / `/review-workflow` and fork gates bound this workflow only.

To rotate, run `claude setup-token` again (requires a Claude subscription) and
update that one Doppler secret; every caller picks up the new value on its
next run. The workflow fails fast if the token resolves empty.

There are no inputs; the prompt, tool allowlist, and gates live only in the
reusable workflow. The caller supplies the `issue_comment` trigger, permissions,
and SHA pin. The reusable workflow checks the event, the `/review` or
`/review-workflow` command, the commenter's access, and the PR origin,
and fails closed.

See `examples/` for the current Katana APR, yvUSD APR, fapy-hook (Vercel),
rpc-read-proxy, cloudflare-site and cloudflare-monorepo (Cloudflare
Workers) and claude-code-review shapes. See `specs/doppler-vercel.md`,
`specs/doppler-cloudflare.md` and `specs/claude-code-review.md` for the full operating guides.
