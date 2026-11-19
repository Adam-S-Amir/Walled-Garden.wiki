# **Day 0 (See [Hardware](Hardware))**

# **Day 1 (Baseline Configuration, Insecure)**

I'm starting over without all my equipment, so this build uses what I have on hand. The goal of Day 1 isn't a good setup, it's a working one. I want to establish a baseline that shows how quickly a NAS can be setup, and how weak the resulting risk profile is. Subsequent entries will address each weakness systematically.

Hardware and roles

- Beelink SER8, HTPC and temporary NAS host.

- WD Red 4 TB (USB) and Seagate Portable 5 TB (USB), media storage, two different adapters, no active cooling.

- TP-Link extender, shared flat network for all devices in the apartment.

Baseline configuration

- NAS is hosted directly from `/run/media/user/` rather than a proper mount point. This is a temporary directory; the data is not mounted persistently or safely.

- Authentication is root-only. The NAS root password differs from the system root password, but every session still has full control.

- All devices connect through the TP-Link extender. SSH is enabled on every device. The network is flat; there is no segmentation and no firewall between devices.

- Drives run without cooling.

## Future Note

This configuration is deliberately fragile. The point of Day 1 is to show that standing up a NAS is not difficult with modern hardware and basic terminal familiarity. What matters is the risk profile that results from doing it quickly.

Risk Profile Rating: (🌶️🌶️🌶️🌶️🌶️+) (∞/5)
- Mount Point: /run/media/user/ → *This is a temp folder. Data is not persistently mounted; a reboot or removal can interrupt access and risk corruption.*
- Authentication: Root login only → *Any compromise grants full control of the NAS.*
- Network: TP-Link extender → *Any device on the Wi-Fi can observe or reach any other device.*
- Cooling: None → *Sustained load can overheat drives and shorten their lifespan.*
- SSH Everywhere: Ease of use → *Expands the attack surface; weak credentials are a common entry point.*

**Current Network Topology:**

