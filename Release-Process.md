# Release Process

## Automated Workflows

- **CI (`.github/workflows/ci.yml`):** Runs `npm run lint`, `npm test`, and `npm pack --dry-run` on Node `20` and `22` for pushes and PRs to `main`.
- **CodeQL (`.github/workflows/codeql.yml`):** Runs static JavaScript security analysis on pushes, PRs, and weekly schedules.
- **Pages (`.github/workflows/pages.yml`):** Deploys `docs/` to `https://ohaizake.github.io/kefind/` on `main` updates.
- **Release (`.github/workflows/release.yml`):** Triggered by pushing a `v*` tag.

## Cutting a Release

1. Update `version` in `package.json`, sync `package-lock.json`, and add release notes to `CHANGELOG.md`.
2. Merge via PR into `main` with passing CI and CodeQL checks.
3. Push an annotated tag matching `v<version>`:

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

`release.yml` verifies tag/version parity, packs `@ohaizake/kefind-<version>.tgz`, creates the GitHub Release, and publishes `@ohaizake/kefind` to GitHub Packages.
