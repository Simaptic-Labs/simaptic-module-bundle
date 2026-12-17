# simaptic-module-bundle-sponsors

The private mirror of Simaptic CE's offline module bundle: a snapshot of the default
module packs and the registry entries they need, so Simaptic CE can install its default
modules without fetching each pack.

- Core fetches the bundle from a release of this repository with a scoped token.
  Operators do not clone it.
- The bundle is produced by `bundle/cut.py` in `empire-pack-ci` (the `Bundle cut`
  workflow) and verified there. The workflow never publishes: the owner creates
  release `bundle-<ref>` here from the uploaded artifact. A published ref is never rebuilt.
- Each release holds `simaptic-module-bundle-<ref>.tar.gz` (with `registry.yaml` at
  its root), `registry.yaml.sha256` and `SHA256SUMS`.
- The contents are the packs pinned by `empire-default` (see `empire-default-sponsors`).

This repository is populated at release time and holds no bundle until the first
release is published.

The packs are for authorized security testing, red-team engagements and research only.