- [ISP]
- |
- [Roommate's Router]
- |
- [TP-Link Extender] ← flat network, all devices visible to each other
- ├── [Laptop]
- ├── [Phone]
- ├── [Beelink SER8 - HTPC/NAS]
- │   ├── WD Red 4TB (USB)
- │   └── Seagate 5TB (USB)

# **Day 2 (Building the Network Core)**

Day 1 produced a NAS on a flat network. Day 2 is where the walled garden gets its wall: a virtualized router and firewall running on a dedicated host, with a Wi-Fi uplink and a dual-band access point passed through from physical hardware. The goal was to replace the TP-Link extender with something I controlled end to end.

Hardware added:

| Component | Interface | Role |
|-----------|-----------|------|
| Optiplex 7040 | PCIe x16 + x4 slots, M.2 boot, free SATA power lead | Proxmox host |
| Alfa AWUS036ACM | USB | WAN uplink to roommate's router |
| StarTech PEXUSB3S44V | PCIe x4, SATA power |PCIe to USB 3.0 for Alfa dongle | 
| QNAP QWA-AC2600 | PCIe x4 | Dual-band AP, The QNAP card presents as two separate PCI functions for each Qualcomm QCA9984 chip. |

## Part 1

I want this setup to be wireless, as I don't want my network segmentation to be a loud shift. I attempted to setup the network interface for the Optiplex using USB tethering to my phone. This attempt failed at `ping 1.1.1.1`, I decided to quit configuring the USB tethering and instead attempt an offline package install. I downloaded the required .deb files on another machine: `wpasupplicant`, `wireless-tools`, `iw`, `rfkill`, `isc-dhcp-client`, plus dependencies. I then copied them to a USB drive, mounted it on the Optiplex, and ran `dpkg`. Next, I configured `/etc/network/interfaces` to bring up the Alfa as a DHCP client. Finally, I restarted networking and got an address and gateway for Proxmox.

I'd been hit with a problem: `apt update` returned 401 Unauthorized from enterprise.proxmox.com. Proxmox enables the paid enterprise repo by default. Simply adding `Enabled: no` to `pve-enterprise.sources` didn't stop the error. The culprit was a second enterprise repo `ceph.sources`. Disabling Ceph cleared the 401 and let `apt` run. This is worth noting that Proxmox ships two enterprise .sources files and both must be disabled on a subscription-less host such as this one. 

## Part 2

Proxmox can't bridge VMs directly onto a Wi-Fi client interface. The workaround is an internal bridge with no physical ports, plus NAT out through the Alfa. My first attempt used bridge-ports none. ifreload -a then hung indefinitely, and Ctrl+C didn't interrupt it, recovery required a forced reboot. The fix was to give the bridge a dummy port so the link-up wait condition is satisfied. 

When configuring the OpenWRT VM, `qm start 200` failed with `q35 machine model is not enabled`. PCIe passthrough requires the q35 chipset, fixed with `qm set 200 --machine q35`. OpenWrt ships with a single-network default: `eth0` is attached to `br-lan` and serves as the only interface. That layout assumes the router owns the physical uplink on that same bridge. This doesn't fit a virtualized setup where the WAN side has to function on the Proxmox host's NAT. Restructuring meant splitting the two roles across two virtual NICs. `eth0` became the WAN, the host's vmbr1 bridge, while `eth1` was instead attached to `br-lan` and kept the LAN address for downstream clients. The VM had `hostapd` pre-installed, which conflicts with every `wpad` package. To get WPA3 support, `hostapd` was removed, then `wpad-basic-mbedtls` was installed.

## Part 3

Radios were mapped by PCI path. `radio0` was 5GHz, and `radio1` was 2.4GHz. Both broadcast the same SSID. The security type was WPA3-SAE on 5 GHz and WPA2 on 2.4 GHz bands. With both APs running, the phone connected: signal: -42 to -44 dBm, tx bitrate: 5.4 MBit/s, rx bitrate: 24.0 MBit/s. The excellent signal and legacy data rates are the signature of a driver/firmware problem, not an RF problem. Download speeds were around 5 MB/s while uploads were around 150MB/s. The upload being 30–40× faster than download is the key observation, where the Alfa is not the bottleneck rather, the failure is on the QNAP card's transmit path. dmesg reported `ath: EEPROM regdomain: 0x0`. This means that the QNAP card shipped with an unprogrammed regulatory EEPROM which has two consequences. With the mainline `ath10k` driver, the `0x0` value causes the driver to apply a restrictive interpretation of the US domain, marking 5 GHz channels as (no IR) where the radio refuses to transmit as an AP. With the `ath10k-ct` driver, 5 GHz transmission works, but this driver has a documented throughput bug on the `QCA9984` that collapses download while leaving upload intact. The `QNAP QWA-AC2600` is defective for AP use due to a hardware-level EEPROM defect. The Alfa uplink is working correctly and is not implicated. The ~5 Mbps ceiling is a firmware/driver limit on the QNAP card, not a configuration error. 

Due to these problems, the network design will be forced to change temporarily. The Alfa will stay as the WAN uplink. The TP-Link RE615X AX1800 will be connected to the OptiPlex via Ethernet and used as the primary Wi-Fi source in lieu of the QNAP. Unfortunately that means the QNAP will be thrown out and replaced at some point. The TP-Link Extender is not here to stay, as the purpose of this project is a move away from pre-configured units. 

## Future Note

This is the stepping stones which paved the paths of my later success. Day 2 produced results while displaying limitations the hardware bring alongside. It really sucks when you run these issues, however let's not forget how much progress this proves. The QNAP card turned out to have a hardware level defect and the result is a network core that functions correctly on the routing and firewall side, but can't deliver usable Wi-Fi through the card it was designed around. The TP-Link extender is a temporary bridge back to a working AP while the QNAP gets replaced.

Risk Profile Rating: (🌶️🌶️🌶️ - -) (3/5)
- DNS filtering: Not yet deployed → *Pi-hole is not yet running; all DNS traffic is unfiltered.*
- NAS: Still on Beelink Mini-PC → *The dedicated NAS hasn't been configured properly yet.*
- Network: TP-Link Extender → *Works, but the goal is to move away from preconfigured units.*

**Current Network Topology:**

- [ISP]
- |
- [Roommate's Router]
- |
- [Alfa WAN uplink]
- |
- [Optiplex - Proxmox]
- ├── [OpenWrt VM] ← Router, firewall, NAT
- └── [TP-Link Extender] ← AP mode (temporary)
- |
- ├── [Laptop]
- ├── [Phone]
- └── [Other devices]