# y-decimal fork of magnusoverli/opencode

This repository is a fork of <https://github.com/magnusoverli/opencode>
(the Home Assistant OpenCode add-on), maintained by y-decimal for the
private ha-oc node. It publishes stable-channel images only, under
`ghcr.io/y-decimal/ha_opencode`. The beta folder (`ha_opencode_beta/`) is
kept dormant from upstream for merge compatibility and is not built or
released from this fork.

Upstream wrapper code is released under the Unlicense (see `UNLICENSE`);
bundled third-party components keep their own licenses (see
`THIRD-PARTY-LICENSES.md`). OpenChamber (MIT) and OpenCode (MIT) are
consumed as pinned upstream revisions at build time, exactly as upstream
does; neither is forked here.

## Divergence from upstream

- Distribution identity: add-on image, repository URL, image labels and
  the stable release workflow point at this fork (`ghcr.io/y-decimal/...`).
- Stable version line: fork releases use their own `3.9.x` numbering so
  they can never be mistaken for upstream `3.6.x` releases.
- Runtime fetches that referenced the upstream repository (HA deprecation
  patterns) now read from this fork.
- Deliberate pin bumps (OpenChamber/OpenCode) with their patch ports and
  a regenerated security lock, each gated behind CI before install.

Everything else — features, options, startup hooks, tests — is upstream
until a change is listed above or in the changelog. Rebase policy: track
upstream `main`; resolve conflicts in favour of upstream except for the
divergences listed here. The upstream add-on slug
(`f5588468_ha_opencode`) remains the production instance and rollback
path until a separately approved cutover.
