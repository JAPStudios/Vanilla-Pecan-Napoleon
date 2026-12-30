# Upstream review

Review date: 2026-12-30

This document records repository discovery and selected source-level compatibility checks for the upstream organisations named for Vanilla Pecan Napoleon. It does not claim that complete upstream repositories have been cloned, mirrored, exported, imported or merged.

## Target repository state

Repository: https://github.com/JAPStudios/Vanilla-Pecan-Napoleon

Default branch: `main`

Current target tree reviewed: Go 1.23 project with WireGuard configuration parsing, a WireGuard device-engine wrapper, a platform TUN adapter, a standalone RFC 8484 DoH resolver and a validation-only CLI entry point.

The current `go.mod` already replaces `golang.zx2c4.com/wireguard` with the Mullvad fork at revision `v0.0.0-20250219120641-86ccb9b49b8f`. No second copy of that engine is required.

The current tree contains no top-level `LICENSE` file and no `THIRD_PARTY_NOTICES.md`. The README was empty before this review update.

## Organisation repository discovery

The GitHub repository search returned the following public-repository inventory across pages 1 and 2:

| Organisation | Repositories returned |
| --- | ---: |
| AdguardTeam | 125 |
| home-assistant | 131 |
| ivpn | 17 |
| mullvad | 121 |
| nextdns | 6 |
| pi-hole | 23 |
| Windscribe | 75 |
| Total | 498 |

This is a repository-name inventory from GitHub search results. It is not a clone, source audit or licence audit of all 498 repositories.

## Selected repository review

| Organisation | Repository | Language/runtime and compatibility | Licence | Finding |
| --- | --- | --- | --- | --- |
| Mullvad | `mullvad/wireguard-go` | Go module; declares Go 1.21 | MIT | Already used through the existing `go.mod` replacement. No duplicate source import is needed. |
| Windscribe | `Windscribe/ctrld` | Go 1.23.0; toolchain 1.23.7 | MIT | A standalone DNS forwarding proxy with listeners, upstream policies, router integrations, discovery and metrics. Relevant as a DNS-management reference, but not a drop-in dependency. |
| AdGuard | `AdguardTeam/dnsproxy` | Go 1.27.5 | Apache-2.0 | DNS proxy supports DoH, DoT, DNSCrypt and DoQ. Its current Go baseline is newer than this project's Go 1.23 baseline; importing it would require a deliberate toolchain and dependency upgrade. |
| NextDNS | `nextdns/nextdns` | Go 1.26.0 | MIT | A DoH client with DNS policy and network integration features. Its current Go baseline is newer than this project's. |
| IVPN | `ivpn/moddns` | Multi-component hosted DNS service | GPL-3.0 | Includes encrypted DNS, filtering, profiles, account functionality and logs. Its README states self-hosting is not supported. It is not a drop-in library; GPL-3.0 obligations require review before any source reuse. |
| Pi-hole | `pi-hole/FTL` | C17; CMake build | EUPL-1.2 | DNS filtering/statistics engine built around dnsmasq. Different language/build architecture and reciprocal licensing; it is not a Go dependency. |
| Home Assistant | `home-assistant/core` | Python; current project metadata requires Python 3.14.2 or later | Apache-2.0 | Home-automation platform, not a VPN engine or Go DNS library. Treat as a separate optional integration target rather than merging its application into this Go repository. |

IVPN's `desktop-app` repository appeared in the organisation listing, but its source files and licence were not reviewed in this pass. No technical or licensing conclusion is made about it.

## Integration decision

The coherent source dependency already present is Mullvad's WireGuard implementation. The other selected repositories are standalone DNS applications, hosted services, a C engine or a Python home-automation platform. Copying entire repositories into this VPN codebase would create unrelated applications and incompatible build systems, not a functioning integrated VPN.

Potential future integration work should target explicit interfaces: DNS upstream selection and policy, operating-system DNS/route lifecycle, and service-management adapters. Any selected code component needs a pinned upstream revision, a complete licence/notice review, a defined integration boundary and tests before it is merged.

## Actions completed in this review

- Retrieved repository metadata and default-branch information for the target.
- Retrieved page 1 and page 2 of GitHub repository search results for each of the seven named organisations.
- Retrieved selected README, module/build metadata and licence files for one technically relevant repository from each organisation.
- Inspected the target's Go module, CLI, WireGuard engine, DoH resolver and configuration parser.
- Recorded the compatibility findings in this file.

## Actions not completed

- No full clone, pull, mirror or export of the 498 upstream repositories was performed.
- No full source mirror of any selected upstream repository was created.
- No source files from AdGuard, Home Assistant, IVPN, NextDNS, Pi-hole or Windscribe were imported.
- No new upstream dependency was added.
- No VPN/DNS integration code was merged.
- No local Go build or test run was performed through this GitHub connector.
- No project-wide licence was added.
