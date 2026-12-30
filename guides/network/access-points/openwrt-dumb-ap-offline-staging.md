---
type: guide
title: Stage an OpenWrt dumb AP offline for another network
description: Fully configure an OpenWrt access point over a direct cable, without internet, so it only has to be plugged in at its destination.
tags:
- openwrt
- wifi
- access-point
- staging
- apk
status: draft
resource:
created: 2026-12-30T18:05:52Z
updated: 2026-12-30T18:07:29Z
generated:
  by: claude/opus-5.6
  at: 2026-12-30T18:07:29Z
verified: []
stale_after: 2027-12-30T18:05:52Z
sources:
- id: openwrt-packages
  resource: https://downloads.openwrt.org/releases/
- id: 2026-12-30-openwrt-dumb-ap-offline-staging
  resource: private:/sources/network/access-points/2026-12-30-openwrt-dumb-ap-offline-staging.md
relations: []
superseded_by:
---

# Stage an OpenWrt dumb AP offline for another network

Prepare an OpenWrt access point at your desk for a network you are not in, so that at the destination
it only needs a cable. The AP is connected directly to a PC and has no internet access. Tested with
OpenWrt 25.12 (`apk` package manager).

```mermaid
flowchart LR
    pc["PC"] -- "direct cable, temporary IP" --> ap["New AP"]
    mirror["OpenWrt mirror"] -- "signed packages" --> pc
    ref["Existing AP of the target network"] -- "Wi-Fi keys, piped over SSH" --> pc
```

## Prerequisites

- OpenWrt is installed, a root password is set and your SSH key is on the AP.
- The PC can reach an existing AP of the target network over SSH (only needed to copy the Wi-Fi keys).
- A free address in the target network, `<ap-ip>`: outside the DHCP range, not answering, and not
  reserved for an offline device on the router.

## Steps

### 1. Back up the current config

```bash
ssh root@<temp-ip> 'sysupgrade -b -' > backup-before-staging.tar.gz
```

The archive contains the password hash and any Wi-Fi keys. Store it accordingly.

### 2. Install packages without internet

Download the package **and** the signed index (`packages.adb`) of its feed on the PC. The release and
architecture must match `/etc/openwrt_release` on the AP. Keep one folder per feed:

```bash
BASE=https://downloads.openwrt.org/releases/<version>/packages/<arch>
mkdir -p repo/base repo/packages
curl -f -o repo/base/packages.adb     $BASE/base/packages.adb
curl -f -o repo/packages/packages.adb $BASE/packages/packages.adb
curl -f -o repo/packages/<package>.apk $BASE/packages/<package>.apk
tar -C repo -cf - . | ssh root@<temp-ip> 'mkdir -p /tmp/r && tar -C /tmp/r -xf -'
```

Then use the folders as repositories on the AP. Start with `--simulate`; it also names missing
dependencies:

```sh
apk add --simulate --no-network --repositories-file /dev/null \
  --repository /tmp/r/base/packages.adb \
  --repository /tmp/r/packages/packages.adb <package>
```

Repeat without `--simulate`. Because the signed index is used, `--allow-untrusted` is not needed.

### 3. Set the final address and keep a temporary one

`ipaddr` is a list. The second entry keeps the AP reachable from the PC, also after a reboot:

```sh
uci -q delete network.lan.ipaddr                      # wiki:allow
uci set network.lan.proto='static'                    # wiki:allow
uci add_list network.lan.ipaddr='<ap-ip>/24'          # wiki:allow
uci add_list network.lan.ipaddr='<temp-ip>/24'        # wiki:allow
uci set network.lan.gateway='<router-ip>'             # wiki:allow
uci add_list network.lan.dns='<dns-ip>'               # wiki:allow
```

### 4. Turn it into a dumb AP

Put all ports in the bridge, so any port works as uplink, and switch off DHCP and IPv6 services:

```sh
uci -q delete network.wan
uci -q delete network.wan6
uci add_list network.@device[0].ports='wan'
uci set network.@device[0].ipv6='0'
uci set dhcp.lan.ignore='1'                           # wiki:allow
uci set dhcp.lan.dhcpv4='disabled'                    # wiki:allow
uci set dhcp.lan.dhcpv6='disabled'                    # wiki:allow
uci set dhcp.lan.ra='disabled'                        # wiki:allow
```

Check first that `network.@device[0]` is the LAN bridge (`uci show network`). Set hostname, radios,
SSIDs, roaming and syslog according to your
[fleet policy](../../../concepts/network/access-points/openwrt-ap-fleet-policy.md).

### 5. Copy the Wi-Fi keys without displaying them

Pipe them from an AP that already has them. They appear neither on screen nor in a file on the PC:

```bash
ssh root@<reference-ap> 'uci -q get wireless.<section>.key' \
  | ssh root@<temp-ip> 'read -r k; [ "${#k}" -ge 8 ] && uci set wireless.<section>.key="$k"'
```

To check whether two APs use the same key, compare hashes instead of the keys:
`uci -q get wireless.<section>.key | sha256sum`.

### 6. Commit, reboot and verify

```sh
uci commit && reboot
```

Run the checks under [Verify](#verify) through the temporary address.

### 7. Reserve the address on the router

Use the MAC of the bridge **after** the reboot (`cat /sys/class/net/br-lan/address`), because changing
the bridge ports can change it.

### 8. Remove the temporary address

This must be the last step; the PC loses the connection:

```sh
uci del_list network.lan.ipaddr='<temp-ip>/24'        # wiki:allow
uci commit network && /etc/init.d/network restart
```

Unplug the AP afterwards. It already broadcasts the target network's SSIDs, and devices that know them
would connect to an AP without an uplink.

## Verify

Before step 8:

```sh
ip -4 addr show br-lan                       # final and temporary address
ip -6 addr show br-lan                       # empty
iwinfo | grep -E 'ESSID|Channel|Encryption'  # all SSIDs up
netstat -lnup | grep -E ':67 |:547 '         # empty: no DHCP server
uci changes                                  # empty: everything committed
```

Uplink, internet access, roaming and syslog can only be tested at the destination.

## Troubleshooting

- **SSH uses the wrong network adapter** — on a PC with several adapters, bind to the address of the
  direct link: `ssh -b <pc-ip> root@<temp-ip>`.
- **Script fails with odd "not found" errors** — it has Windows line endings. Strip them on the way:
  `tr -d '\r' < setup.sh | ssh root@<temp-ip> 'cat > /tmp/setup.sh'`.
- **`netifd: radioN: command failed: Not supported (-95)` in the log** — seen on ath11k devices while
  all SSIDs came up normally.
- **The AP is unreachable after a mistake** — use OpenWrt's failsafe mode, or restore the backup from
  step 1.

## Related

- [OpenWrt multi-AP fleet policy](../../../concepts/network/access-points/openwrt-ap-fleet-policy.md)
- [OpenWrt seamless roaming](../../../concepts/network/wifi/openwrt-seamless-roaming.md)
- [OpenWrt remote syslog with VictoriaLogs](../../administration/services/openwrt-remote-syslog-victorialogs.md)

## Sources

- [OpenWrt release downloads](https://downloads.openwrt.org/releases/)
- [Original session notes (private)](../../../../../sources/network/access-points/2026-12-30-openwrt-dumb-ap-offline-staging.md)
