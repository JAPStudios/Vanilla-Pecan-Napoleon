# Vanilla Pecan Napoleon

Vanilla Pecan Napoleon is the Virtual Private Network (VPN) through which Sweet Shop: Internet Café provides all of its services using every form of technology it deploys.

## Ownership and service scope

The stated ownership chain is:

**HeLLP → Sweet Shop: Survival Service → Sweet Shop: Internet Café**

Sweet Shop: Internet Café is intended to operate as a not-for-profit electricity and internet service provider for residential and commercial users in rural and urban areas globally, without discrimination. Its scope includes the VPN and related digital services, electricity and internet supply, infrastructure, staffing, and the manufacture of devices and equipment for sale through Sweet Shop: Digital Pantry.

## Current repository implementation

The repository currently contains a Go 1.23 codebase with:

- WireGuard configuration parsing and validation in `internal/wgconfig`.
- A WireGuard device-engine wrapper in `internal/wgengine`, using the Mullvad `wireguard-go` fork already declared in `go.mod`.
- A platform TUN-device adapter in `internal/wgengine/platform_tun.go`.
- An RFC 8484 DNS-over-HTTPS POST resolver in `internal/doh`.
- A `vpnctl validate <wireguard-config>` command.

The command-line entry point currently validates a configuration; it does not yet launch a complete VPN session. The engine wrapper can start a WireGuard device when a caller supplies a TUN device and bind implementation, but operating-system interface addressing, route management, system DNS installation and complete service lifecycle integration are not yet implemented by the CLI. The DoH resolver is not yet connected to a DNS policy/upstream-selection service or operating-system DNS configuration.

## Upstream integration

The selected upstream repositories have been inventoried for functional relevance, language/runtime compatibility, maintenance state and licensing. The Mullvad WireGuard fork is already declared as the WireGuard implementation dependency. Other projects are separate applications, runtimes or services, not interchangeable libraries. Their source should be integrated only through a technically appropriate module, adapter, service boundary or separately maintained component.

See [UPSTREAM_REVIEW.md](UPSTREAM_REVIEW.md) for the review and integration decisions. That review distinguishes existing dependencies, candidates for integration and repositories that cannot responsibly be merged wholesale into this Go VPN codebase.

## Build and test

Requires Go 1.23 or later.

```sh
go test ./...
go build ./cmd/vpnctl
```

These are the documented local verification commands. A successful run is not asserted by this documentation update.

## Licensing

No top-level project licence file was present when this branch was prepared. The project-wide licence and complete third-party notices must be established before distributing binaries or incorporating additional upstream source. Do not remove or replace upstream copyright and licence notices.
