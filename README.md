# Vanilla Pecan Napoleon

Vanilla Pecan Napoleon is the VPN component for Sweet Shop: Internet Café. It is intended to provide the network privacy and connectivity layer used by the wider service suite.

## Current implementation

The repository currently contains a Go 1.23 codebase with:

- WireGuard configuration parsing and validation in `internal/wgconfig`.
- A WireGuard device-engine wrapper in `internal/wgengine`, using the Mullvad `wireguard-go` fork already declared in `go.mod`.
- A platform TUN-device adapter in `internal/wgengine/platform_tun.go`.
- A DNS-over-HTTPS RFC 8484 POST resolver in `internal/doh`.
- A `vpnctl validate <wireguard-config>` command.

The current command-line entry point validates a configuration; it does not yet launch a complete VPN session. The engine wrapper can start a WireGuard device when a caller supplies a TUN device and bind implementation, but operating-system interface addressing, route management, system DNS installation and full service lifecycle integration are not yet implemented by the CLI. The DoH resolver is not yet connected to a DNS policy/upstream-selection service or the operating-system DNS configuration.

## Upstream compatibility

Selected upstream projects from AdGuard, Home Assistant, IVPN, Mullvad, NextDNS, Pi-hole and Windscribe have been reviewed for technical relevance, language/runtime compatibility and licensing. The Mullvad WireGuard fork is already the only one of those reviewed projects declared as a code dependency. The other projects are separate applications or services, not interchangeable libraries; importing their complete repositories into this Go VPN component would not create a coherent build.

See [UPSTREAM_REVIEW.md](UPSTREAM_REVIEW.md) for the source inventory, compatibility findings and exact limits of the review.

## Build and test

Requires Go 1.23 or later.

```sh
go test ./...
go build ./cmd/vpnctl
```

These commands are the repository's documented local verification steps. A successful run has not been asserted by this README.

## Licensing

No top-level project licence file was present in the repository tree when this README was updated. The existing WireGuard dependency has its own upstream licence. A project-wide licence and complete third-party notices should be established before distributing binaries or incorporating additional upstream source.
