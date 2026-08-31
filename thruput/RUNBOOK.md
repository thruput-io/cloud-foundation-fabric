# FAST landing zone on thruput.se — runbook

Written 2026-08-31 ~03:20 after a session that applied stage 0 locally and then destroyed it.
Read this before touching anything. It is the only durable record of what was learned; the
conversation it came from is gone.

## Current state of the organization

Torn down. `terraform destroy` completed except for three tag values (see *Known traps* below).

| | |
|---|---|
| Organization | `thruput.se` — `918668981161` |
| Directory customer ID | `C02d1f8sa` |
| Billing account | `01005D-559A27-CE704C` — inside the org, admin principal holds `roles/billing.admin` |
| Admin principal | `group:gcp-organization-admins@thruput.se` (members: johan.granlund, martin.blomster, jonas.lundblad) |
| Folders | only `gcp-internal-cloud-setup` (Cloud Setup's) |
| Projects | `cs-host-fc7ccd9ee92e4ed7979673`, `cs-hc-e9d137d232c546818ddcf8f3`, `vllm-493911`, 4× `gen-lang-client-*` |
| Org policies | 36, pre-existing — see *Known traps* |
| Custom roles | 15 at org level, 9 of which collide with the `classic` dataset |
| Tag keys/values | 3 keys, 3 orphan values still present |

### Burned identifiers — do not reuse

- `thru-9-prod-iac-core-0`, `thru-9-prod-audit-logs-0`, `thru-9-prod-billing-exp-0`
  Deleted project IDs are **permanently** unusable in Google Cloud. **The rebuild needs a new prefix.**
- The 9 custom role IDs were *not* deleted, so they are still live and will still collide.

### Left behind by this session, not in any state

- Service account `agent-ro@cs-host-fc7ccd9ee92e4ed7979673.iam.gserviceaccount.com`
  with org-level `roles/viewer` and `roles/iam.serviceAccountTokenCreator` for
  johan.granlund. Created to give an agent session read-only access. Delete if unwanted.
- Nine org-level roles granted to `gcp-organization-admins` by the prerequisites
  (`billing.admin`, `logging.admin`, `iam.organizationRoleAdmin`, `orgpolicy.policyAdmin`,
  `resourcemanager.{folderAdmin,organizationAdmin,projectCreator,tagAdmin}`, `owner`).
  These are bootstrap grants and are **not** managed by Terraform. Per governing rule 2 they are
  revoked at the end of bootstrap, before any production resource exists — not after the pipeline
  is proven. While they stand, the pipeline is optional.
- `cloudbilling.googleapis.com` enabled on `vllm-493911` by mistake. Harmless; disable if you care.

## The two governing rules

### 1. State created under any authority other than the production one is useless

Stage 0 was applied from a laptop as `johan.granlund@thruput.se`. That state was discarded, not
migrated, and that was correct: migrating it to GCS would not have made it a production artifact.
Establish the vendored repository and the production identity FIRST, and let that identity create
the resources.

This inverts the order the `fast-prerequisites` skill walks you through. The skill optimises for
"get stage 0 applied"; it does not produce something a pipeline can own.

### 2. Admin authority is needed only *prior to* everything

Human administrative privilege is a **bootstrap-only** condition. It exists before anything is
built, and it is gone before any production resource is created. It is never a steady state, and it
is never something to "tighten later".

This is stronger than "revoke the bootstrap grants once CI/CD works". By the time the pipeline is
proven, it has already created production resources during a period when a human held
`roles/owner` — which, by rule 1, taints that state. Revocation belongs at the *end of bootstrap*,
not at the end of the build.

It follows that stage 0 as shipped is doing two jobs that should be separate:

- **Bootstrapping a production identity** — the human's job, exactly once.
- **Building a landing zone** — never the human's job.

## Non-negotiables for the rebuild

1. **Vendored, not symlinked.** The previous attempt ran out of a working copy of upstream Fabric
   with `source = "../../../modules"`, `/Users/Shared/...` absolute paths in the tfvars, and
   symlinks stitching the stage together. **None of that exists in a CI runner.** The
   configuration was structurally laptop-bound and could never have run in Actions.
   - Repo-relative paths only.
   - Modules pinned to a ref (this is what `fast/extras/0-cicd-github`'s `modules_config.source_ref`
     is for).
   - No symlinks.
2. **Remote state from the first apply**, created by the production identity.
3. **A new prefix.** `thru-9` is burned.

## The repository model: FAST is forked, not installed

Upstream states this outright, in the repository's top-level `README.md` — not in the FAST
documentation, which is why it is easy to miss:

> "The whole repository is meant to be cloned as a single unit, and then **forked into separate
> owned repositories to seed production usage**, or used as-is and periodically updated as a
> complete toolkit for prototyping."

> "designed ... so that they can be **forked and changed** where the use of third-party code and
> sources is not allowed"

Note "separate owned repositor**ies**", plural — modules repository plus stage repositories. The
corroborating machinery is in `fast/extras/0-cicd-github`:

> "rewriting of module sources and secrets used for **private modules repository** access"
> `modules_config = { repository_name = "...", source_ref = "v19.0.0" }`

That machinery exists to point stage repositories at **your own copy of the modules**. It generates
a deploy key, stores it as a secret in each stage repo, and rewrites `source = "../../../modules"`
into `git::https://github.com/<your-org>/<modules-repo>//modules/x?ref=<pin>`.

So the intended layout is:

```
thruput-io/cloud-foundation-fabric   fork or mirror — the modules, pinned by tag
thruput-io/0-org-setup               stage repo, module sources rewritten to the fork
thruput-io/2-networking              etc.
```

`source = "../../../modules"` and `local_path` under `~` are the **development-time** layout inside
an upstream checkout. They are not meant to be what you run; the extra rewrites them during
repository population. The failed attempt ran that dev layout directly, stitched together with
symlinks and absolute paths — the one mode it cannot work in.

FAST is a codebase you take ownership of, not a product you install. That also explains the absence
of an adoption path or installer.

## The development loop: plan fixtures, not repeated applies

You do not iterate by applying and destroying. Upstream iterates against **plan-level fixtures**,
and so should you — no organization, no billing account, no credentials, seconds per run.

`tests/fast/stages/s0_org_setup/` contains, per scenario: a `.tfvars`, an expected-plan `.yaml`
inventory, and a data directory, wired up in `tftest.yaml`:

```yaml
module: fast/stages/0-org-setup
tests:
  customizations:
    inventory:
      - customizations.yaml
    extra_dirs:
      - ../../../tests/fast/stages/s0_org_setup/data-customizations
```

```hcl
# customizations.tfvars — note the RELATIVE paths
factories_config = {
  dataset = "datasets/starter-gcd"
  paths = {
    defaults     = "./data-customizations/defaults.yaml"
    organization = "./data-customizations/organization"
  }
}
```

Even upstream's own tests never use absolute paths.

Run them with `pytest` (see `CONTRIBUTING.md`):

```
TF_PLUGIN_CACHE_DIR=/tmp/tfcache pytest tests/fast/stages/s0_org_setup
```

`tools/generate_plan_summary.py` produces the expected-plan YAML from a plan, so the inventory does
not have to be hand-written.

**Everything designed in this document — the folder hierarchy, the IAM split between `Shared` and
`Shared/Networking`, the WIF condition — is verifiable this way before anything touches
`thruput.se`.** The collisions in the org are not: those need the inventory commands in the 409
playbook.

## Where to start

In order. Nothing here touches the organization until step 5.

**0. Fork — DONE (2026-08-31).** `thruput-io/cloud-foundation-fabric`, forked from
`GoogleCloudPlatform/cloud-foundation-fabric`, default branch `master`. This document lives in it
under `thruput/`.

1. **Work in a clone of the fork**, not in the upstream checkout:

   ```
   GH_TOKEN=$(get-gh-token.sh) gh repo clone thruput-io/cloud-foundation-fabric \
     /Users/Shared/workspace/infra/fabric
   ```

   Under `/Users/Shared/workspace/` so the cleared `credential.helper` in
   `.gitconfig_shared` applies and the token is used without a keychain prompt.

   Then pin a version — `git tag -l | tail` — and branch from a release tag. Do not work off
   `master`.

   Beware: `gh` inside a fork infers the **upstream** repository for `pr create`. Always pass
   `-R thruput-io/cloud-foundation-fabric`.

2. **Turn the config into a test fixture.** Copy `data/0-org-setup/` from the local config directory
   into `tests/fast/stages/s0_org_setup/data-thruput/`, add `thruput.tfvars` with **relative** paths,
   add a `thruput` entry to `tftest.yaml`, and generate the inventory with
   `tools/generate_plan_summary.py`.

3. **Iterate on the plan** until the hierarchy, IAM and WIF are exactly what you want:

   ```
   TF_PLUGIN_CACHE_DIR=/tmp/tfcache pytest tests/fast/stages/s0_org_setup
   ```

   No organization, no billing account, no credentials. This is where design work belongs, and it
   costs nothing per iteration.

4. **Build the stage repository** — `thruput-io/0-org-setup`, module sources rewritten to the fork,
   repo-relative paths, no symlinks. `fast/extras/0-cicd-github` does this, and needs a token with
   `admin:org`; the GitHub App token from `get-gh-token.sh` cannot create repositories.

5. **Then, and only then**, Phase A below.

The three files worth carrying forward are `data/0-org-setup/folders/**`, `cicd.yaml`, and
`projects/core/iac-0.yaml`. `0-org-setup.auto.tfvars` gets rewritten with relative paths, and a new
prefix.

## Known traps — every one of these cost time

### The organization is not greenfield

Cloud Setup ran against it (folder `gcp-internal-cloud-setup`, created 2026-08-30 11:55) and an
earlier incomplete FAST run created folders at 16:40:42–43 the same day. Anything the `classic`
dataset also defines will collide, and **Terraform cannot see the collision at plan time** — plan
compares config against state, not against reality, so a clean plan does not imply a clean apply.

Full set of org-level resources the `classic` dataset creates, all of which already existed:

| Resource | Count | Adoption |
|---|---|---|
| Org policies | 36 | `org_policies_imports` variable (FAST supports this natively) |
| Custom roles | 9 of 15 | `import` blocks — no FAST variable exists |
| Custom constraint `custom.denyBridgePerimeters` | 1 | `import` block |
| Essential contact (admin group) | 1 | `import` block |
| Org log sinks `audit-logs`, `iam`, `vpc-sc` | 3 | `import` blocks |
| Tag keys / values | 3 / 5 | imported via CLI |

The other 6 custom roles (`canaryStep4a`, `cloudKmsViewer`, `folderViewer`, `loggingViewer`,
`serviceAccountViewer`, `serviceNetworkingViewer`) are not in the dataset and never collide.

`imports-extra.tf` in this directory holds the working import blocks. **Its addresses are correct —
they took three attempts to get right.** See below.

### The stage instantiates the organization module twice

`fast/stages/0-org-setup/organization.tf` creates **two** instances, and resources are split
between them in a way nothing documents:

| Resource | Module instance |
|---|---|
| custom roles, essential contacts, tags | `module.organization[0]` |
| org policies, custom constraints, **log sinks** | `module.organization-iam[0]` |

Import blocks aimed at the wrong instance fail with *"Configuration for import target does not
exist"*.

### Essential contacts are keyed by the raw dataset key

`for_each = var.contacts`, and the email is resolved *inside* the resource. So the map key is
`$email_addresses:gcp-organization-admins`, **not** the resolved address.

### The WIF provider races its own org policy exemption

- Org-level `iam.workloadIdentityPoolProviders` is `denyAll` (dataset intends this; it has been set
  since 2026-05-24).
- The exemption allowing `token.actions.githubusercontent.com` is a **project-level** policy on
  `iac-0`, and lives in `module.factory.module.projects-iam["iac-0"]`.
- The provider is created by `module.factory.module.projects["iac-0"]`.

Different module instances, so no dependency edge — Terraform is free to create the provider before
the exemption, and does. Apply fails with `Precondition check failed / Org Policy violated`.
**Workaround:** targeted apply of the exemption first, wait ~2 minutes for propagation, then the
full apply.

### Tag values cannot be destroyed while bindings exist

Three tag values survived the destroy: bindings on the now-deleted projects still reference them,
and deleted projects persist for 30 days. They will be deletable after that, or adoptable by a
later run.

### `fast-links.sh` does not run on macOS

Shebang is `#!/bin/env bash`; macOS has `/usr/bin/env`. Invoke as `bash ../fast-links.sh <path>`.
Note it lives at `fast/stages/fast-links.sh` — one level up from the stage, not two as the skill
documentation says.

### ADC needs a quota project

Without it, org policy reads fail with `SERVICE_DISABLED` against Google's shared client project
`764086051850`. Either `gcloud auth application-default set-quota-project <project>` (persistent)
or `GOOGLE_CLOUD_QUOTA_PROJECT=<project>` per command.

### Two credential stores on this machine

The agent session runs as OS user `tore` (`/Users/tore/.config/gcloud`); the human works as `johan`
(`/Users/johan/.config/gcloud`). Both show `johan.granlund@thruput.se` as the active account, but
they are separate token stores and behave differently — Cloud Identity group lookups succeed from
one and fail from the other. Identical `gcloud config list` output hides this completely.

## 409 playbook

A 409 / `ALREADY_EXISTS` / `already exists and must be imported` during stage 0 is an **inventory
failure, not a Terraform failure**. Plan compares config against state, never against reality, so it
cannot warn you: a clean plan does not imply a clean apply on a non-greenfield organization.

Default response is **adopt**, not delete.

### Decide by resource type

| Resource | On collision | Never |
|---|---|---|
| Org policy | add to the `org_policies_imports` variable — FAST supports this natively | — |
| Custom role | `import` block | **Never delete** — soft-deleted, ID reserved ~7 days, blocks your own re-apply |
| Custom constraint | `import` block | delete while a policy references it |
| Essential contact | `import` block | — |
| Org log sink | `import` block | — |
| Tag key / value | `import` block (or CLI import) | delete while bindings exist — including bindings on *deleted* projects, which persist 30 days |
| Project | nothing to adopt; pick a new ID | reuse a deleted project ID — burned permanently |
| Folder | delete if empty, then let Terraform create it | assume a 409 will warn you — see below |

**Folders do not 409.** GCP permits duplicate display names, so a re-apply silently builds a
*second* `Networking`/`Security`/`Shared` hierarchy alongside the first. Nothing fails and nothing
warns. This is more dangerous than a 409: check for leftover folders explicitly.

### Writing the import block

```hcl
import {
  id = "organizations/918668981161/roles/tagViewer"
  to = module.organization[0].google_organization_iam_custom_role.roles["tag_viewer"]
}
```

Two ways to get the address wrong, both of which happened:

1. **Wrong module instance** — see the table above. Symptom: *"Configuration for import target does
   not exist"*.
2. **Wrong map key** — keys are the raw dataset keys (file/YAML keys), not resolved values. Same
   symptom.

Import IDs:

| Resource | ID format |
|---|---|
| Custom role | `organizations/<org>/roles/<roleId>` |
| Custom constraint | `organizations/<org>/customConstraints/custom.<name>` |
| Essential contact | `organizations/<org>/contacts/<n>` |
| Log sink | `organizations/<org>/sinks/<name>` |
| Tag key / value | `tagKeys/<id>` / `tagValues/<id>` |

Prefer `import` blocks in a file over `terraform import` on the CLI: they appear in `plan`, they are
reviewable in a pull request, and they do not mutate state invisibly.

### Prevention

Inventory before the first apply. Everything the `classic` dataset creates at organization level is
listed in *The organization is not greenfield* above; check each against the org:

```
gcloud org-policies list --organization=<org> --format="value(constraint)"
gcloud org-policies list-custom-constraints --organization=<org> --format="value(name)"
gcloud iam roles list --organization=<org> --format="value(name)"
gcloud resource-manager tags keys list --parent=organizations/<org> --format="value(shortName)"
gcloud essential-contacts list --organization=<org> --format="value(name,email)"
gcloud logging sinks list --organization=<org> --format="value(name)"
gcloud resource-manager folders list --organization=<org> --format="value(displayName)"
```

## Design to rebuild

Agreed during the session and still wanted:

```
thruput.se
├── Security
└── Shared
    ├── Networking      Shared VPC host project
    ├── Agents
    ├── MCPs
    ├── Devs
    └── Data
```

Networking sits in its own subfolder rather than on `Shared` itself: IAM inherits downward and
`iac-networking-rw` holds `roles/owner`, so on `Shared` it would own the workload folders too.
`iac-pf-rw` does belong on `Shared` — the project factory must create projects in every child.

- Dataset: `classic`
- Locations: `bigquery` / `logging` / `storage` → `europe-north1`
- Networking: one Shared VPC, a subnet per workload plus a shared subnet with internet egress —
  six subnets, `10.1.x`–`10.6.x`. This is `2-networking` work, not stage 0.
- CI/CD: GitHub, repo `thruput-io/0-org-setup`, apply on `main`.
  Provider `attribute_condition` pins the **repository only** — NOT the branch. Branch enforcement
  belongs on the principalSet (`identity-providers-defs.tf` builds
  `.../attribute.fast_sub/repo:<repo>:ref:refs/heads/<branch>` for apply, and
  `.../attribute.repository/<repo>` for plan). Pinning the branch on the provider blocks PR plans.
- The workload identity pool block in `projects/core/iac-0.yaml` ships **commented out** and must be
  enabled, or `cicd.yaml` references a pool that is never created.

## Build order: bootstrap, then revoke, then build

Per governing rule 2, admin authority is a pre-condition, not a phase of the build. The order is
therefore **bootstrap → revoke → build**, not build-then-tighten.

### Phase A — bootstrap (human admin, once, minimal)

The human holds admin privilege only here, and creates only enough to have a production identity.
**No landing zone resources.** No folders, no org policies, no tags, no custom roles.

1. Grant the admin principal the org roles it needs (the nine listed above).
2. Create the IaC project, the IaC service account, the Terraform state bucket, and the workload
   identity pool and provider.
3. Configure the WIF provider: `attribute_condition` pins the **repository**; branch enforcement
   goes on the principalSet, not here.
4. Verify the pipeline can authenticate as the service account and reach the state bucket — a plan
   over an empty configuration is enough. This proves the identity, and creates nothing.

Phase A wants its own minimal Terraform, not the full stage 0. Stage 0 as shipped conflates
bootstrapping an identity with building a landing zone.

### Phase B — revoke (end of bootstrap, before any production resource exists)

5. Revoke the nine bootstrap grants from `gcp-organization-admins`. Terraform does not manage them,
   so this is a `gcloud` step and it is easy to forget — while they stand, the pipeline is optional.
6. Remove the human write roles from `organization/.config.yaml`. As shipped, the `classic` dataset
   grants the admin group `roles/owner` and `organizationAdmin` as an **authoritative binding**,
   re-applied on every run. Under rule 2 that block should not exist: viewer-grade at most.
7. Restrict `roles/iam.serviceAccountTokenCreator` on the IaC project to the **read-only** service
   accounts. Otherwise any group member impersonates `iac-org-rw` and applies from a laptop.
8. Branch protection on `main`: required PR, no direct push, no force push, controlled bypass list.
   Without it, "only CI/CD can apply" means "anyone who can push can apply".
9. Break-glass via PAM entitlements (`pam_entitlements` in the folder schema) — time-bound,
   approved, logged — rather than a standing grant.

### Phase C — build (production identity only, from CI)

Everything else: folders, org policies, tags, custom roles, contacts, sinks, projects. Created by
the service account, from the vendored repository, with state in GCS from the first apply.

### Caveats

- **This cannot be made absolute.** A Workspace/Cloud Identity super admin can always re-grant
  themselves Organization Administrator; that is controlled outside GCP IAM, and whoever controls
  the identity provider controls the organization.
- Phase B before Phase C means the first production apply runs with no human able to intervene by
  hand. That is the point, and it is why Phase A step 4 exists: prove the identity works while
  fixing it is still cheap.

## Files in this directory

| File | Keep? |
|---|---|
| `data/0-org-setup/defaults.yaml` | **Yes** — needs a new prefix |
| `data/0-org-setup/cicd.yaml` | **Yes** |
| `data/0-org-setup/folders/**` | **Yes** — the custom hierarchy, the most valuable artifact here |
| `data/0-org-setup/projects/core/iac-0.yaml` | **Yes** — WIF pool enabled and pinned |
| `imports-extra.tf` | **Yes** — correct addresses, hard-won |
| `0-org-setup.auto.tfvars` | Rewrite — absolute paths, laptop-bound |
| `*.out` | Disposable logs |
| `.ro_token` | Delete — expired access token |

Symlinks in `fast/stages/0-org-setup/` (`0-org-setup.auto.tfvars`, `imports-extra.tf`) point here.
They are laptop scaffolding and must not survive into the vendored repository.
