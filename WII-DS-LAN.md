# Experimental Wii–DS bridge for Android frontends

This ports the native Wii–DS radio bridge from ATEMVEGETA/melonDS beta.4,
including its Wi-Fi and NDS hooks, to the Android core. The bridge sources
retain their original copyright and licensing notices.

Frontends opt in per emulator instance with
`WiiDSBridge::ConfigureLAN(instance, enabled, diagnostics, peerIPv4)` and
call `Release(instance)` on destruction. The address is Dolphin's numeric
IPv4 address. Invalid or missing addresses while enabled fail closed.
The frontend must route its multiplayer platform calls to the bridge when
enabled and provide monotonic microsecond and millisecond clocks.

When enabled, the bridge receives UDP discovery on ports 7065–7080 and
restricts incoming packets to the configured Dolphin address and selected
source port. The companion Dolphin requires LAN support, such as
https://github.com/ATEMVEGETA/Dolphin/pull/1.

Normal multiplayer remains the frontend's backend when disabled. Frontends
should disable rewind during bridge operation. Settings apply when the
instance is created; do not mix normal multiplayer rooms with this mode.
Only use trusted local networks and copied game saves while testing.

WatermelonDS frontend settings/JNI/platform integration is submitted separately.
