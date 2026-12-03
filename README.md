# nxnative × Nextendo Network: online play for Mario Kart World

[中文说明](README.zh-CN.md)

> This repository (the patch, its code and these notes) was generated with [Claude Code](https://claude.com/claude-code), working with the repository owner, who tested it on their device.

A patch for [nxnative](https://github.com/seedds/nxnative) that lets **Mario Kart World 1.8.0** (Switch 2, `0400C3F00006E000`) play online through [Nextendo Network](https://nextendo.network) on iOS. It does three things: the host gets real networking, the online services become available, and the iOS launcher gets a Nextendo sign-in.

At `7a2f79bc`, nxnative runs offline: nifm reports no network, sockets are process-local, and SSL and DNS are stubs. This patch adds an opt-in online mode next to that. It is off by default, and with it off the host behaves as before.

> **Upstream has since moved on.** `main` now has its own opt-in network mode (`DM_NETWORK=lan` / `online`), and several of the fixes below landed there independently. See [Relation to upstream `main`](#relation-to-upstream-main).

## Status

Tested on an iPad Pro (M1, 8 GB) with Mario Kart World 1.8.0:

- Signing in to Nextendo works, and so does matchmaking with real players.
- The NAT check, the relay, a full race, and leaving a race midway all work.
- Nextendo has few players, so matchmaking can take a while or find no one.

Untested:

- Other games.
- macOS. The host part is platform-independent, but the sign-in UI exists only in the iOS launcher.

## Contents

| File | |
|---|---|
| `patches/nextendo-online-mkw-7a2f79bc.patch` | Against nxnative `7a2f79bc`. Host networking and services, plus the iOS launcher's sign-in |

No game files, keys or tokens are included. You also need a client ID of your own (see Setup).

## Apply and build

```sh
cd nxnative
git checkout 7a2f79bc
git apply /path/to/patches/nextendo-online-mkw-7a2f79bc.patch
# then build the iOS app for 0400C3F00006E000 as usual
```

The patch adds `NextendoLogin.swift` to `dm/ios/Sources/`.

## Setup

1. **Nextendo account.** Register at Nextendo Network, verify the e-mail address and link a Discord account. The server refuses online play without both.
2. **Client ID.**
   - In Nextendo Developers, register an application as a public client (PKCE, no secret).
   - Give it the scope **`game.matchmaking`** only. Requesting more scopes than the application allows fails with a scope error.
   - The redirect is `http://127.0.0.1:47830/callback`; Nextendo accepts any loopback port.
3. **App environment.** Set two variables in the app's `Documents/env.txt`, or bake them into the build environment:
   ```
   DM_XC_NX_CLIENT=nxc_xxxxxxxxxxxx
   DM_XC_CORE_MASK=0x3f
   ```
   `DM_XC_CORE_MASK=0x3f` is **required for Mario Kart World**: without it the game crashes when it leaves an online session (see Findings).
4. **In the app.**
   - The launcher now has an **Online** section at the top. Turn on **Online play (Nextendo)** and tap **Sign in to Nextendo**.
   - Sign-in happens on Nextendo's own page, so the app never sees the password. The refresh token is kept in the Keychain; it lasts 30 days and renews with use.
   - When you tap **Play**, the app first fetches the day's game token and the network configuration.
   - Then enter online play in the game as usual.

## Environment variables

| Variable | Set by | Meaning |
|---|---|---|
| `DM_XC_ONLINE` | launcher toggle | `1` turns online mode on |
| `DM_XC_NX_CLIENT` | you | Your Nextendo Developers client ID |
| `DM_XC_NX_SCOPE` | optional | OAuth scopes, default `game.matchmaking` |
| `DM_XC_NX_PORT` | optional | Loopback port for the sign-in callback, default `47830` |
| `DM_XC_CORE_MASK` | you | Value of `GetInfo(CoreMask)`, default `7`. Mario Kart World needs `0x3f` |
| `DM_XC_NX_TOKEN`, `_PID`, `_NAME`, `_SERVER`, `_NAT`, `_CA` | launcher, at Play | nx2 game token, account, server hosts and CA PEM file from Nextendo's API |
| `DM_XC_ERRNO_OFF` | debugging | Offset of the C library's errno in the thread-local region, default `0x1d8` |

## How it works

### Launcher (`NextendoLogin.swift`)

1. OAuth 2 PKCE through `ASWebAuthenticationSession`, with a loopback listener (`NWListener`) receiving the code.
2. At Play, the app calls these endpoints in order:
   - refresh → access token
   - `POST /api/nex-token` → nx2 token, user name and PID
   - `/api/developers/network-config` → server host, NAT host, CA PEM
   - `/api/online-status`; a refusal is shown with its reason
3. The results go into the environment before the game starts.

### Host (`dm/host`), only with `DM_XC_ONLINE=1`

- **bsd service.** Real TCP and UDP sockets: connect, send, recv, sendmsg, recvmsg, poll, setsockopt, getsockopt, listen, accept and shutdown. The descriptor table marks host sockets; the process-local UDP and EventFd still work beside them.
- **DNS.** Names follow Nextendo's rules:
  - `nncs2-*.n.n.srv.nintendo.net` → NAT host
  - other `*.nintendo.net`, `.com` and `.co.jp` → server host
  - everything else → system DNS
  - `%` in a name becomes `lp1`
- **ssl.** `BuiltInManager::GetBuiltInCertificates` serves Nextendo's CA.
- **account.** The network service account is available. Its id token is a JWT whose `nnex` claim carries the nx2 token, and the nickname is the Nextendo user name.
- **nifm, nsd, time.** The network is available with the device's IP configuration, nsd resolves `lp1`, and the network clock is accurate.
- **friends.** The friend list is reported available (and empty). The game's Online Play entry waits for a ready list.

The game signs in and matchmakes over NPLN gRPC on TLS port 443, then races over Pia UDP (STUN on 3478, NAT check, relay).

## Findings

These came up while bringing the game online. Most are about the SDK or the host, not about Mario Kart World. Three of them are fixed on upstream `main` by now (see the next section).

| Symptom | Cause | Fix in the patch |
|---|---|---|
| The game closes its socket right after `connect`, error 2321-4992 | The SDK's C library (musl) keeps errno at thread-local region + `0x1d8` and compares it with **Linux** numbers (EAGAIN 11, EINPROGRESS 115). The host recorded BSD numbers and never wrote errno there | Online, errors are translated to Linux numbers and written to that errno; so is `SO_ERROR` |
| Crash when Pia resolves a name | `nn::socket::GetAddrInfo` (the C++ `AddrInfo` overload) returns musl's **Linux** field order (addr `+0x18`, canonname `+0x20`, next `+0x28`) | That API builds the list in Linux order |
| Then a crash in gRPC's resolver | The C API `nnsocketGetAddrInfo` uses the **BSD** order (canonname `+0x18`, addr `+0x20`) | The two APIs are handled separately |
| Network error after STUN, no error code | The online entry needs the friend list to be ready | Friend list availability reported as OK |
| Crash when leaving an online race | The host answers `GetInfo(CoreMask)` with `7` (3 cores), while the game's NPDM declares cores 0–5. gRPC sizes per-CPU channelz counters from `GetThreadAvailableCoreMask` and indexes them by `GetCurrentCoreNumber`, so threads on cores 3–5 wrote past the array (a call count and a timestamp), corrupting a `ChannelTrace` list | `DM_XC_CORE_MASK=0x3f`. Upstream `main` now answers `0x3f` for every Switch 2 game |

## Relation to upstream `main`

As of December 2026, `main` has opt-in host networking of its own. This patch predates it:

| This patch (on `7a2f79bc`) | On `main` |
|---|---|
| Real TCP/UDP sockets | `DM_NETWORK=lan` / `online` (#3324) |
| Linux errno at thread-local region + `0x1d8` | The game's own `__errno_location` (#3433) |
| Two `addrinfo` layouts | System DNS with a layout rule per SDK (#3504) |
| `DM_XC_CORE_MASK=0x3f` | Six application cores on Switch 2 (`f0183b60a9`) |
| nifm with the device's IP | The interface the default route leaves by (#3436) |

Third-party online services are out of scope for `main` for now. The maintainers suggest keeping Nextendo sign-in, certificates and service policy downstream (#2589, #3257, #951). So the plan for this repository is to rebase onto `DM_NETWORK=online` and keep only the Nextendo parts:

- the launcher's sign-in;
- the DNS rules;
- the CA;
- the id token;
- the friends availability.

Until then, use the patch on `7a2f79bc` as described above.

## What is generic, and what is per game

**Generic for SDK games** (should work for any NPLN title Nextendo supports):

- real sockets
- the Linux errno
- the two `addrinfo` layouts
- the DNS rules
- the CA
- nifm, nsd and the network clock
- the id token's `nnex` claim
- the launcher sign-in

**Per game**, at least as written now:

- **The id token's claims.** `aud` (the game's client, `ed9e2f05d286f7b8` for Mario Kart World) and `tv` (display version `1.8.0`) are written for this game in `hle_account.c`. They would need a per-game source, for example the profile.
- **The game's own online gates.** Mario Kart World needs the friend list ready; other games may check something else.
- **Server support.** Nextendo has to support the game and that version.

So adding another game is mostly a matter of data plus testing, not new host code, but each game does need someone to try it.

## Credits

- [Nextendo Network](https://nextendo.network) for the service and its documentation for emulators and recompilations.
- [anarqz/mkwmp](https://github.com/anarqz/mkwmp) (GPL-3.0), Mario Kart World online on PC, was the reference for Nextendo's API contract and the game's online requirements. No code was copied from it.
- [nxnative](https://github.com/seedds/nxnative) (MIT).

## License

MIT, like nxnative. See [LICENSE](LICENSE).

This project is not affiliated with Nintendo or Nextendo Network. Use your own legally dumped game.
