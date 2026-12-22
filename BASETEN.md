# Baseten's proot fork

Baseten's composed voice images (basetenlabs/voice-agent, `src/truss_compose`) run every part
under this proot. Releases are upstream proot plus the commits below, built by
`.github/workflows/release.yml` and published as release assets.

## Changes from upstream (proot-me/proot)

- `portmap: --reserve-port`, so `-n` moves a bind off a port that another part will bind.
- `portmap`: netcoop binds are tracked per socket, and a bind moves only when its port is taken.
- `canon`: `/proc/<pid>` of processes this proot does not trace is hidden.
- `prctl`: `PR_SET_DUMPABLE` with 1 is allowed.
- `seccomp`: `accept`, `accept4` and `getpeername` are no longer trapped.

## Releases

- Tags are `v<upstream version>-b10.<n>`, such as `v5.5.0-b10.4`. Publishing a release with a new
  tag runs `release.yml`, which builds static `proot` and `care` on `ubuntu-24.04`, attests their
  build provenance and attaches them with `SHA256SUMS`.
- Check a downloaded binary with
  `gh attestation verify proot --repo basetenlabs/proot`.
- Consumers pin the release URL and its SHA-256, as voice-agent's `src/truss_compose/Dockerfile`
  does.
- To sync with upstream, merge `proot-me/proot`'s master into master and cut a new tag.
