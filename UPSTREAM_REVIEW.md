# Upstream review and integration map

Review date: 2026-12-30

This document records the selected repositories reviewed for Vanilla Pecan Napoleon. It is an integration plan, not a claim that the repositories have been copied, vendored, mirrored or merged. Repository ownership, licence text, default branches and module requirements can change; recheck them at the commit selected for any future import.

## Existing dependency

| Upstream | Role | Current relationship |
|---|---|---|
| [mullvad/wireguard-go](https://github.com/mullvad/wireguard-go) | WireGuard Go implementation | Already used through the `golang.zx2c4.com/wireguard` module replacement in `go.mod`. Keep the existing dependency pinned until an explicit upgrade is tested. |

## Reviewed repositories

| Repository | Potential role | Findings and integration decision |
|---|---|---|
| [AdguardTeam/dnsproxy](https://github.com/AdguardTeam/dnsproxy) | DNS proxying, upstream selection and DNS transport | Go project; current `go.mod` declares Go 1.27.5 and the repository licence is Apache-2.0. Not compatible with this repository's Go 1.23 baseline without a deliberate toolchain upgrade or selection of an older compatible release. Do not copy the current tree into this repository. |
| [AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome) | DNS filtering and management service | Separate Go application with its own service, configuration and deployment model. Review a pinned release and its licence/dependency notices before considering a service adapter or a separate deployable component. |
| [home-assistant/core](https://github.com/home-assistant/core) | Device and home-automation integrations | Python application, not a Go VPN library. If Sweet Shop: Internet Café later needs device/energy automation, integrate at a service/API boundary or maintain a separate component. Do not merge its application source into this Go module. |
| [ivpn/desktop-app-daemon](https://github.com/ivpn/desktop-app-daemon) | VPN daemon architecture and platform integration reference | Repository is archived. Treat it as reference material only unless a specific component is independently reviewed for maintenance, compatibility and licence obligations. |
| [nextdns/nextdns](https://github.com/nextdns/nextdns) | DNS policy, resolver and endpoint client | Go project; current `go.mod` declares Go 1.26.0 and the licence is MIT. The current branch is above the Go 1.23 baseline. Evaluate a compatible tagged release or use protocol/API interoperability rather than copying current source. |
| [pi-hole/FTL](https://github.com/pi-hole/FTL) | DNS filtering, caching and telemetry service | C implementation under EUPL-1.2. This is a separately deployable DNS service, not a Go package. Any distribution or derivative integration requires EUPL compliance review. Prefer an API/service boundary unless a deliberate EUPL component is desired. |
| [Windscribe/wstunnel](https://github.com/Windscribe/wstunnel) | WebSocket-based tunnelling transport | Go project; current `go.mod` declares Go 1.24 and the licence is GPL-3.0. Above the current Go 1.23 baseline and carries strong copyleft obligations. Do not import its source without a compatibility and distribution-licence decision. |
| [Windscribe/ctrld](https://github.com/Windscribe/ctrld) | DNS proxy and resolver control | Go project; current `go.mod` declares Go 1.23.0 and its licence is MIT. Its module path is `github.com/Control-D-Inc/ctrld`, so confirm provenance and the exact release before treating the Windscribe repository as the canonical source. It is a candidate for a separately evaluated DNS integration, not yet an added dependency. |

## Integration boundaries

1. Keep the WireGuard tunnel engine in this repository as the VPN transport core.
2. Define a DNS provider interface around the existing DoH resolver before selecting an upstream DNS implementation.
3. Evaluate DNS filtering/proxy services as independent components where their runtime and licensing make in-process reuse inappropriate.
4. Keep operating-system TUN creation, address assignment, route management, DNS installation and service lifecycle behind platform-specific adapters.
5. Treat Home Assistant as an optional external automation integration, not a VPN dependency.
6. Do not combine entire repositories merely because they are listed as upstreams. Select specific source files, modules or services only after API, dependency, licence and security review.
7. Pin every imported module or submodule to an immutable version/commit and retain its upstream copyright and licence notices.
8. Before distribution, add a project licence and a generated, reviewed third-party notices inventory.

## Work still required

- Select immutable upstream commits/tags for every component that passes review.
- Decide whether DNS functionality should be in-process, a separately deployed service or both.
- Upgrade the Go toolchain only after compatibility and platform CI testing.
- Implement DNS provider interfaces, policy integration, platform route/DNS management and full VPN lifecycle.
- Add platform CI and run `go test ./...` and `go build ./cmd/vpnctl` on the branch.
- Complete the software bill of materials and licence review before distributing builds.

No upstream source from the reviewed repositories other than the already declared WireGuard module was copied by this review branch. No upstream repository was rewritten, pushed to, or altered.
