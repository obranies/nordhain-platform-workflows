# Nordhain platform workflows (demo)

> Nordhain Systems AG is a fictional company. This repository supports a GitHub Actions demo.

The platform engineering team publishes versioned, reusable workflows. Product teams call them with a few lines of YAML and get the same build, test, security scan and attested release, every time.

| Workflow | Purpose |
|---|---|
| `build-and-scan.yml` | Build, test and CodeQL security scan on every push and pull request |
| `release-attested.yml` | Build and push a container image, then create a signed build provenance attestation (SLSA) |

## Use it from a product repository

```yaml
jobs:
  golden-path:
    uses: obranies/nordhain-platform-workflows/.github/workflows/build-and-scan.yml@v1
```

## Embedded toolchains

Build jobs can run on self-hosted runners (here labelled `embedded-toolchain`) where hardware or licensed toolchains are needed, with the same workflow:

```yaml
jobs:
  golden-path:
    uses: obranies/nordhain-platform-workflows/.github/workflows/build-and-scan.yml@v1
    with:
      runs-on: embedded-toolchain
```

## Verify a release

```bash
gh attestation verify oci://ghcr.io/obranies/nordhain-telemetry-gateway:v1.0.0 \
  --owner obranies \
  --signer-workflow obranies/nordhain-platform-workflows/.github/workflows/release-attested.yml
```
