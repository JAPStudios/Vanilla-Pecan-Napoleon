# Upstream review

Review date: 2026-12-28

## Scope

The requested upstream organisations were AdGuardTeam, home-assistant, ivpn, mullvad, nextdns, pi-hole and Windscribe. Their public repositories were inventoried in the prior review work (495 repository records across the seven organisations). That inventory is not a source-level audit of every repository. Selection below is limited to components relevant to the current Go VPN codebase.

## Integrated dependency

### Mullvad / wireguard-go

- Repository: https://github.com/mullvad/wireguard-go
- Licence: MIT
- Pinned revision: `v0.0.0-20250219120641-86ccb9b49b8f`
- Integration: already imported through the `replace` directive in `go.mod`, under the upstream module path `golang.zx2c4.com/wireguard`.
- Use: WireGuard device, TUN and connection-bind interfaces used by `internal/wgengine`.
- The upstream source is consumed as a version-pinned Go module dependency; it is not copied wholesale into this repository.

The upstream MIT licence is reproduced in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Reviewed but not imported

| Upstream | Candidate | Assessment |
|---|---|---|
| AdGuardTeam | `dnsproxy` | Apache-2.0. The inspected upstream module requires Go 1.27.5, while this repository targets Go 1.23. It is not a compatible drop-in dependency for the current baseline. |
| home-assistant | `core` and DNS add-ons | Python-based home-automation application/add-on architecture, not a VPN engine component for this Go module. |
| IVPN | `desktop-app-daemon` | Repository is archived. A root-level licence file was not found during review, so source import is blocked pending exact licence verification and component-level suitability review. |
| Mullvad | `gotatun` | Rust-based TUN component under MPL-2.0. It is an alternative implementation in a different language and is not required by the current Go WireGuard integration. |
| NextDNS | `nextdns` | MIT, but the inspected upstream module requires Go 1.26, above this repository's Go 1.23 baseline. |
| Pi-hole | `FTL` | The inspected licence metadata was `NOASSERTION`; no source import should occur until the exact applicable licence is established. |
| Pi-hole | `pi-hole` | EUPL-1.2. A DNS sinkhole product, not a direct replacement for the existing VPN engine or DoH message transport. |
| Windscribe | `ctrld` | MIT and Go 1.23-compatible. It is a broad DNS service/daemon with coupled runtime and platform behaviour; importing it wholesale would duplicate or replace architecture rather than add a narrowly isolated component. |
| Windscribe | `boringtun` | BSD-3-Clause Rust WireGuard implementation; an alternative engine, not needed alongside the existing Go WireGuard engine. |
| Windscribe | `Desktop-App` | GPL-2.0 desktop application. It is not a self-contained Go VPN engine component and has not been imported. |

## Existing independent implementation

The repository's `internal/doh` package implements a bounded RFC 8484 POST exchange using Go's HTTP client. It does not copy AdGuard, NextDNS or Windscribe source. The package currently does not provide upstream selection, system DNS configuration, query logging or integration with the VPN engine.

## Import decision

The necessary upstream implementation for the current WireGuard engine is already integrated as the pinned Mullvad `wireguard-go` module dependency. The other reviewed projects are not merged merely because they belong to the listed organisations: they are complete applications, alternative engines, incompatible with the current Go baseline, have unresolved licensing, or do not provide a directly needed component.

No source files from AdGuardTeam, home-assistant, IVPN, NextDNS, Pi-hole or Windscribe were copied into this branch. No claim is made that the entire VPN product is complete. Additional imports should be made only after component-level source review, compatibility checks, licence verification, tests and integration work.

## Source repositories

- https://github.com/AdguardTeam/dnsproxy
- https://github.com/home-assistant/core
- https://github.com/ivpn/desktop-app-daemon
- https://github.com/mullvad/wireguard-go
- https://github.com/nextdns/nextdns
- https://github.com/pi-hole/FTL
- https://github.com/Windscribe/ctrld
- https://github.com/Windscribe/boringtun
- https://github.com/Windscribe/Desktop-App
