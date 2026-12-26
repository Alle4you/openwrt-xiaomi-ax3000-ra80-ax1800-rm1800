# Roadmap

What is planned for these images. A new release follows a new OpenWrt version
that is worth moving to, for example one with a security fix or a fix that
matters on these two routers. The items below wait for such a version: none of
them is a reason for a release on its own, and there are no dates.

Last updated: 2026-12-26.

## Next release

### AX3000: WAN LED and WAN port

- **LED.** The images do not configure the network LED. The plan is to light
  the blue one when the WAN port has a link and blink it with traffic. The
  change is three lines in `01_leds`, by Viktor Sych
  ([commit](https://github.com/skcc321/openwrt/commit/c0acab6899593e244fab77b961716fe5f8aafa84),
  from [issue 5](https://github.com/Alle4you/openwrt-xiaomi-ax3000-ra80-ax1800-rm1800/issues/5)).
  - To test first: a cable in the WAN port, starting from a fresh
    configuration. Its author tested it on OpenWrt's main branch, without a WAN
    cable.
  - An upgrade that keeps the settings does not add the LED, so the release
    notes need the `uci` commands for it.
  - The LED stays off when the uplink is on a LAN port, as on many access
    points.
- **Port.** The WAN port links at 1 Gb/s, but only access point mode has been
  used here. To test: the WAN port as the uplink in routing mode, the memory in
  use with the default services, and the physical order of the ports.

### Both routers: memory used by the Wi-Fi driver

[Patch 0002](../patches/0002-mac80211-ath11k-add-low-memory-RX-profile-for-FW-mem.patch)
keeps ath11k within 256 MB of RAM. It works and stays until something else is
shown to be better on these routers.

Other people have sent patches for the same two problems to the Linux wireless
list. On 2026-12-26 none of them was in the kernel or in OpenWrt:

| Problem | Patch |
|---|---|
| Rings sized for 1 GB boards | [Eduard Hart](https://patchwork.kernel.org/project/linux-wireless/patch/20260930165052.4998-1-eduard.hart@etik.com/), for systems with less than 256 MiB; [Sahil Bakshi](https://patchwork.kernel.org/project/linux-wireless/patch/20261223172453.1577-1-sahilbakshi2001@gmail.com/), up to 512 MiB |
| Long-lived RX buffers that pin whole pages | [Mark Ruvald Pedersen](https://patchwork.kernel.org/project/linux-wireless/patch/20261213141410.5376-1-sahilbakshi2001@gmail.com/), resent by Sahil Bakshi |

The ring patches choose the sizes from the amount of RAM instead of a device
tree property, and they also shrink the TX completion rings, which patch 0002
leaves at full size.

- **Plan:** test one ring patch together with the page patch, in place of patch
  0002, on one router first and then on the other. The tests can start before
  the next release.
- **Compare:** `MemAvailable` when idle and under load, throughput in both
  directions, and several days of normal use.
- **Replace patch 0002 only if** more memory stays free and nothing gets worse.
  If the kernel or OpenWrt has merged a fix by then, use that one.
- **Separately, on the AX3000:** try `vm.min_free_kbytes=8192`. The reporter of
  issue 5 measured about 15 MB more `MemAvailable` with it on OpenWrt's main
  branch. This makes the kernel's reserve smaller; the driver uses as much
  memory as before.

## Open reports

- **AX1800, random reboots**
  ([issue 6](https://github.com/Alle4you/openwrt-xiaomi-ax3000-ra80-ax1800-rm1800/issues/6)):
  reported on v25.12.4-1. Next step: see whether they continue on v25.12.7-1.

## Longer term: official OpenWrt

Support for the RA80 in OpenWrt itself is being prepared in
[issue 5](https://github.com/Alle4you/openwrt-xiaomi-ax3000-ra80-ax1800-rm1800/issues/5),
based on this port. Nothing has been submitted yet. Wi-Fi would probably start
disabled, as on the [TP-Link RE700X](https://github.com/openwrt/openwrt/pull/23982),
which also has 256 MB, until the kernel has a fix for the memory use of ath11k.
Until Wi-Fi works there, the images of this repository remain the ones to use.
