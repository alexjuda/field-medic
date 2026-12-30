# field-medic

Kitchen-sink debug image kit.

One repo, one Dockerfile, public on GitHub, images on GHCR. Edit the Dockerfile directly to add tools; build locally or via CI.

- **Base:** `debian:bookworm-slim`
- **Packages:** apt for libs (curl, dig, mtr, tcpdump, psql, redis-cli, ...), [eget](https://github.com/egench/eget) for static CLI binaries (kubectl, helm, ...)
- **Arch:** arm64 for now; amd64 behind a flag
- **No version pinning** — debug kit, not supply chain

## Usage

```bash
docker build --platform linux/arm64 -t field-medic .
```

CI builds and pushes to `ghcr.io/alexjuda/field-medic` on push (`latest` + `sha-<short>`) and tags (semver).

## Adding a tool

Edit the Dockerfile: apt package → `apt-get install`, static binary → eget line. That's it.