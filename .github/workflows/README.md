# GitHub Actions Workflows

This directory contains the CI/CD workflows for the ArgoCD Transcrypt Plugin.

## Workflows Overview

The reusable parts live in [steled/github-workflows](https://github.com/steled/github-workflows).

### 1. CI (`ci.yml`)
**Trigger:** Pull requests, pushes to `main`, and before every release

**Jobs:** lint (hadolint, shellcheck), build (image and basic checks), test (unit and Kind integration tests). Skipped if no relevant file changed.

### 2. Release (`release.yml`)
**Trigger:** Merged PRs with the `dependencies` label, git tags matching `v*`, manual run

1. For a merged PR: compare `ARGOCD_VERSION` and `TRANSCRYPT_VERSION` with the latest tag; stop if unchanged
2. Run the CI on exactly that commit
3. Create the next **minor** tag (e.g. v1.2.3 → v1.3.0); no tag if the CI fails
4. Build, test and push the image to `ghcr.io/steled/argocd-transcrypt-plugin`, create the GitHub release and open a PR that updates the version references

**Why a minor version?** Argo CD updates add compatibility without breaking existing functionality.

### 3. Commitlint (`commitlint.yml`)
**Trigger:** Pull requests, enforces Conventional Commits.

## Dependency Update Process

### Renovate → Auto-Release Flow

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. Renovate detects new ArgoCD version (weekly on Friday)       │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 2. Renovate creates PR with updates:                            │
│    - docker/Dockerfile (ARG ARGOCD_VERSION)                     │
│    - All workflows (build-args)                                 │
│    - All documentation (README, docs/*)                         │
│                                                                  │
│    Labels: ["dependencies"]                                     │
│    Commit: "feat(deps): update ArgoCD to v2.11.0"               │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 3. Test workflow runs on PR                                     │
│    - Linting, building, testing with new version                │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 4. Manual review and merge                                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 5. Release workflow (PR merged + dependencies label)            │
│    - Detects the version change                                 │
│    - Runs the CI                                                │
│    - Creates and pushes the git tag                             │
│    - Builds, tests, pushes and creates the GitHub release       │
└─────────────────────────────────────────────────────────────────┘
```

## Required Secrets

Configure these secrets in repository settings:

- `RENOVATE_TOKEN`: Personal access token of the Renovate bot (used by `renovate.yml` and for the version reference PR)

`GITHUB_TOKEN` is provided automatically and is used for the GHCR login, tags and releases.

## Manual Release Process

If you need to create a release manually (not via Renovate):

```bash
# Create and push a tag
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0

# The release workflow will automatically build and publish
```

## Troubleshooting

### No release after a dependency PR
**Check:**
1. PR has `dependencies` label
2. PR was merged (not closed without merge)
3. `docker/Dockerfile` contains `ARG ARGOCD_VERSION` change

### Release workflow fails
**Common issues:**
- Missing `packages: write` permission or package access for the repository
- Test failures (fix before releasing)

## Version Strategy

- **Patch (x.y.Z)**: Bug fixes, documentation updates
- **Minor (x.Y.0)**: ArgoCD version updates, new features
- **Major (X.0.0)**: Breaking changes (e.g., Kubernetes API changes)

Renovate + Auto-release handles **minor** bumps for ArgoCD updates automatically.
