# Release Packaging

This guide covers the minimum packaging flow for GitHub releases.

## What It Produces

Run this from the repo root:

```bash
make release-packages TAG=v0.5.0
```

The command builds Linux `amd64` and `arm64` release bundles under `dist/releases/`.

Each architecture gets:

- one `.tar.gz` archive
- one matching `.sha256` file

Asset naming follows this pattern:

- `roambench-release-<shortsha>-<yyyymmdd>-linux-amd64.tar.gz`
- `roambench-release-<shortsha>-<yyyymmdd>-linux-arm64.tar.gz`

## Bundle Contents

Each archive contains:

- `roambench`
- `roambench-worker` (since v0.6.0)
- `roambench-agent` (since v0.6.0)
- `README.md`
- `LICENSE`
- `roambench.example.toml`
- `roambench.quickstart.toml`
- `roambench.service`

## How Versioning Works

- the binary version banner is injected via build `ldflags`
- pass the intended release tag with `TAG=vX.Y.Z`
- the script strips the leading `v` before embedding the version string into the binary

That means:

- `TAG=v0.5.0` produces a binary that reports `RoamBench v0.5.0`
- local `make build` uses `git describe` output when available

## Publish Sequence

1. Update `CHANGELOG.md` and release notes for the chosen tag.
2. Create or verify the tag you want to ship.
3. Run `make release-packages TAG=vX.Y.Z`.
4. Upload the two archives and two `.sha256` files to the GitHub release.
5. Verify the generic installer script against the uploaded assets:

```bash
bash scripts/install-roambench.sh vX.Y.Z /usr/local/bin
```

The installer requires `roambench` in the archive and installs `roambench-worker` and `roambench-agent` as well when they are present, so older release archives keep working.

## Notes

- the package script uses `CGO_ENABLED=0` for portable Linux release binaries
- release binaries retain Go symbol metadata so `govulncheck` can report reachable vulnerabilities precisely; do not strip symbols before the security scan
- release artifacts are written under `dist/`, which is already ignored by git
- if you need a different output path, call the script directly:

```bash
scripts/package-roambench-release.sh --tag v0.5.0 --output-dir /tmp/roambench-release-assets
```
