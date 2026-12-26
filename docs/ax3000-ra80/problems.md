# Xiaomi AX3000 (RA80): problems found during the port

Everything that went wrong or needed a workaround while porting OpenWrt
25.12.4 to the RA80, roughly in the order it came up. Problem 21 came later,
with the move to 25.12.6, and problem 22 from a report by another RA80 owner.
Roaming and usteer topics are covered in
[roaming](../roaming.md).

| # | Problem | Status |
|---|---|---|
| 1 | Serial console silent on the stock firmware | Worked around (xmir-patcher) |
| 2 | Wrong pins on the first wiring attempts | Solved, pinout documented |
| 3 | Stock SSH disappears on reboot; empty host key | Worked around (serial console) |
| 4 | NAND read with 4-bit ECC | Fixed (now by the driver, see 22) |
| 5 | "Failed to find NVMEM device" at boot | Fixed (uboot-envtools) |
| 6 | Wi-Fi firmware assert in `phyrf_bdf.c:605` | Fixed (board data byte 0x45c) |
| 7 | Writing MAC addresses into the calibration data | Fixed (extract only) |
| 8 | 5 GHz calibration entry in the wrong section | Fixed |
| 9 | First `tftpboot` fails right after stopping U-Boot | Worked around (retry) |
| 10 | Default Wi-Fi interfaces disabled in 25.12 | Expected behaviour, documented |
| 11 | Reloading ath11k does not restart the Wi-Fi firmware | Open, reboot needed |
| 12 | RAM is tight | Monitored for 5.6 days on 25.12.4, 30 to 48 MB available, no OOM |
| 13 | LuCI Status, Firewall is empty in access point mode | Expected behaviour |
| 14 | Upgrade from the initramfs could overwrite the stock slot | Avoided by design |
| 15 | Unconfirmed boots fall back to the other slot | Handled by `bootcount` |
| 16 | Clock not set in access point mode | Fixed in the release overlay |
| 17 | `scp` fails against OpenWrt | Use `scp -O` |
| 18 | PC loses its static address while the router reboots | Host configuration |
| 19 | Two units on one network with the same LAN address | Configuration |
| 20 | Harmless log messages | Not investigated |
| 21 | Wired ports dead after moving to v25.12.6 | Fixed (included in OpenWrt v25.12.7) |
| 22 | Fixed 8-bit ECC on units with an ESMT NAND | Fixed in the driver and the device tree; confirmed on such a unit by the reporter of issue 5 |

## 1. Serial console silent on the stock firmware

- **Symptom:** nothing at all on J1, in either direction, not even the U-Boot
  banner, whatever the wiring.
- **Cause:** the stock firmware and its U-Boot keep the UART off while
  `uart_en=0` in the U-Boot environment, the factory state.
- **Fix:** run xmir-patcher first; it sets `uart_en=1` (plus `boot_wait=on`
  and `bootdelay=3`), and these survive reboots. Wiring tests done before that
  prove nothing.

## 2. Wrong pins on the first wiring attempts

- **Symptom:** with `uart_en=1`, several wirings still gave 0 bytes,
  including the adapter's RX on pin 2 and the reference voltage on pin 4.
- **Cause:** a multimeter shows 1.8 V on pins 1, 2 and 4 at idle, so it cannot
  tell VCC from the data lines. The router's TX is pin 4, not pin 2. Loose
  jumper wires added noise (a loopback test on the adapter alone passed but
  was sensitive to how the wires sat).
