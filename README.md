# socat

A socket-relay tool for OpenCharly images — relays an eth0-bound TCP port to the
same port on loopback.

The `socat` candy installs the `socat` binary plus `iproute` (the `ip` command)
and ships the `relay-wrapper` script at `/usr/local/bin/relay-wrapper`. A candy
that needs a relay requires `socat` and runs `relay-wrapper <port>` as a
`service:`; the wrapper discovers the container's non-loopback IP with
`ip -4 addr` and execs
`socat TCP-LISTEN:PORT,bind=ETH_IP,fork TCP:127.0.0.1:PORT`.

## What it provides

| Property | Value |
|---|---|
| Layer / candy | `socat` |
| Binary | `/usr/bin/socat` |
| Wrapper | `/usr/local/bin/relay-wrapper` |
| Packages | `socat`, plus `iproute`/`iproute2` (per distro) |
| Distros | Fedora, Arch, Debian, Ubuntu |
| Service / port | none — a consuming candy declares the relay service |

## How to use it

A candy that needs a relay lists this repository in its `require:` and declares
the service. To add the tool to a box without a relay, pin this repo in the box's
`candy:` list:

```yaml
my-box:
  candy:
    base: fedora
    candy:
      - '@github.com/opencharly/layer-socat:v2026.240.0229'
```

The candy's `plan:` asserts the `socat` binary, the executable wrapper, the
wrapper's usage error on a missing port, and the `iproute` package (mapped per
distro).

## Layout

- `charly.yml` — the `socat:` candy entity (the `package:`, the
  `distro.{arch,debian,fedora,ubuntu}:` sections, the wrapper `copy:` step, and
  the `check:` probes) and the embedded `socat-skill:` skill entity.
- `relay-wrapper` — the port-relay wrapper script.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — this user overview.

## Related

- Owning skill: `/charly-infrastructure:socat`
- VM console access: `/charly-infrastructure:virtualization`
- [`opencharly/charly`](https://github.com/opencharly/charly) — the charly CLI and image builder
- [`opencharly/opencharly`](https://github.com/opencharly/opencharly) — the umbrella
