# Upstream repository review

Review date: 2026-12-29

## Integration rule

Only source that is technically needed, compatible with this module's Go 1.23 baseline, and covered by a verified licence should be imported. Repository-wide copying is not an integration strategy. Unrelated applications, incompatible modules and code with unresolved licensing are not copied into this project.

## Integrated dependency

### Mullvad `wireguard-go`

- Upstream: https://github.com/mullvad/wireguard-go
- Pinned revision: `86ccb9b49b8f` (the revision recorded in `go.mod`)
- Licence: MIT, verified from the licence file at that exact revision.
- Use: WireGuard device implementation used by `internal/wgengine`.
- Status: already integrated as a Go module dependency. No duplicate source import is required.

## Reviewed candidates

| Source | Finding | Decision |
|---|---|---|
| AdGuardTeam/dnsproxy | Apache-2.0; current upstream module declares Go 1.27.5, above this project's Go 1.23 baseline. It is a substantial DNS proxy supporting DoH, DoT, DoQ and DNSCrypt. | Do not import into the current Go 1.23 module. Reassess after an intentional Go toolchain upgrade and interface design. |
| home-assistant/core | Apache-2.0 Python home-automation application, not a Go VPN engine component. | No source imported; not a direct dependency for the current VPN implementation. |
| ivpn/desktop-app-daemon | The inspected repository path did not expose a root README or licence file through the GitHub contents endpoint. Its licensing and component boundaries remain unverified. | No source imported pending a complete licence and source review. |
| mullvad/wireguard-go | MIT Go WireGuard implementation; the exact pinned revision is already the module replacement used by this project. | Retain the existing dependency; do not duplicate its source tree. |
| mullvad/gotatun | Rust-based alternative transport/tunnel implementation, not a drop-in Go package for the existing engine. | No source imported. |
| nextdns/nextdns | Go DNS client/agent; the inspected current module requires Go 1.26, above this project's Go 1.23 baseline. | Do not import into the current module. |
| pi-hole/FTL | C-based Pi-hole engine; the inspected licence file identifies EUPL-1.2. It is a DNS filtering/application component, not a Go WireGuard engine. | No source imported; separate process/interface and licence obligations would need review before any integration. |
| pi-hole/pi-hole | EUPL-1.2 DNS filtering application, not a direct VPN-engine library. | No source imported. |
| Windscribe/ctrld (canonical repository: Control-D-Inc/ctrld) | MIT; Go 1.23.0. It is a configurable DNS forwarding proxy with platform/service management and a much broader dependency surface. | Technically closer to the current Go baseline, but not a drop-in resolver replacement. No source imported pending a focused API, security and dependency review. |
| Windscribe/boringtun | Rust userspace WireGuard implementation under BSD-3-Clause; a fork of cloudflare/boringtun. | Alternative implementation, not needed alongside the existing Go engine; no source imported. |
| Windscribe/Desktop-App | Full desktop application rather than a small reusable VPN engine component; GPL-2.0. | No source imported into this Go module. |

## Scope of this review

The supplied organization repository pages contain many projects beyond the candidates listed above. This review is not a claim that every repository in those organizations has been individually audited. It records the concrete candidate-level checks above and prevents unreviewed bulk imports.

No upstream application has been copied wholesale. No new runtime dependency has been added by this review. The only upstream implementation currently used by the project remains the pinned Mullvad WireGuard Go module in `go.mod`.
