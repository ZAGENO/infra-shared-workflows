# Service pipeline (reusable workflow)

`.github/workflows/service-pipeline.yaml` is one reusable workflow that replaces the 3–12 hand-written
workflow files a service carries today (tests, Sonar, GAR build, ECR build, …).

```
plan ──► build-test ──► sonar ──┐
   └───► secret-scan ───────────┴──► image: build once ─► trivy ─► push (dev / staging GAR)
```

## Delivery model (trunk-based)

| Trigger | What happens |
|---|---|
| Push to `main` | Publish to every environment in `publish_on_trunk` (default `development,staging`) |
| PR with label `deploy-to-dev` / `deploy-to-stg` | Publish that environment from the PR head (pushes to a labelled PR re-publish) |
| PR without a deploy label | Test, Sonar, secret scan, build and scan the image. **Nothing is pushed** |
| PR from a fork | Never publishes |
| `environments` input (e.g. from `workflow_dispatch`) | Publish exactly those environments |
| Production | **Never** published here. Promote a staging image (the job summary prints the tag suffix) |

Tags: `<environment>.<sha8>-<run_number + run_number_offset>` and `latest`, in
`<host>/<project>/<service_name>/<service_name>`. This is the same scheme `build-and-push-image` uses, so
the existing `^<env>.[hex]+-(?P<rn>[0-9]+)` numerical image policies keep working.

## Adopting it

1. Copy an example from `examples/service-pipeline/` over the repo's **existing image workflow file** (keep
   the file name, so `github.run_number` keeps increasing). If you must use a new file name, set
   `run_number_offset` above the old workflow's last run number. Otherwise the numerical image policy
   ignores every new tag.
2. Delete the workflows it replaces (test, sonar, GAR/ECR image builds).
3. The calling job must grant `permissions: { contents: read, id-token: write }` and pass `secrets: inherit`.
4. Start with `security_mode: warn` (default). Switch to `enforce` once the summary is clean.

### Organization variables the defaults read

| Variable | Used for |
|---|---|
| `GAR_DEV_HOST`, `GAR_DEV_PROJECT` | development registry |
| `GAR_STAGING_HOST`, `GAR_STAGING_PROJECT` | staging registry |
| `SONAR_ORGANIZATION` | SonarCloud organization (falls back to the lowercase repo owner) |

Each one can be overridden per caller with the matching input (`dev_gar_host`, …).

### Secrets (via `secrets: inherit`)

`GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT` (publishing), `NEXUS_USERNAME`, `NEXUS_PASSWORD`
(dependencies), `SONAR_TOKEN` (Sonar is skipped with a warning when it's missing).

## Inputs (most used)

| Input | Default | Notes |
|---|---|---|
| `service_name` | required | Image and GAR repository name |
| `language` | required | `java` \| `python` \| `node` \| `docker` |
| `runs_on` | `self-hosted` | |
| `maven_args` | `''` | e.g. `-s settings.xml -P development,coverage` |
| `python_extra_index_url` | `''` | Without credentials. Nexus credentials are added from secrets |
| `install_command` / `test_command` | per language | Test must write coverage for Sonar |
| `build_outputs` | java `target`, python `coverage.xml`, node `coverage dist build` | Handed to sonar and the image build |
| `sonar_quality_gate` | `true` | A failed gate blocks publishing |
| `security_mode` | `warn` | `enforce`: fail on gitleaks findings, fixable HIGH/CRITICAL CVEs, secrets in the image |
| `nexus_build_args` | `true` | Legacy: Nexus credentials as build ARGs (they end up in image history). They're always also BuildKit secrets `nexus_username` / `nexus_password`. Migrate Dockerfiles to `RUN --mount=type=secret,id=nexus_username …` and set this to `false` |
| `run_number_offset` | `0` | See "Adopting it" |

Outputs: `environments`, `image_suffix`, `image_digest`.

## Design choices

- **Build once.** The image is built a single time, scanned, and the same digest is pushed to every
  environment's registry. Today dev and staging are separate builds.
- **GCP only.** No ECR path: AWS is being retired.
- **Scanners are pinned binaries with checksums**, not third-party actions (same approach as supplier-gateway).
  All actions are pinned to commit SHAs. Dependabot keeps them current.
- **Production stays outside CI.** It goes through image promotion and the approved GitOps deploy flow.

## Pilot plan

| Repo | Language | Current state | Notes |
|---|---|---|---|
| cart-service | Python | trunk already, 1 workflow (ECR dev/stg + GAR stg) | Smallest change: GAR dev starts receiving images |
| supplier-service | Java | GitFlow, 8 workflows | Needs the move to `main`. Replaces maven, sonarcloud, GAR + ECR builds. feature-release/rollback stay for now |
| 3rd pilot | TBD | | Suggest a Java service already on `main`, or a `docker`-only service |
