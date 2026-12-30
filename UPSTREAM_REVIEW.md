# Upstream review

Review date: 2026-12-30

This document records a source-level compatibility review of the upstream projects named for Vanilla Pecan Napoleon. It does not claim that complete upstream repositories have been imported, mirrored or merged.

## Current project baseline

- Repository: https://github.com/JAPStudios/Vanilla-Pecan-Napoleon
- Language: Go
- Module baseline: Go 1.23
- Existing WireGuard engine dependency: Mullvad's `wireguard-go`, pinned in `go.mod`
- Existing project code includes WireGuard configuration parsing, a device-engine adapter, platform TUN entry points and a DNS-over-HTTPS resolver.

## Upstream findings

| Upstream | Reviewed component | Observed language / baseline | License | Integration assessment |
|---|---|---|---|---|
| Mullvad | `mullvad/wireguard-go` | Go 1.21 module | MIT | Already used as the pinned WireGuard engine dependency. Avoid copying a second engine implementation. |
| Windscribe | `Windscribe/ctrld` | Go 1.23.0; toolchain 1.23.7 | MIT | Potential reference for DNS configuration and service management. It is a standalone DNS-control application with a broad dependency set, not a drop-in library. Review specific packages before importing. |
| AdGuard | `AdguardTeam/dnsproxy` | Go 1.27.5 | Apache-2.0 | DNS proxy functionality is relevant, but the current module baseline is newer than this project's Go 1.23 baseline. Do not import without a deliberate toolchain and dependency upgrade. |
| NextDNS | `nextdns/nextdns` | Go 1.26.0 | MIT | Relevant as a DNS client/reference implementation, but its declared Go baseline is newer than this project's. Do not import without a deliberate toolchain and dependency upgrade. |
| IVPN | `ivpn/moddns` | Multi-component DNS service; repository includes API, app, proxy, blocklists and tests | GPL-3.0 | Relevant DNS-service reference. Its README says self-hosting is not supported; it is not a drop-in library. Review the GPL-3.0 obligations and component boundaries before any code reuse. |
| Home Assistant | `home-assistant/core` | Python; current metadata requires Python 3.14.2 or later | Apache-2.0 | Home-automation platform, not a VPN engine or Go DNS library. Treat as a separate optional integration target rather than merging its application into this Go repository. |
| Pi-hole | `pi-hole/FTL` | C17 | EUPL-1.2 | DNS filtering engine with a distinct language, build system and reciprocal licensing terms. Keep separate unless a specific interoperability boundary and licence plan are chosen. |
| IVPN | `ivpn/desktop-app` | Repository is listed in the IVPN organisation; not source-reviewed in this pass | Not verified | No code or licence conclusion is drawn. Review the actual repository files before assessing a particular component. |

## Integration decision

The existing Mullvad WireGuard dependency is the only upstream implementation currently declared in `go.mod`. The other reviewed projects should not be copied wholesale into this repository. Their languages, application boundaries, toolchain requirements, self-hosting constraints and licences differ.

The next technically coherent integrations should be narrow and independently testable: DNS upstream selection and policy, operating-system DNS/route lifecycle, and optional service-management adapters. A selected component should be pinned to a specific upstream revision, have its complete licence and notices preserved, and be covered by project tests before it is merged.

## Scope and limitations

- Repository metadata, root directory listings and selected source, module and licence files were fetched for the named upstreams.
- No full upstream repository mirror was created.
- No source files from AdGuard, Home Assistant, IVPN, NextDNS, Pi-hole or Windscribe were imported.
- The existing Mullvad WireGuard dependency remains the sole reviewed upstream code dependency in `go.mod`.
- No local build or test run is represented by this review.
- This repository does not currently declare its own project-wide licence.
