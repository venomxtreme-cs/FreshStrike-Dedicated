# FreshStrike Dedicated Server

Dedicated Counter-Strike 1.6 server for **FreshStrike 1.6**, built on Xash3D FWGS
and answering the **FreshStrike protocol (250)**. Servers started with the
included scripts announce themselves to the FreshStrike master over HTTPS and
appear in the **FreshStrike** tab of *Find Servers* inside the app.

This repository hosts the ready-to-run **32-bit** dedicated server packages for
Windows and Linux. Download them from the [Releases](../../releases) page.

| Platform | Package | Architecture |
|---|---|---|
| Windows | `FreshStrike-Dedicated-win32.zip` | PE i386 (runs on 32-bit and 64-bit Windows) |
| Linux | `FreshStrike-Dedicated-linux-i386.tar.gz` / `.zip` | ELF32, Intel 80386 |

> **Status: pre-release.** The dedicated server is functional and used for
> testing; packaging, branding and behaviour may still change.

## What is inside

```
freshstrike(.exe)          dedicated engine, branded, protocol 250
filesystem_stdio(.dll/.so) engine file system
libc++.dll libunwind.dll   C++/unwind runtimes (Windows only)
libwinpthread-1.dll        pthread runtime (Windows only)
cstrike/dlls/mp.dll        CS 1.6 game library (Windows)
cstrike/dlls/cs.so         CS 1.6 game library (Linux)
cstrike/liblist.gam        game definition
cstrike/delta.lst          network delta definitions
cstrike/cacert.pem         CA bundle for the HTTPS master
valve/liblist.gam          Half-Life fallback definition
start-server.bat / .sh     launcher (map, maxplayers, port, public address)
check-server.ps1 / .sh     quick protocol check
README.txt                 full per-platform instructions
freshstrike.png / .ico     branding
```

The packages contain **no maps, models, sounds, WADs or sprays** — extract the
server files into an existing Counter-Strike 1.6 server folder that already has
populated `cstrike/` and `valve/` directories.

## Quick start

### Windows

1. Extract the ZIP into your CS 1.6 server folder so `freshstrike.exe` sits next
   to `cstrike\` and `valve\`. Overwrite when asked.
2. Run:

```bat
start-server.bat de_dust2 16 27015
```

Optional fourth argument advertises a tunnel address (see below):

```bat
start-server.bat de_dust2 16 27015 myname.gl.ply.gg:25565
```

### Linux (32-bit)

Requires **glibc 2.34+** (Ubuntu 22.04+, Debian 12+). On a 64-bit host install
`libc6:i386` and `libstdc++6:i386` first.

```sh
tar -xzf FreshStrike-Dedicated-linux-i386.tar.gz
cd freshstrike-dedicated-linux-i386
chmod +x freshstrike start-server.sh
./start-server.sh de_dust2 16 27015
```

Tunnel address:

```sh
./start-server.sh de_dust2 16 27015 myname.gl.ply.gg:25565
```

Check that a local query answers with protocol 250:

```sh
./check-server.sh            # Linux
powershell -File check-server.ps1   # Windows
```

## Master registration

The engine posts a heartbeat to the FreshStrike master over HTTPS as soon as a
map is loaded, then every 60 seconds. The master lists the server for 180
seconds, so three missed heartbeats drop it from the list. No account, token or
plugin is needed.

```
POST https://bubbly-renewal-production-6e9672b4.up.railway.app/v1/heartbeat
```

The start scripts set `public 1` and `fs_register 1`. Players open
*Find Servers* → **FreshStrike** and connect directly over UDP; the master only
hands out the address.

### No port forwarding (tunnel / VPN)

Pass the public endpoint as the fourth argument; it is sent to the master as
`fs_public_addr` and resolved to `ip:port`:

```bat
start-server.bat de_dust2 16 27015 myname.gl.ply.gg:25565
```

- **playit.gg** — free custom UDP tunnel to `127.0.0.1:27015`, works on mobile data.
- **Tailscale / ZeroTier** — private mesh; every player must join the network.
- **portmap.io** — free plan includes one UDP rule.

`ngrok`, Cloudflare Tunnel and localtunnel carry HTTP/TCP only, not UDP.

## Protocol and compatibility

- Server queries answer **250 (FreshStrike)** — neither Xash3D 49 nor
  GoldSource 48 — so the server only shows up in the FreshStrike tab.
- **FreshStrike app players** connect through the FreshStrike protocol.
- **Stock Xash3D 0.21 clients** can connect by IP to `<address>:27015`; the
  server marks such a player with an `[Xash3D]` prefix in the player list so
  everyone can see the client is not a FreshStrike build.
- **GoldSource CS 1.6 PC clients (protocol 48) cannot connect** to this server.
  The GoldSource handshake, netchannel and signon are different from Xash3D, so
  a GoldSource-compatible core (HLDS/ReHLDS) would be a separate server.

## Ports

| Port | Protocol | Purpose |
|---|---|---|
| 27015 | UDP | game traffic and server queries (default; change with the port argument) |
| 443 | TCP outbound | HTTPS heartbeat to the FreshStrike master |

## Licensing

The engine binaries are built from Xash3D FWGS (GPLv3) and the game library from
ReGameDLL_CS (GPLv3). Corresponding sources are published by those upstream
projects; ask in the issue tracker if you need the exact build sources.
Counter-Strike game assets are not distributed here.
