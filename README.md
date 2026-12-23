# openwrt-sendspin

An OpenWrt package feed for [`sendspin-cli`](https://github.com/Sendspin/sendspin-cpp-cli),
the headless player for [Sendspin](https://github.com/Sendspin/spec), the
synchronized multi-room audio protocol from the Open Home Foundation used by
Music Assistant.

The goal is to turn a router with a USB DAC into a Sendspin player. The
package is submitted to openwrt/packages as
[openwrt/packages#30577](https://github.com/openwrt/packages/pull/30577); this
feed is where it is developed and tested until it lands there.

> **Status: experimental.** The package runs on one router, a D-Link
> DIR-3040, playing from Music Assistant, including in multi-room groups.
> It has not been tried on other hardware yet.

## Status

| | |
|---|---|
| `sound/sendspin-cli` package (1.0.1) | written |
| Build with the OpenWrt SDK | verified for `ramips/mt7621` on 25.12.5; other targets through CI |
| Install and service on a router | verified on the DIR-3040 |
| Playback from Music Assistant, multi-room | verified on the DIR-3040 |
| Upgrade from 0.3.0, configuration carried over | verified on the DIR-3040 |
| Pairing with Music Assistant 2.10.8, by code | verified on the DIR-3040; kept across a service restart and a router reboot |
| Rediscovery after a service restart | verified |
| Rediscovery after a router reboot | works through a workaround for umdns, but not every time — see [known limitations](#known-limitations) |
| USB DAC unplugged and plugged back during playback | verified on 0.3.0, twice in one track, with no workaround |
| Line-in or microphone streamed to the server (`input`) | written, not yet tried: neither DAC under test captures |
| Big-endian targets (e.g. ath79) | not offered: the audio is correct, but noise-c's encryption is wrong there, reproduced — see [known limitations](#known-limitations) |

## Hardware under test

- **D-Link DIR-3040 A1** — `ramips/mt7621`, MediaTek MT7621AT (MIPS 1004Kc,
  2 cores / 4 threads, 880 MHz, no FPU), 256 MB RAM, OpenWrt 25.12.6.
- **USB audio adapter** — generic "Yichip USB-Audio" (`12d1:3a06`), USB full
  speed, UAC1. It plays **16-bit / 48 kHz stereo only**, so that is the format
  this setup targets.

Measured on this setup while playing from Music Assistant:

| | |
|---|---|
| Format negotiated | FLAC, 48 kHz, 16-bit, stereo — no resampling on the router |
| CPU | 6.3 % of one of the four threads, decoding and software volume included |
| Memory | 5 MiB resident |
| Underruns | none over 49 hours of continuous playback |
| Package | 443 KiB, 1000 KiB installed (1.0.1); 1.45 MiB of flash with `libopus`, `libstdcpp6` and `umdns`, measured on 0.3.0, whose package was 246 KiB |

Reports from other hardware are welcome; please include the output of
`cat /proc/asound/card*/stream*`.

## Building

### With the SDK container, as CI does

This uses [openwrt/gh-action-sdk](https://github.com/openwrt/gh-action-sdk)
and the official SDK images, with Podman. From a directory holding a clone of
this repository:

```sh
git clone https://github.com/openwrt/gh-action-sdk.git
podman build --build-arg ARCH=ramips-mt7621-25.12.6 -t openwrt-sdk-mt7621 gh-action-sdk
mkdir -p out
podman run --rm --userns=keep-id \
  -e PACKAGES=sendspin-cli -e FEEDNAME=sendspin \
  -v "$PWD/openwrt-sendspin:/feed:Z" -v "$PWD/out:/artifacts:Z" \
  openwrt-sdk-mt7621
```

The package lands in `out/bin/packages/mipsel_24kc/sendspin/`. Other targets
use the matching image tag, e.g. `ath79-generic-25.12.6`,
`mediatek-filogic-25.12.6` or `x86-64-25.12.6`.

### In an existing SDK or buildroot

Add the feed to `feeds.conf`:

```
src-git sendspin https://github.com/mguaylam/openwrt-sendspin.git
```

then:

```sh
./scripts/feeds update sendspin
./scripts/feeds install -p sendspin sendspin-cli
make package/sendspin-cli/compile
```

## Configuration

The player is configured in `/etc/config/sendspin-cli` and disabled until
`enabled` is set. The defaults target the first sound card (`hw:0,0`) and
offer every format it accepts; `sendspin-cli -l` lists the devices and their
formats.

```sh
uci set sendspin-cli.main.enabled='1'
uci commit sendspin-cli
service sendspin-cli start
```

A Sendspin server then finds the player over mDNS. Setting `server` makes the
player connect out to that server instead. The running player can be driven
locally:

```sh
sendspin-cli status --control-socket /var/run/sendspin-cli/main.sock
```

### Pairing

Every connection is encrypted, and a server must pair with the player before
it can play. That needs Music Assistant 2.10.7 or newer. Pairing is done once
per server: the player remembers it in its state directory.

```sh
service sendspin-cli pair
```

prints, for each running player, the pairing token and the state of any
pairing attempt:

```
main:
  name: Salle à manger
  server: not connected
  trust: not connected
  pairing: none
  token: SP:0TNMH6…
```

Paste the token into the server, or ask the server to pair with a code: the
6-digit code then appears on a `pairing code:` line, and in the log, while the
attempt runs. `service sendspin-cli pair confirm` and `pair cancel` answer an
attempt waiting on the player, after a server tried a static code. The LuCI
app offers the same from *Services → Sendspin*. Treat the token like a
password: whoever holds it can pair a server.

Setting `allow_unpaired` lets any server play without pairing. Connections
are encrypted either way.

### Line-in and microphone

Setting `input` makes the player a Sendspin source as well: it captures from
a sound card and streams that audio to the server, for a turntable on a
line-in or a microphone in a room. Music Assistant shows it as a Live Input
through its
[Sendspin Source](https://www.music-assistant.io/plugins/sendspin-source/)
plugin, which only takes paired players: `allow_unpaired` does not open the
input to an unpaired server.

```sh
uci set sendspin-cli.main.input='hw:1,0'
uci commit sendspin-cli
service sendspin-cli restart
```

`sendspin-cli -l` lists the capture devices under the outputs; a card has one
when `/proc/asound/card*/` holds a `pcm*c` directory. `tone` streams a 440 Hz
test tone instead, which checks the path to the server without a sound card.

- Nothing is captured until the server starts the input, and the device is
  released when it stops it. The server starts it by hand: the player does
  not report whether a signal is present, so a server cannot start it when a
  record begins.
- The capture runs at 48 kHz, 16-bit, stereo if the card takes it, otherwise
  the nearest it does take, and is sent as PCM: about 1.5 Mbit/s, with
  nothing to encode on the router.
- The player refuses to start on an input it cannot open, which would take
  playback down with it. So when the card an ALSA input names, such as
  `default`, `hw:1,0` or `plughw:CARD=Device,DEV=0`, has no capture device at
  startup, the init script starts the player without its input and logs it.
  `/etc/hotplug.d/sound/50-sendspin-cli` restarts the player once the device
  appears, which ends any stream playing at the time. A card unplugged and
  plugged back while the player runs is reopened by the player itself.

### Routers with more than one network

umdns only announces the player on the networks listed in
`/etc/config/umdns`, which is `lan` by default. Point it at the network the
Sendspin server reaches the router through, and make sure that network's
firewall zone accepts TCP port 8928 (the `port` option) and UDP port 5353:

```sh
uci set umdns.@umdns[0].network='<network>'
uci commit umdns
service umdns reload
```

## Design notes

- **No network at build time, no patches.** `sendspin-cli` pulls its
  dependencies with CMake `FetchContent`. The package downloads them as pinned,
  hashed source archives instead —
  [sendspin-cpp](https://github.com/Sendspin/sendspin-cpp),
  [ArduinoJson](https://github.com/bblanchon/ArduinoJson),
  [IXWebSocket](https://github.com/machinezone/IXWebSocket) and
  [micro-flac](https://github.com/esphome-libs/micro-flac) — and hands them to
  CMake with `FETCHCONTENT_SOURCE_DIR_*` and `FETCHCONTENT_FULLY_DISCONNECTED`.
- **Feed libraries where they exist.** `alsa-lib` and `libopus` come from the
  OpenWrt feeds. A small CMake shim stands in for micro-opus, the bundled copy
  of Opus upstream would otherwise build.
- **mDNS through umdns.** The player is built without mDNS; its procd service
  announces `_sendspin._tcp` through umdns instead, which avoids Avahi and D-Bus.
- **Unprivileged.** The service runs as the `sendspin` user in the `audio`
  group. Its state (identity, pairings, volume, output delay) is kept in
  `/etc/sendspin-cli`, and through a sysupgrade, since losing the identity
  would make every server pair again. The file is only rewritten when one of
  them changes.
- **No MIPS16.** Audio decoding runs on the CPU in real time, so the package is
  built without MIPS16, like mpd and pulseaudio.

## Known limitations

- **Big-endian targets** (e.g. `ath79`, `mips_24kc`): **the package is not
  offered there.** It carries `@!BIG_ENDIAN`, so it is not selectable on those
  targets. The audio is now correct there; the encryption is not.

  sendspin-cli 0.4.0 was built for `mips_24kc` and run under
  `qemu-mips-static`, against a test server on aiosendspin 10.2.1, the version
  Music Assistant ships, with the x86_64 package as the control. The Noise
  handshake fails (`auth error in msg1 static DH`): noise-c's reference
  backend, which sendspin-cpp builds, computes X25519 and ChaCha20 in host
  byte order. Its X25519 fails the RFC 7748 vectors on big-endian, and its
  ChaCha20-Poly1305 differs from an independent implementation. Three defects:

  | Where | What |
  |---|---|
  | noise-c `src/crypto/x25519/x25519.c` | `#if BYTE_ORDER == LITTLE_ENDIAN` without `<endian.h>`: both macros read as 0, so the little-endian path is built everywhere |
  | noise-c `src/crypto/x25519/x25519.c` | `x25519_core()` assigns `x1 = x1` where it means `x1 = x1i`, dropping the byte-swapped input |
  | noise-c `src/crypto/chacha/chacha.c` | `chacha_keysetup()` copies the "expand 32-byte k" constant into 32-bit words with `memcpy` |

  With the three corrected in a local test build (never in the package), the
  handshake completes and the audio checks out on big-endian:

  | Byte-order defect in the audio | Upstream | Checked on MIPS big-endian with 0.4.0 |
  |---|---|---|
  | `apply_volume()`, software volume | [sendspin-cpp-cli#70](https://github.com/Sendspin/sendspin-cpp-cli/issues/70), fixed in 0.4.0 | 16, 24 and 32-bit output identical byte for byte to MIPS little-endian |
  | `write_samples()`, FLAC sample packing | [micro-flac#36](https://github.com/esphome-libs/micro-flac/issues/36), fixed in v0.3.0 | FLAC 16 and 24-bit decode a test tone exactly as x86_64 does |
  | `opus_decode()`, Opus output buffer | [sendspin-cpp#132](https://github.com/Sendspin/sendspin-cpp/issues/132), fixed in v0.9.4 | Opus decodes the test tone as x86_64 does |

  noise-c 0.1.32, released on 2026-12-21, carries the fix
  ([noise-c#49](https://github.com/esphome-libs/noise-c/pull/49)), and
  sendspin-cpp has moved to it since v0.10.0, but not in a release yet. The
  guard comes off once a sendspin-cli release pins it and the checks above
  pass on it. Little-endian targets are not affected. Tracked in
  [#2](https://github.com/mguaylam/openwrt-sendspin/issues/2).
- **First connection after a new identity.** After an upgrade from 0.3.0, or
  once the state file is deleted, the player starts with a new identity.
  Music Assistant keeps dialling the player it knew, whose key no longer
  matches, and does not notice the new one until the mDNS announcement is
  withdrawn and made again. Observed on both DIR-3040s: restarting Music
  Assistant, or stopping the player for 15 seconds and starting it again
  (`service sendspin-cli stop; sleep 15; service sendspin-cli start`), lets it
  connect. It then pairs as a new player; the old entry can be removed from
  Music Assistant. Later restarts reconnect on their own.
- **umdns workaround.** The umdns shipped in OpenWrt 25.12 does not announce
  service instances when a network comes up, and on networks with an mDNS
  reflector it takes its own reflected probe for a name conflict and stops
  announcing. Left alone, the player is not rediscovered after a reboot. The
  package works around it with `/etc/hotplug.d/iface/50-sendspin-cli`, which
  restarts the player when a network umdns announces on comes up or changes
  address; a renewed DHCP lease with the same address does not restart it.

  The workaround is a race, and it can lose. On 2026-09-16, on a second
  DIR-3040 installed from scratch, the hotplug script ran as intended at boot
  (`Restarting to announce on ido after ifup`, three seconds after the DHCP
  lease) and the announcement reached another host's umdns cache, yet the
  server did not discover the player for the 23 minutes it was left alone.
  Restarting the player by hand and reloading umdns fixed it in five seconds.
  So expect this to need a hand now and then until the fixes land upstream;
  how often is not yet measured.

  Fixes are proposed upstream in
  [openwrt/mdnsd#36](https://github.com/openwrt/mdnsd/pull/36); details in
  [#5](https://github.com/mguaylam/openwrt-sendspin/issues/5).
- **Client-initiated discovery**: with mDNS handled by umdns, `server` must be
  an address; `mdns:` server discovery is not available.

## Roadmap

[ROADMAP.md](ROADMAP.md) tracks how far this package reaches across OpenWrt's
targets, what stops it reaching further, and which upstream change lifts each
limit. The list below is the tactical work; that page is the coverage story.

## TODO

- [ ] Remove the umdns workaround (`files/sendspin-cli.hotplug`) once
  [openwrt/mdnsd#36](https://github.com/openwrt/mdnsd/pull/36) ships in an
  OpenWrt release, and retest rediscovery after a reboot without it.
- [ ] Follow up on openwrt/mdnsd#36 if it has had no review by 2026-09-28,
  on the pull request or on the openwrt-devel mailing list.
- [ ] Measure how often rediscovery after a reboot actually fails, over a run
  of consecutive reboots, rather than from the single failure recorded above.
- [ ] Depending on that rate, consider making the umdns workaround check its
  own work: after restarting the player, verify a little later that a server
  has connected and try again if none has. That would also recover a player
  procd has given up respawning, which is the state a player left without a
  sound card ends up in.
- [ ] Test cutting the WDS link of the announced network during playback.
- [ ] Test playback under heavy WiFi load through the router, e.g. `iperf3`,
  watching CPU, underruns and sync.
- [ ] Log at the right syslog level: sendspin-cli only writes to stderr, which
  procd logs as `daemon.err` whatever the message's level.
- [ ] Drop `@!BIG_ENDIAN` and restore the ath79 runtime test
  ([#2](https://github.com/mguaylam/openwrt-sendspin/issues/2)) once noise-c's
  X25519 and ChaCha20 are fixed for big-endian and sendspin-cpp picks the fix
  up. The audio already checks out there.

## Continuous integration

Every pull request, and every push to `main`, builds the feed with
gh-action-sdk against OpenWrt 25.12.6 and the snapshot SDK:

| Target | Package arch | Why |
|---|---|---|
| `ramips/mt7621` | `mipsel_24kc` | little-endian, soft-float; the hardware under test |
| `ath79/generic` | `mips_24kc` | big-endian: checks the package stays excluded there |
| `mediatek/filogic` | `aarch64_cortex-a53` | 64-bit ARM |
| `x86/64` | `x86_64` | 64-bit x86 |

On `x86/64`, it then installs the package in an `openwrt/rootfs` image and
runs the scripts openwrt/packages uses on its pull requests: the generic
checks (version, stripping, linked libraries), then `sound/sendspin-cli/test.sh`,
which starts the player on the null output and waits for it to listen. The
other architectures have no runtime test: `ath79` because the package is not
built there, the rest because openwrt/packages does not test them either.

A weekly workflow opens an issue when sendspin-cli publishes a newer release,
with the dependency versions it pins.

## License

The packaging in this repository (Makefiles, init scripts, configuration) is
licensed under GPL-2.0-only, like openwrt/packages — see [LICENSE](LICENSE).

The packaged software keeps its own licenses: `sendspin-cli`, `sendspin-cpp`
and `micro-flac` are Apache-2.0, ArduinoJson is MIT, IXWebSocket and Opus are
BSD-3-Clause.
