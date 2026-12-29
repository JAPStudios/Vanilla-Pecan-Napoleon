# Vanilla Pecan Napoleon

Vanilla Pecan Napoleon is the VPN software project within Sweet Shop: Internet Café. The current codebase is an early Go implementation containing WireGuard configuration parsing and validation, a WireGuard device-engine adapter, a native TUN entry point for Darwin, Linux and Windows, and a DNS-over-HTTPS resolver.

## Current implementation

- `cmd/vpnctl`: validates a WireGuard configuration with `vpnctl validate <wireguard-config>`.
- `internal/wgconfig`: parses and validates supported interface and peer configuration fields.
- `internal/wgengine`: configures and starts the WireGuard device using a caller-supplied TUN device and bind.
- `internal/wgengine/platform_tun.go`: creates a native TUN device and starts the engine on Darwin, Linux and Windows.
- `internal/doh`: sends DNS wire-format messages to an HTTPS DNS-over-HTTPS endpoint using RFC 8484 POST requests.

The WireGuard engine is provided by the pinned Mullvad `wireguard-go` dependency in `go.mod`. Its MIT licence is reproduced in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Current boundaries

This repository is not yet a complete end-user VPN client or global internet/electricity service. The CLI currently validates configuration; it does not establish a VPN session. The engine accepts a TUN device and bind, while platform interface addressing, operating-system routes, DNS installation, permissions and lifecycle integration remain unimplemented at this layer. The DoH resolver is not yet integrated with system DNS configuration or the WireGuard engine.

The repository does not currently declare a project-wide licence. The third-party notice documents the licence of the existing WireGuard dependency only; it does not grant a licence to this project.

## Build and test

The Go module declares Go 1.23. Run:

```sh
go test ./...
go vet ./...
```

The GitHub Actions workflow also runs `go mod tidy`, tests and vetting. See [UPSTREAM_REVIEW.md](UPSTREAM_REVIEW.md) for the source review of the supplied upstream repositories and the reasons code was or was not incorporated.