- **Fix:** pin 1 VCC (next to C106), pin 2 RX (series R52), pin 3 GND, pin 4 TX
  (series R53). Confirmed by a clean 78 KB boot log on pin 4 and a working
  shell through pin 2. See [hardware](hardware.md#serial-console-j1).

## 3. Stock SSH disappears on reboot; empty host key

- **Symptom:** SSH opened by xmir-patcher is gone after a reboot.
  `dropbear -R` does not start either.
- **Cause:** the stock `/etc/init.d/dropbear` only starts with `ssh_en=1`
  **and** a firmware channel other than `release`; this firmware is `release`.
  The stock host key `/etc/dropbear/dropbear_rsa_host_key` is 0 bytes.
- **Fix:** from the root shell on the serial console, generate a key in
  `/tmp` and start dropbear by hand (see
  [install](install.md#3-get-ssh-back-after-a-reboot)). The stock dropbear also
  needs `-o HostKeyAlgorithms=+ssh-rsa` on current OpenSSH clients.

## 4. NAND read with 4-bit ECC

- **Symptom (first build, initramfs over TFTP):**
  - `GMAC1 ... Invalid MAC@ - using <random>` for both Ethernet MACs;
  - the ART nvmem cells returned `EBADMSG` ("Bad message");
  - `mtdsplit: error occured while reading from "rootfs"`;
  - the 2.4 GHz calibration data got an invalid MAC address;
  - the Wi-Fi firmware asserted (`phyrf_bdf.c:605`), and the 5 GHz
    calibration file `cal-ahb-b00a040.wifi.bin` was never created.
- **Cause:** OpenWrt picked 4-bit ECC, the minimum the GD5F1GQ5 requires,
  but the Xiaomi U-Boot and the stock firmware write with 8-bit ECC. On the
  QPIC controller the position of the data in a page changes with the ECC
  strength, so only the first 512 bytes came out right. 74 ECC failures were
  counted on `0:art`. Reading `/dev/mtd13` with `dd` still returned data
  despite the errors, which is why the calibration header looked plausible.
- **Why it mattered most:** an image written to the slot with 4-bit ECC
  would have been unreadable by U-Boot. Nothing was written in that boot: the
  TFTP boot does not attach UBI, and `fw_setenv` had no configuration yet.
- **Fix:** `nand-ecc-strength = <8>` and `nand-ecc-step-size = <512>` in the
  device tree. Confirmed when U-Boot booted the UBI written by sysupgrade.
  Those two lines were wrong for RA80 units with another NAND chip and were
  replaced later: see [problem 22](#22-fixed-8-bit-ecc-on-units-with-an-esmt-nand).

## 5. "Failed to find NVMEM device" at boot

- **Symptom:** that line on the console during boot of the first build.
- **Cause:** `fw_printenv` ran without a configuration for the RA80.
- **Fix:** the RA80 joins the Xiaomi AX6000 entry in `uboot-envtools`
  (`0:appsblenv`, 64 KiB, plus `bdata`).

## 6. Wi-Fi firmware assert in `phyrf_bdf.c:605`

- **Symptom:** with the ECC fixed, the Wi-Fi firmware still crashed right
  after the 2.4 GHz board data was sent:

  ```
  qcom-q6-mpd cd00000.remoteproc: fatal error received: err_smem_ver.2.1:
  phyrf_bdf.c:605 Assertion 0 failed param0 :zero,param1 :zero,param2 :zero
  ```

  followed by `start timed out` and `failed to load board data file`.
- **Cause:** the board data files come from the stock firmware, which runs
  WLAN firmware `WLAN.HK.2.5.r4-00683`. OpenWrt ships
  `WLAN.HK.2.7.0.1-01744`, which only accepts 0 in byte 0x45c (antenna chain
  axis). The stock files carry 0x03 there.
- **Fix:** clear byte 0x45c in both files and fix the checksum with
  `scripts/bd-patch.py`. The idea comes from the same failure on the Linksys
  MX2000 in the OpenWrt forum (post #255 of the IPQ5018 MX2000/MX5500
  thread). See [changes](changes.md#wi-fi-board-data-ipq-wifi).

Note that the 4-bit ECC problem (4) produced the same assert through
scrambled calibration data; both causes had to go.

## 7. Writing MAC addresses into the calibration data

- **Symptom:** the 2.4 GHz calibration data ended up with a bogus MAC address.
- **Cause:** the first build patched the radio MACs into the calibration data,
  derived from the label MAC with `macaddr_add`. With the label MAC unreadable
  (problem 4) the result was garbage. It was also unnecessary: Xiaomi already
  stores the radio MACs in the ART calibration data (5 GHz = LAN MAC + 1,
  2.4 GHz = LAN MAC + 2) with the MAC flag set.
- **Fix:** only extract the calibration data, as for the Xiaomi AX6000.

## 8. 5 GHz calibration entry in the wrong section

- **Symptom:** the 5 GHz radio could not load its calibration data:
  `qmi failed to load CAL data file:cal-ahb-b00a040.wifi.bin` and
  `failed to load board data file: -12`.
- **Cause:** in `11-ath11k-caldata` the RA80 case for offset 0x26800 was added
  to the QCN9074 section (the AX6000's PCIe radio uses the same offset)
  instead of the QCN6122 section `cal-ahb-b00a040.wifi.bin`.
- **Fix:** moved to the QCN6122 section.

## 9. First `tftpboot` fails right after stopping U-Boot

- **Symptom:** the first `tftpboot` after stopping autoboot fails at once,
  with the PC's port shown as down.
- **Cause:** the switch is still negotiating the link.
- **Fix:** wait about 4 seconds and run `tftpboot` again (up to three tries
  were needed).

## 10. Default Wi-Fi interfaces disabled in 25.12

- **Symptom:** a radio is enabled but no access point appears.
- **Cause:** in OpenWrt 25.12 the interfaces `default_radio0` and
  `default_radio1` are created with `disabled='1'`, besides the radios.
- **Fix:** enable both the radio and its interface (see
  [install](install.md#11-set-a-password-and-configure-wi-fi)).

## 11. Reloading ath11k does not restart the Wi-Fi firmware

- **Symptom:** after `rmmod` and `insmod` of ath11k, the Q6 does not come
  back: `qcom-q6-mpd cd00000.remoteproc: start timed out`,
  `failed to boot the remote processor Q6`, and the probe fails with -110 on
  both radios.
- **Cause:** not investigated. The remoteproc stops cleanly but cannot be
  started again without a reboot.
- **Status:** open. Every Wi-Fi driver test needs a reboot.

## 12. RAM is tight

The RA80 has less free memory than the Xiaomi AX1800 with the same fixes.
The AX1800's IPQ6018 has both radios in one chip (one `ath11k_base`); the
RA80 has two Wi-Fi chips, so two `ath11k_base` instances, each with its own
rings. The estimate before flashing was about 60 MB available; the
measurements came out lower. Most of that difference is a kernel setting, not
memory in use: see
[why `MemAvailable` is lower than on the AX1800](#why-memavailable-is-lower-than-on-the-ax1800).

All the figures in this section were measured on 25.12.4, except the last
subsection, [On 25.12.6](#on-25126).

| Situation | `MemAvailable` |
|---|---:|
| Initramfs, both radios up as AP, no clients (34 MB of it is the initramfs root in RAM) | 25.7 MB |
| Installed, 1.5 min after boot, Wi-Fi off | 39.4 MB |
| Installed, access point, both radios on, 1.5 min after boot | 36.5 MB |
| Access point, first hours, up to 5 clients (sampled every minute) | 30.5 to 48.9 MB, no downward trend |
| Access point in daily use, 5.6 days of samples, up to 8 clients (see the longer run below) | 30.2 to 48.3 MB |
| Xiaomi AX1800 in its first hours, for comparison | 51.9 to 81.4 MB |

Slab stayed at about 52 MB. No OOM kill, firmware crash or reboot in the
first hours. Other figures from the initramfs: about 43 MB of unreclaimable
slab and about 40 MB used outside slab, page cache and processes (DMA rings
and driver pages). The kernel has no `/proc/slabinfo`, so a finer breakdown is
still missing.

The test unit runs as a wired access point with `dnsmasq`, `odhcpd` and the
firewall disabled, which saves memory (no conntrack, no rule tables). Running
it as a router with the default services has not been measured.

### Longer run (on 25.12.4, checked on 2026-12-05)

The test unit stayed in daily use as an access point. A logger on it writes
one line of memory counters per minute to a file on flash (the logger is not
part of the release image).

- **Uptime.** One run lasted 7.4 days, from 2026-11-25 to 2026-12-02. It was
  ended by a mains power failure, not by the router. At the check, the next
  run was at 2.8 days.
- **Samples.** 8,106 samples covering 5.6 days: the last 2.7 days of the long
  run and the 2.8 days after it. `MemAvailable` stayed between 30.2 and
  48.3 MB. It was under 35 MB in 8% of the samples and between 35 and 45 MB
  in 91%.
- **No growth.** At 7.2 days of uptime the slab was 52.1 MB and the memory
  held by drivers 40 to 43 MB, with seven clients. At 2.8 days the slab was
  51.8 MB and the drivers held 38 to 40 MB, with four clients.
- **Current boot.** In 2.8 days the kernel logged nothing after the radios
  came up: no OOM kill, no firmware crash, no warning. On each radio a client
  that associated in the first minute was still associated. About 17 GB went
  through the wired port in each direction.

Not covered: the first 4.7 days of the long run had already rotated out of
the log file, and the kernel log was only read for the current boot.

### Why `MemAvailable` is lower than on the AX1800

The two routers do not use very different amounts of memory. The RA80 image
keeps OpenWrt's default `vm.min_free_kbytes=16384`; the AX1800 image sets it
to 4096 (see its
[sysctl file](../ax1800-rm1800/changes.md#sysctl-filesax1800etcsysctld90-ax1800conf)).
`MemAvailable` leaves that reserve out. With 16384 the kernel subtracts
24.6 MB (the high watermark) from the free memory, and counts the page cache
only above 20.5 MB (the low watermark).

Both units at the same moment (2026-12-05, on 25.12.4, 2.8 days of uptime,
four and three clients):

| | RA80 | AX1800 |
|---|---:|---:|
| `vm.min_free_kbytes` | 16384 | 4096 |
| `MemTotal` | 184.1 MB | 181.6 MB |
| `MemFree` | 43.2 MB | 50.9 MB |
| `MemAvailable` | 38.2 MB | 72.1 MB |
| Slab | 51.8 MB | 56.8 MB |
| Memory held by drivers (outside every counter) | 41.0 MB | 27.2 MB |

The second Wi-Fi chip costs about 14 MB of driver memory, and the free memory
differs by 7.7 MB. The setting accounts for about 29 MB of the 34 MB between
the two `MemAvailable` figures: the RA80's numbers put through the kernel's
formula with 4096 give about 67 MB. That is a calculation, not a measurement.

The reserve is not wasted. It is what the kernel keeps for allocations that
cannot wait, such as the receive buffers of the Wi-Fi and Ethernet drivers.
Lowering it on the RA80 has not been tried: the unit has not run out of
memory with the default.

### On 25.12.6

The unit ran 25.12.6 from 2026-12-05 to 2026-12-22. In its first half hour back
in service `MemAvailable` read 37,292 kB with five clients and 42,752 kB with
six, inside the range seen on 25.12.4. The per-minute log covered the last 1.7
days (2,443 samples): lowest 33,672 kB, median 43,024 kB, no OOM. The longest
run in that log is 2.0 days, ended by what looks like a power failure (the
other access point stopped in the same minute).

## 13. LuCI Status, Firewall is empty in access point mode

- **Symptom:** the Status, Firewall page in LuCI is blank.
- **Cause:** that page shows the active nftables rules, and with fw4
  disabled `nft list ruleset` is empty.
- **Status:** expected. The firewall configuration is still under Network,
  Firewall.

## 14. Upgrade from the initramfs could overwrite the stock slot

- **Risk:** the AX1800 port picks the target slot from `flag_boot_rootfs`.
  From the initramfs that flag still points at the slot the stock firmware
  runs from (slot B on the test unit), so the same logic would have written
  OpenWrt over the stock firmware.
- **Fix:** `platform.sh` always writes slot A (`rootfs`). Consequence: if the
  stock firmware runs from slot A, it is overwritten (see
  [install](install.md#where-openwrt-goes)).

## 15. Unconfirmed boots fall back to the other slot

- **Risk:** the Xiaomi U-Boot counts a boot that the system does not confirm
  as failed, and after repeated failures boots the other slot.
- **Fix:** `/etc/init.d/bootcount` confirms every boot from flash
  (`bootcount: confirmed boot from rootfs slot 0` in the log). It also
  creates `/etc/fw_env.config` if it is missing, so the confirmation cannot be
  lost on the first boot.

## 16. Clock not set in access point mode

- **Symptom:** the clock stays at the build date.
- **Cause:** with every port in the LAN bridge there is no `wan` interface,
  which is what normally triggers NTP.
- **Fix:** the release overlay restarts `sysntpd` when `lan` comes up
  (`/etc/hotplug.d/iface/30-ntp-lan`).

## 17. `scp` fails against OpenWrt

- **Cause:** current OpenSSH `scp` uses SFTP, and OpenWrt's dropbear has no
  SFTP server.
- **Fix:** `scp -O` (legacy SCP protocol).

## 18. PC loses its static address while the router reboots

- **Symptom:** after a router power cycle the router seemed unreachable for a
  long time, although it was up.
- **Cause:** on the PC, the connection profile with the static
  192.168.31.100 address was not set to reconnect automatically; when the
  link dropped, the Ethernet port came back without an address.
- **Fix:** make the PC's static profile reconnect automatically for the
  duration of the work.

## 19. Two units on one network with the same LAN address

Both release images (AX3000 and AX1800) use `192.168.31.1` on the LAN. On the
test setup the second AP was first configured with the same management
address, and the two usteer instances did not see each other. Give each unit
its own address; details in [roaming](../roaming.md).

## 20. Harmless log messages

Seen on the working system, with no visible effect. Not investigated further.

| Message | Where |
|---|---|
| `command failed: Not supported (-95)` | netifd, when Wi-Fi starts: antenna configuration, which ath11k does not implement |
| `fdt_fixup_qpic: QPIC: unable to find node '/soc/qpic-nand@79b0000'` | U-Boot, on every OpenWrt boot (TFTP and flash), not with the stock firmware |
| `adpt_mp_port_netdev_change_notify[...]:ERROR:netdev change notify with incorrect port 0` and `ssdk_dev_event[...]:ERROR:netdev change notify failed` | Kernel, on link changes |
| `ath11k c000000.wifi: qmi fail to get qcom,m3-dump-addr, ignore m3 dump mem req` | Kernel, 2.4 GHz radio (only the 5 GHz node has an M3 dump address) |
| `mtdsplit: no squashfs found in "rootfs"` | Kernel, initramfs boot while slot A still holds the stock UBI |
| `psci: [Firmware Bug]: failed to set PC mode: -1` | Kernel, early boot |

## 21. Wired ports dead after moving to v25.12.6

- **Symptom:** after a `sysupgrade` from the 25.12.4 release to a build of
  the v25.12.6 tag with patches 0001 to 0004, the unit booted, confirmed the
  boot and brought both radios up, but no frame crossed the wired ports. The
  LAN port and the switch CPU port both reported link up at 1 Gb/s, the
  transmit counter of `eth1` grew and its receive counter stayed at zero.
  Nothing in the kernel log pointed at it. An access point depends on its
  wired uplink, so Wi-Fi clients got no address and the unit could not be
  reached through the cable. The diagnosis was done on the serial console.
- **Cause:** the SoC (`dp2`, through the Uniphy) and port 6 of the QCA8337
  are joined by a fixed SGMII link. Between Linux 6.12.87 and 6.12.112 (the
  kernels of v25.12.4 and v25.12.6) the `qca8k` driver gained a force mode
  for fixed links: it now sets `QCA8K_PORT_PAD_SGMII_FORCE_MODE`. Both tags
  also carry the OpenWrt patch
  `0751-net-dsa-qca8k-always-enable-SGMII-auto-negotiation.patch`, which
  keeps SerDes auto-negotiation on. On v25.12.6 the switch ends up in force
  mode with auto-negotiation still enabled, and the link stays silent.
- **Fix:** three commits made to the `openwrt-25.12` branch after the tag. The
  release v25.12.6-1 carried them unchanged as patches 0005 to 0007 (the
  numbers used below); OpenWrt v25.12.7 includes them (see
  [changes](changes.md#switch-link-backports-v25126-1-only)).

Switch registers read over MDIO after a boot of each image:

| Image | `PORT0_PAD_CTRL` (0x004) | `PWS` (0x010) | Wired ports |
|---|---|---|---|
| v25.12.6 tag, patches 0001 to 0004 | `0x00000008` (force mode) | `0x00261320` (auto-negotiation on) | dead |
| the same plus patch 0005 | `0x00000008` | `0x002613a0` (auto-negotiation off) | dead |
| the same plus patches 0005 to 0007 | `0x00000008` | `0x002613a0` | working |

- With patch 0005 alone these two registers are already the same as in the
  working image, and the link is still dead after a boot. The rest of the
  fix is on the SoC side (patches 0006 and 0007); those two were not tried
  separately.
- On a running system with dead ports, putting the two registers by hand in
  the state with force mode off and auto-negotiation on (what the 6.12.87
  driver with patch 0751 sets up, going by its source) brought the link back
  at once, both times it was tried. The setting is lost on reboot.
- With the three patches the wired ports worked after the `sysupgrade`, after
  a `reboot` and after a power cycle. One unit was tested.
- The AX1800 has no QCA8337 and was not affected: it ran the same v25.12.6
  build with patches 0001 to 0004 without this problem.
- The upstream fix is not specific to the RA80. No other IPQ5018 board was
  tested here.

## 22. Fixed 8-bit ECC on units with an ESMT NAND

- **Report:** [issue 5](https://github.com/Alle4you/openwrt-xiaomi-ax3000-ra80-ax1800-rm1800/issues/5)
  describes an RA80 with an ESMT F50D1G41LB, which has 64 bytes of OOB, and
  4-bit ECC. The test unit of this repository has a GigaDevice chip with 128
  bytes of OOB and 8-bit ECC.
- **Cause:** the releases up to v25.12.6-1 force 8-bit ECC in the device tree
  (the fix of [problem 4](#4-nand-read-with-4-bit-ecc)). The QPIC controller
  needs 80 bytes of OOB per 2 KiB page for that. On a chip with 64 bytes, every
  read is expected to fail with `EBADMSG`. This was not reproduced here (no such
  unit); the same setting on the same kind of chip did exactly that on the
  Xiaomi AX6000
  ([openwrt/openwrt#26022](https://github.com/openwrt/openwrt/issues/26022)).
- **If you have such a unit:** do not flash v25.12.4-1 or v25.12.6-1. The check
  in [step 8 of the install guide](install.md#8-check-the-initramfs), done
  before anything is written, shows the errors.
- **Fix:** patches 0005 and 0006. The driver picks 8 bits or 4 bits from the
  OOB size, and the device tree no longer sets a strength (see
  [changes](changes.md#nand-ecc)).
- **Tested with 8 bits (v25.12.7-1, here):** the driver picked 8 bits by
  itself, and 20 of the 22 partitions were read in full without an ECC failure
  and with the same checksums as on 25.12.6.
- **Tested with 4 bits (v25.12.7-1, by the reporter of issue 5):** one unit
  with an ESMT F50D1G41LB. The initramfs, booted from RAM, picked 4 bits per
  512 bytes and read all 22 partitions in full with no ECC failure, no
  corrected bits and no bad blocks. The unit was then upgraded with the
  sysupgrade image, settings kept: again 4 bits with no failures, also after a
  reboot and after a power cycle. U-Boot, its environment, ART, `bdata` and
  the stock slot were unchanged.

## Still open or not verified

- Physical order of the LAN ports and the WAN port.
- Throughput tests, HE160, 5 GHz channels above 144.
- The reaction to radar on a DFS channel: the unit runs on channel 52, and no
  radar event has occurred (see [hardware](hardware.md#wi-fi)).
- Routing mode (only access point mode has been used).
- Stability beyond a week of uptime: the longest run so far is 7.4 days, on
  25.12.4, ended by a power failure (see [RAM is tight](#12-ram-is-tight)).
  There is no long run on 25.12.7 yet: the unit moved to it on 2026-12-22.
- Going back to stock: the procedure in [revert-to-stock](revert-to-stock.md)
  has not been run. An upgrade from an installed OpenWrt has been
  ([install](install.md#later-upgrades)).
- The network LEDs and the mesh button under OpenWrt. The WAN LED is on the
  [roadmap](../roadmap.md).
