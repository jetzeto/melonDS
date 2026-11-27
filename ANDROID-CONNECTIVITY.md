# Optional Wii–DS LAN and PocketWalker IR backends

This ports the native Wii–DS bridge from ATEMVEGETA/melonDS beta.4 and
cartridge IR support from ATEMVEGETA/melonDS-Connectivity at
`a0ebe9d82b346ac9e8654e8f25f78bac6fedd060` to the Android core.
IR credits also belong to Ceravia/melonDS-IR and DaveuRrr/melonDS.
Existing license and copyright notices are retained.

The companion Android frontend must route the Platform multiplayer calls
through WiiDSBridge when enabled and implement the new Platform IR callbacks.
Both features default off. Frontends configure each instance before reset:

- `WiiDSBridge::ConfigureLAN(instance, enabled, diagnostics, dolphinIPv4)`;
  call `WiiDSBridge::Release(instance)` at destruction. Invalid enabled
  addresses fail closed. Numeric IPv4 only; UDP ports 7065–7080.
- `PocketWalker::Configure(instance, enabled, port)`; call
  `PocketWalker::Release(instance)` at destruction. Port 8081 is the default
  in the companion frontend. The TCP listener opens before the first guest
  IR poll and stays available across cartridge reset/state load. Reset closes
  the peer connection and clears pending bytes. This supports the PocketWalker
  emulator; physical Pokewalker hardware requires a separate IR adapter.

Rewind should be disabled while either backend is enabled. Do not mix Wii–DS
and ordinary multiplayer rooms. Settings take effect when the instance starts.
The Android cartridge SRAM pass-through and savestate byte layout are preserved;
transient IR buffers and external connections reset on state load.

The companion Dolphin needs LAN bridge support:
https://github.com/ATEMVEGETA/Dolphin/pull/1. Use a trusted local network and
copied saves for testing; the transports do not authenticate or encrypt peers.

## Validation

The corresponding ARM64 Android APK compiled and passed signing/alignment
checks. A tester reported its Wii–DS connectivity and subsequent PocketWalker
TCP-fix build working; this is separate from the agent's automated checks.
Only the ARM64 APK was built, using experimental frontend build settings.

`tests/pocketwalker-tcp.cpp` exercises the actual transport with real sockets:
connection before the first guest poll, late connection, bidirectional bytes,
reset/reconnect, disabled mode and invalid ports. The early-connect case failed
before the eager-listener fix and passed afterward on loopback and a PC LAN IP.
Build it with C++17, `-Isrc`, the ENet include/library paths, and
`src/net/{PocketWalker,IRTransport,IRSerial}.cpp`; on Windows link Winsock and
WinMM as well as ENet. Run with the local IPv4 address as its only argument.
The test does not run retail game firmware or establish every game's timing
compatibility. Wii–DS configuration/lifecycle and packet filtering have separate
local harness coverage from the experimental build.
