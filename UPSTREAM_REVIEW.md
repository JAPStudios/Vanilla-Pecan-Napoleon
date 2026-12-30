# Upstream review

Review date: 2026-12-29

This document records a compatibility and licensing review of the upstream projects identified for Vanilla Pecan Napoleon. A repository being public does not make its entire codebase a suitable dependency or grant permission to remove its notices and licence obligations.

## Current dependency

- `mullvad/wireguard-go`: already used by this repository through the pinned Go module replacement in `go.mod` (`v0.0.0-20250219120641-86ccb9b49b8f`). Its upstream module declares Go 1.21 and uses the MIT licence. Keep the pinned dependency and its licence notice; do not duplicate the entire upstream repository inside this project without a concrete need.

## Candidates reviewed; not imported

- `Windscribe/ctrld`: Go 1.23.0 with toolchain 1.23.7; MIT. It is a substantial DNS proxy/agent with resolver protocols, policy, service lifecycle and platform-specific DNS configuration. It is the closest Go-based DNS integration candidate, but it is not a drop-in package: importing the whole application would bring a large dependency graph and competing application/service layers. Review individual packages and interfaces before any selective integration.
- `AdguardTeam/dnsproxy`: Go 1.27.5; Apache-2.0. Its current Go requirement is above this repository's Go 1.23 baseline. Do not add it without an intentional toolchain upgrade and compatibility/test review.
- `nextdns/nextdns`: Go 1.26.0; MIT. Its current Go requirement is above this repository's Go 1.23 baseline. Do not add it without an intentional toolchain upgrade and compatibility/test review.
- `home-assistant/core`: Python-based home-automation platform; Apache-2.0. It is not a VPN or Go DNS library. Treat it as a separate service/integration target, not source to merge into the VPN engine.
- `ivpn`: the organisation has multiple platform-specific repositories, including Android and desktop components. The previously queried `ivpn/desktop-app` path did not resolve. The platform clients are not interchangeable with this Go engine; review a specific supported component and its current licence before considering reuse.
- `pi-hole/FTL`: C-based DNS engine; EUPL-1.2. It is a separate DNS server, not a Go library. EUPL copyleft and source-distribution obligations require a deliberate compatibility decision before incorporating or distributing derivative code.

## Current project boundaries

The current repository contains a Go VPN foundation: WireGuard configuration parsing/validation, a WireGuard engine adapter, native TUN entry points and a standalone DoH resolver. It is not yet a complete end-user VPN client. The existing README describes remaining work in platform networking, route/DNS setup, permissions and lifecycle integration.

No source code from the candidate repositories above has been copied or merged by this review. The only upstream code dependency currently declared is the pinned Mullvad WireGuard implementation. Any future import should be limited to a named component, retain all required notices, record the exact upstream commit and licence, and pass tests on the supported platforms.
