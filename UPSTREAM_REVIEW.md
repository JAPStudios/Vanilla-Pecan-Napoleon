# Upstream Repository Review

Review date: 2026-12-29

## Scope and integration rule

This review examines relevant repositories within the upstream organisations supplied for Vanilla Pecan Napoleon. It does not mirror entire organisations or copy unrelated repositories wholesale. A repository is incorporated only when its function, runtime, platform support, licence obligations and integration boundary have been checked. The goal is a coherent VPN and secure-networking codebase, not a collection of unrelated applications.

The current project declares Go 1.23 in `go.mod`. Its existing WireGuard engine dependency is Mullvad's `wireguard-go`, pinned at `v0.0.0-20250219120641-86ccb9b49b8f`. The repository currently has no project-wide licence file. The dependency's MIT notice is recorded separately in `THIRD_PARTY_NOTICES.md`.

## Repositories examined

| Source repository | Observed technology / licence | Integration decision |
|---|---|---|
| [AdguardTeam/dnsproxy](https://github.com/AdguardTeam/dnsproxy) | Go DNS proxy; Apache-2.0; current `go.mod` declares Go 1.27.5. | Not imported into the Go 1.23 project. The current runtime requirement is incompatible. Reassess only after a deliberate Go toolchain upgrade and API-level review. |
| [AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome) | Full network-wide DNS filtering application. | Not imported wholesale. It is an independently deployable DNS product, not a small WireGuard or DoH library. Any future component selection requires path-level licence and dependency review. |
| [home-assistant/core](https://github.com/home-assistant/core) | Python home-automation platform; Apache-2.0 repository licence. | Not imported. Its application runtime and purpose do not fit the Go VPN engine. |
| [ivpn/desktop-app](https://github.com/ivpn/desktop-app) | Desktop VPN application; GPL-3.0 project licence. Its daemon module currently declares Go 1.26.0. | Not imported wholesale. It is a complete cross-platform application with a different architecture, runtime baseline and copyleft obligations. Individual protocol or platform ideas may be reviewed separately. |
| [mullvad/gotatun](https://github.com/mullvad/gotatun) | Rust WireGuard implementation; MPL-2.0; Rust 1.95 workspace. | Not imported into the Go implementation. It is a separate Rust engine, not a drop-in Go package. Retain as a possible separate engine implementation if a Rust component is intentionally introduced. |
| [mullvad/wireguard-go](https://github.com/mullvad/wireguard-go) | Go WireGuard engine; MIT. | Already used as the pinned WireGuard dependency in `go.mod`. Its required MIT notice is recorded in `THIRD_PARTY_NOTICES.md`. |
| [nextdns/nextdns](https://github.com/nextdns/nextdns) | Go DNS-over-HTTPS proxy/client; current `go.mod` declares Go 1.26.0. | Not imported into the Go 1.23 project. Runtime requirement is incompatible and the repository is a separate client application. |
| [pi-hole/FTL](https://github.com/pi-hole/FTL) | C DNS filtering engine; GitHub reports no standard SPDX licence identifier for the repository. | Not imported. It is a separate C application and its repository-level licence metadata requires further verification before reuse. |
| [Windscribe/ctrld](https://github.com/Windscribe/ctrld) | Go DNS forwarding proxy; MIT; current module declares Go 1.23.0. | Best candidate for a focused follow-up evaluation because its language/runtime and DNS-forwarding role are closer to this project. It has not been added as a dependency or copied into this repository; its configuration model, API boundary, platform behaviour and transitive dependencies still require testing. |

## Remaining upstream scope

The supplied organisation links are organisation-wide repository indexes, not individual component specifications. This review does not claim that every repository in those organisations has been inspected. In particular, it does not certify every repository under AdguardTeam, Home Assistant, IVPN, Mullvad, NextDNS, Pi-hole or Windscribe, and it does not create mirrors of those organisations.

No upstream source code other than the already-pinned Mullvad WireGuard dependency is newly imported by this review. No upstream repository is modified. No upstream history is rewritten or merged into this project.

## Current repository boundary

The current codebase contains WireGuard configuration parsing and validation, a WireGuard device-engine adapter, native TUN entry points for Darwin, Linux and Windows, and a DNS-over-HTTPS resolver. It does not yet provide a complete end-user VPN session lifecycle or a complete system DNS/network configuration layer. Upstream selection must address those missing integration boundaries without replacing the existing project architecture indiscriminately.
