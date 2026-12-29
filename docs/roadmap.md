# Roadmap

What is planned for these images. A new release follows a new OpenWrt version
that is worth moving to, for example one with a security fix or a fix that
matters on these two routers. The items below wait for such a version: none of
them is a reason for a release on its own, and there are no dates.

Last updated: 2026-12-29.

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

**Tested from 2026-12-26 to 2026-12-29: patch 0002 stays.** Eduard Hart's
patch selects smaller rings when Linux reports less than 256 MiB of RAM, which
includes both of these 256 MB routers. It ran on both, on v25.12.7-1, together
with Mark Ruvald Pedersen's per-ring page fragment caches and in place of patch
0002. A local variant with 2048 RX refill entries, instead of the 1024 in
Hart's patch, ran on both as well.

- **Memory in normal use** (the 2048-entry variant, one `MemAvailable` sample
  per minute, comparable uptime windows, different clients connected):

  | | Patch 0002, median / lowest | 2048-entry variant, median / lowest |
  |---|---|---|
  | AX3000, approximately hours 1 to 65 | 42.0 / 32.2 MiB | 51.1 / 42.8 MiB |
  | AX1800, approximately hours 49 to 65 | 66.4 / 60.2 MiB | 75.2 / 64.6 MiB |

  No out-of-memory event was seen with either driver.
- **Throughput on the AX1800** (iperf3 server on the router, one Wi-Fi 5 test
  client, other clients sometimes connected, three runs per driver variant):
  with 8 streams, the median from router to client was 676 Mbit/s with patch
  0002 and 567 to 606 Mbit/s with the test variants.
  - The client's receive link rate was lower in 11 of the 12 test runs, and
    patch 0002 was measured last. Dividing the throughput by a single link rate
    sample per run reduces the gap between medians to roughly 1 to 7%. This
    does not establish the cause.
  - An earlier test with a different laptop gave similar medians: 686 Mbit/s
    with patch 0002 and 683 Mbit/s with the 2048-entry variant.
- **1024 or 2048 entries:** similar 8-stream throughput in each direction
  tested separately. Results differed with simultaneous upload and download.
- **Why patch 0002 stays:** roughly 9 MiB more median available memory does not
  justify a possible loss of throughput, and no out-of-memory event was seen
  with the current images.
- **What would reopen it:** a report that shows one of these routers running
  out of memory, or a fix merged in the kernel or in OpenWrt. The next test
  should forward traffic to a wired server instead of running iperf3 on the
  router.
- **Two small ath11k fixes for the next release:** they correct the cleanup
  after allocation or setup failures. The AX1800 booted and worked with both on
  top of the 2048-entry variant, without exercising those error paths. Testing
  them with patch 0002 is still pending.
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
