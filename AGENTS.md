# AGENTS.md

Single-purpose repo: builds an Alpine "toolbox" container image of network tools (`Containerfile`). There is no application code, test suite, or lint/typecheck step.

## Changing the image

- Add/remove packages by editing `extra-packages` (one package name per line, no comments). `Containerfile` copies it to `/` and runs `cat /extra-packages | xargs apk add`, so it must remain parseable by `xargs`/`apk`.
- Base image is `alpine:3.25`; keep the `LABEL version=` in `Containerfile` roughly in sync with it.
- Verify changes by building with Podman/Buildah, not Docker (CI uses `redhat-actions/buildah-build`):
  ```sh
  podman build -t net-tools .
  podman run --rm net-tools <command-to-check>
  ```

## CI / publishing

- `.github/workflows/ci.yml`: on PRs/pushes to `main` and weekly, builds the image, generates an SBOM, and runs Grype at `severity-cutoff: high`. With `fail-build: false` the scan does not actually fail the job despite the comment claiming it will; don't assume CI blocks vulnerable images.
- `.github/workflows/build-and-push.yml`: on pushes to `main`, builds and pushes `ghcr.io/<owner>/net-tools` tags `latest` and `<sha>`.
- `.github/workflows/podman-image.yml`: leftover duplicate build workflow (builds `my-new-image` on every push); don't treat it as the release path.
- Dependency updates are configured in both `.github/dependabot.yml` (GitHub Actions + Docker base image) and `renovate.json`; expect bump PRs touching workflow action versions and the `FROM` tag.
