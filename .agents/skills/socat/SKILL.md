---
name: socat
description: 'Socket relay tool for VM console access and port relays (eth0 to loopback).

  Use when working with port relays, socat, or loopback service exposure.'
---

# socat -- Socket relay tool

## Candy Properties

| Property | Value |
|----------|-------|
| Install files | `charly.yml`, `task:` |

## Packages

RPM: `socat`, `iproute`

## Cross-distro coverage

`rpm:` (Fedora), `pac:` (Arch), `deb:` (Debian/Ubuntu — `socat`, `iproute2`). Full parity.

## Usage

```yaml
# charly.yml
my-image:
  candy:
    - socat
```

## Relaying a loopback service

A service that listens only on `127.0.0.1` is unreachable through a published port. A candy that
needs it outside requires this candy and runs the wrapper as a `service:`, one per port:

```yaml
my-app:
  candy:
    require:
      - '@github.com/opencharly/layer-socat:v2026.338.1006'
    service:
      - name: relay-18789
        exec: /usr/local/bin/relay-wrapper 18789
        enable: true
        restart: always
        scope: system
```

## Used In Boxes

- Part of the `charly` candy's full toolchain (used in `githubrunner`)

## Related Candies

- `/charly-infrastructure:virtualization` -- part of the `charly` candy alongside socat
- `/charly-infrastructure:gocryptfs` -- part of the `charly` candy alongside socat

## When to Use This Skill

Use when the user asks about:

- Port relay setup (eth0 to loopback)
- socat configuration
- Exposing loopback-only services
- The `socat` candy or a `relay-wrapper` service

## Author + Test References

- `/charly-image:layer` — candy authoring reference (tasks, vars, env_provide, tests block syntax)
- `/charly-check:check` — declarative testing framework for the `check:` block
