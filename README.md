# wso2-apim-app

**Custom WSO2 API Manager 4.7.0 Docker image with branded portals, and the CI pipeline that builds, tests, pushes and deploys it.**

> Part of the [apim-gitops](https://github.com/apim-gitops) project
> (portfolio and educational). This repo is the **build** step:
> **wso2-apim-app** → [wso2-apim-helm](https://github.com/apim-gitops/wso2-apim-helm) → ArgoCD.
> Releases are cut by [ci-app-pipelines](https://github.com/apim-gitops/ci-app-pipelines).

---

## Table of Contents

- [About](#about)
- [Project Structure](#project-structure)
- [Docker Build](#docker-build)
- [UI Customizations](#ui-customizations)
- [CI Pipeline](#ci-pipeline)
- [Version Format](#version-format)
- [Image Tagging](#image-tagging)

---

## About

This repository builds a Docker image extending the official `wso2/wso2am:4.7.0`
with custom UI and branding for the Publisher, DevPortal and Admin portals.

Its Jenkins pipeline resolves the version, builds the image, smoke-tests it,
pushes it to Docker Hub, and on `develop`/`main` commits the new image tag to
[`wso2-apim-helm`](https://github.com/apim-gitops/wso2-apim-helm#how-its-updated),
which ArgoCD then deploys.

This repo also **owns the versioning rules** (`VERSION` file, image tags) used
across the project.

## Project Structure

```
wso2-apim-app/
├── Dockerfile                  # Multi-stage build (webapps-source → ui-build → final)
├── Jenkinsfile                 # Multibranch CI/CD pipeline
├── VERSION                     # Composite version (e.g. 4.7.0+0.5.0-SNAPSHOT)
├── .dockerignore
├── .gitignore
├── .groovylintrc.json
├── conf/
│   └── README.md               # Placeholder for future WSO2 configuration overrides
└── ui-customization/
    ├── devportal/
    │   └── override/src/app/components/Base/
    │       └── index.jsx        # Base layout override (footer branding example)
    ├── publisher/
    │   └── override/src/app/components/Base/
    │       ├── index.jsx        # Base layout override (toaster + footer example)
    │       └── Footer/
    │           └── Footer.jsx   # Custom footer component
    └── admin/
        └── override/src/app/components/Base/
            └── index.jsx        # Base layout override (footer + toaster example)
```

## Docker Build

The `Dockerfile` uses a **three-stage** build:

| Stage | Base image | Purpose |
|---|---|---|
| `webapps-source` | `wso2/wso2am:4.7.0` | Extracts the unmodified webapps as UI build context |
| `ui-build` | `node:22` | Installs dependencies, layers the override files, runs production builds |
| Final | `wso2/wso2am:4.7.0` | Copies the built artifacts back into the official image |

### Build artifacts

| Portal | What's overridden | Status |
|---|---|---|
| **DevPortal** | `dist/` (React build) + `index.jsp` (JSP overlay) | Active |
| **Publisher** | `dist/` (React build) + `index.jsp` (JSP overlay) | Active |
| **Admin** | `dist/` (React build) + `index.jsp` (standard) | Built, override not yet enabled |

---

## UI Customizations

This build follows documentation from WSO2 [Advanced UI customization](https://apim.docs.wso2.com/en/4.7.0/reference/customize-product/customizations/advanced-ui-customization/). The system consists of overriding React components, baking it inside the app. Our Doker build automates adding ovverides to the application. To add your own UI Customization, follow the WSO2 documentation and override React components in `ui-customization` folder

### DevPortal

- **`Base/index.jsx`**: React class component override (`LayoutLegacy`) with
  Material UI theming: Inetum-branded footer, OIDC logout, user menu,
  organization selector, language switcher.

### Publisher

- **`Base/index.jsx`**: functional component override. Sets the page title from
  theme settings and renders the custom `Footer`.
- **`Base/Footer/Footer.jsx`**: displays `"WSO2 API-M 4.7.0+X.Y.Z | 2026 Custom Branding"`
  with theme-aware styling (background `#1F4E79`). Optionally renders a `FeedbackForm`.

### Admin

- **`Base/index.jsx`**: Inetum-branded footer (`#1F4E79`, "WSO2 API-M {version} | Custom Branding")
  and custom toaster styling. **Not yet enabled**: the `COPY` directive is
  commented out in the `Dockerfile`.

---

<a id="ci-pipeline"></a>
## CI Pipeline

The `Jenkinsfile` is a **declarative multibranch pipeline** that runs on every
branch and PR discovered by the Jenkins Multibranch Pipeline job.

> This pipeline handles **build and deploy**. Creating and finalizing
> `release/*` and `hotfix/*` branches is done by
> [ci-app-pipelines](https://github.com/apim-gitops/ci-app-pipelines#workflows);
> their pushes are what trigger this pipeline on `release/*`, `hotfix/*` and `main`.

### Stages

```mermaid
flowchart LR
    init["1. Init<br/>Read VERSION,<br/>compute image tag"] --> rc
    rc["2. Compute RC tag<br/>(release/* only)"] --> build
    build["3. Build<br/>docker build --no-cache"] --> inspect
    inspect["4. Inspect Image"] --> smoke
    smoke["5. Smoke Test"] --> push
    push["6. Push<br/>Docker Hub"] --> helm
    helm["7. Update Helm<br/>(develop + main only)"]
```

| Stage | Runs on | Description |
|---|---|---|
| **Init** | All branches/PRs | Reads `VERSION`, parses WSO2 + custom version, validates [guardrails](#guardrails), computes the image tag |
| **Compute RC tag** | `release/*` | Finds existing RC tags, increments the RC number, creates an annotated git tag `X.Y.Z-RCn` |
| **Build** | All branches/PRs | `docker build --no-cache` with OCI labels (git SHA, branch, version) |
| **Inspect Image** | All branches/PRs | `docker image inspect` for verification |
| **Smoke Test** | All branches/PRs | Starts the container on port 19443, waits 20 s, dumps logs, stops and removes it |
| **Push** | `develop`, `main`, `release/*`, `hotfix/*` | Pushes to Docker Hub (`sab4r/wso2am-custom`); on `main` also pushes `latest` |
| **Update Helm** | `develop`, `main` | Clones `wso2-apim-helm`, updates the image tag in `values.yaml` and `values-gateway.yml`, commits `chore: update image to <tag> [skip ci]`, pushes. Details: [How it's updated](https://github.com/apim-gitops/wso2-apim-helm#how-its-updated) |

### GitHub Checks

Every stage is wrapped in `runCheckedStep()`, which publishes a **GitHub Check Run**
(`IN_PROGRESS` → `SUCCESS`/`FAILURE`) on the commit, giving per-stage status
directly in GitHub.

### Environment variables

| Variable | Source | Description |
|---|---|---|
| `IMAGE_NAME` | Hardcoded | `sab4r/wso2am-custom` |
| `DOCKER_REGISTRY` | Hardcoded | `index.docker.io/v1/` |
| `GIT_SHA` | `git rev-parse --short HEAD` | Short commit hash |
| `RAW_VERSION` | `VERSION` file | e.g. `4.7.0+0.5.0-SNAPSHOT` |
| `IMAGE_TAG` | Computed | See [Image Tagging](#image-tagging) |
| `DEPLOY_ENV` | Computed | `production`, `staging` or `none` |

### Credentials

| Credential ID | Type | Used for |
|---|---|---|
| `github-credentials` | GitHub App | Git operations, push to `wso2-apim-helm` |
| `github-app-jenkins` | GitHub App | RC tag creation, GitHub Checks |
| `dockerhub-credentials` | Username / token | Docker Hub push |

The GitHub credentials need **Contents: write** on `wso2-apim-app` (RC tags) and
on `wso2-apim-helm` (image tag commits), and **Checks: write** on `wso2-apim-app`.

---

<a id="version-format"></a>
## Version Format

The `VERSION` file at the repo root is the single source of truth for versions
across the project.

```
<WSO2_VERSION>+<CUSTOM_VERSION>[-SNAPSHOT]
```

| Segment | Example | Meaning |
|---|---|---|
| `WSO2_VERSION` | `4.7.0` | Upstream WSO2 API Manager version |
| `CUSTOM_VERSION` | `0.5.0` | Project semantic version (MAJOR.MINOR.PATCH) |
| `-SNAPSHOT` | only on `develop` | Marks in-development code |

`VERSION` is never edited by hand on `release/*`, `hotfix/*` or `main`: it is
written by the [ci-app-pipelines](https://github.com/apim-gitops/ci-app-pipelines#pipelines)
release jobs. In Docker tags, `+` becomes `_` (`+` is not a valid tag character).

---

<a id="image-tagging"></a>
## Image Tagging

| Branch | `VERSION` file | Docker tag | Environment |
|---|---|---|---|
| `main` | `4.7.0+0.4.0` | `4.7.0_0.4.0` (+ `latest`) | Production |
| `develop` | `4.7.0+0.5.0-SNAPSHOT` | `4.7.0_0.5.0-SNAPSHOT-abc1234` | Staging |
| `release/0.4.0` | `4.7.0+0.4.0` | `4.7.0_0.4.0-RC2` (RC number from git tags) | Staging |
| `hotfix/0.3.1` | `4.7.0+0.3.1` | `4.7.0_0.3.1-abc1234` | Staging |
| PRs (`feature/*`, `fix/*`) | inherited from base | `pr-42-abc1234` | None (build + test only) |

### Guardrails

Enforced in the **Init** stage; the build fails if violated:

- `main`, `release/*` and `hotfix/*` must **not** contain `-SNAPSHOT` or any pre-release suffix
- `develop` **must** contain `-SNAPSHOT`
- `release/*` and `hotfix/*`: `CUSTOM_VERSION` must match the branch name
  (e.g. `release/0.4.0` → `4.7.0+0.4.0`)
- `disableConcurrentBuilds()` prevents parallel runs on the same branch
- PRs (`CHANGE_ID` set) get a unique `pr-<ID>-<SHA>` tag and skip push and Helm update