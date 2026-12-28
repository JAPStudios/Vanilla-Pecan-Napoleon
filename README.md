# Vanilla Pecan Napoleon

Vanilla Pecan Napoleon is a Go-based VPN software project. The current repository contains a WireGuard configuration parser and validator, a WireGuard device-engine adapter, a platform TUN entry point, and a DNS-over-HTTPS message resolver.

## Current components

- `cmd/vpnctl`: command-line validation of a WireGuard configuration using `vpnctl validate <wireguard-config>`.
- `internal/wgconfig`: parses and validates the supported WireGuard configuration fields, interface addresses, DNS addresses, peer keys, allowed IP prefixes, endpoints and keepalive values.
- `internal/wgengine`: configures and starts a WireGuard device using a caller-supplied TUN device and bind implementation.
- `internal/wgengine/platform_tun.go`: creates a native TUN device on Darwin, Linux and Windows and starts the engine with the default WireGuard bind.
- `internal/doh`: sends DNS wire-format messages to an HTTPS DNS-over-HTTPS endpoint using RFC 8484 POST requests.

## Current limitations

This repository is not yet a complete end-user VPN service. The caller remains responsible for platform-specific interface address configuration, operating-system route configuration, DNS installation, permissions and related lifecycle management. The current CLI validates configuration; it does not establish a VPN session. The DoH resolver is a separate component and is not yet wired into system DNS configuration or the WireGuard engine.

No project-wide licence is declared in the repository at this time. Third-party dependency licensing is documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Do not assume the upstream dependency's licence also licenses this project.

## Build and test

The module targets Go 1.23. Run:

```sh
go test ./...
go vet ./...
```

The GitHub Actions workflow runs module tidying, tests and vetting on pushes and pull requests.
