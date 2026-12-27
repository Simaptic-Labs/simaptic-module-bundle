# simaptic-module-bundle

The default module packs for Simaptic CE in one download, so an install doesn't
have to fetch each pack. You don't need to clone this repository: Simaptic CE
downloads the bundle from its releases.

- Each release holds `simaptic-module-bundle-<version>.tar.gz` (with
  `registry.yaml` at its root), `registry.yaml.sha256` and `SHA256SUMS`.
- The contents are the packs pinned by
  [simaptic-default](https://github.com/Simaptic-Labs/simaptic-default).
- The `Bundle cut` workflow in
  [simaptic-pack-ci](https://github.com/Simaptic-Labs/simaptic-pack-ci) builds and
  verifies each bundle, then publishes it as release `bundle-<version>`.
  A published bundle is never rebuilt.

The packs are for authorized security testing, red-team engagements and research
only.
