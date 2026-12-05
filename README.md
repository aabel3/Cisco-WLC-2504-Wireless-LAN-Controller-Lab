# Cisco WLC 2504 Wireless LAN Controller Lab

A hands-on **wireless networking** lab in **Cisco Packet Tracer** that builds a controller-based Wi-Fi network: a **Cisco WLC-2504** wireless LAN controller managing two **lightweight 3702i access points** over **CAPWAP**, a **DHCP server** that addresses the APs and the clients, a **WPA2-PSK WLAN**, and wireless **laptops and smartphones** that are verified with `ipconfig`, `ping` and the controller's web interface.

![Controller](https://img.shields.io/badge/Controller-Cisco%20WLC--2504-1BA0D7)
![Tool](https://img.shields.io/badge/Tool-Packet%20Tracer-00A5CF)
![Wireless](https://img.shields.io/badge/Wireless-CAPWAP%20%7C%20WPA2--PSK-1565C0)

**Last updated:** July 10, 2026

---

## 📚 Project Objectives

- Perform the initial configuration of a WLC-2504 through its service port
- Give the controller a management address and reach its web interface from a management PC
- Run a DHCP server that hands out addresses to access points and clients and points the APs at the controller
- Let two lightweight APs discover the controller and register with it
- Create a WPA2-PSK WLAN and connect wireless clients to it
- Verify the result from the controller's Monitor, WLANs and Wireless pages and with `ping` between clients on different APs
- Understand the concepts behind it: lightweight versus autonomous APs, CAPWAP, controller interfaces and PoE

---

## 🗺️ Network Topology

[![Network diagram](screenshots/01-network-diagram.png)](screenshots/01-network-diagram.png)

A cleaner redrawn diagram with the addressing is in [docs/topology.md](docs/topology.md).

The lab file is [packet-tracer/network-diagram.pkt](packet-tracer/network-diagram.pkt). Open it in Packet Tracer 8.x to explore the finished network.

---

## 📂 Repository Layout

```
Cisco-WLC-2504-Wireless-LAN-Controller-Lab/
├── README.md
├── .gitignore
├── configs/
│   └── wlc-lab-settings.txt        # every setting used, secrets as placeholders
├── docs/
│   ├── images/topology.svg         # redrawn diagram with addressing
│   ├── setup.md                    # step-by-step build
│   ├── topology.md                 # addressing and device roles
│   ├── concepts.md                 # WLC, CAPWAP, interfaces, PoE, AP types
│   ├── verification.md             # checks, expected results and evidence
│   └── troubleshooting.md
├── packet-tracer/
│   └── network-diagram.pkt         # the Packet Tracer lab file
└── screenshots/                    # 5 numbered screenshots (sensitive fields redacted)
```

---

## 🧰 Requirements

- Cisco Packet Tracer 8.x (the lab was built with WLC software 8.3.111.0 as shown by the simulator)
- Devices: 1 WLC-2504, 2 AIR-CAP3702I access points, 1 Cisco 2960 switch, 1 server (DHCP), 1 PC (management), 2 laptops, 2 smartphones
- Laptops need the **WPC300N** wireless module installed (power the laptop off, swap the wired module, power on)

---

## ⚙️ Setup

The full walkthrough is in [docs/setup.md](docs/setup.md). In short:

1. Cable the topology: switch to both APs, the DHCP server, the WLC and the management PC.
2. Give PC3 a static address in the controller's service-port subnet and open the controller's web page to run the first-time setup.
3. Set the controller's management interface to `192.168.1.2/24`, gateway `192.168.1.1`.
4. Give PC3 its final static address, reconnect to `https://192.168.1.2` and log in with the new admin account.
5. Configure the DHCP server: a pool starting at `192.168.1.20`, the gateway, DNS and the controller address.
6. Set both APs to DHCP, wait for them to register, then create the WLAN (SSID plus WPA2 PSK).
7. Install the wireless module on each laptop, enter the SSID and key on every client and let DHCP assign addresses.

---

## 🖥️ Configuration

The complete list is in [configs/wlc-lab-settings.txt](configs/wlc-lab-settings.txt).

### Addressing

| Device | Address | Method |
|--------|---------|--------|
| WLC-2504 management | `192.168.1.2/24`, gateway `192.168.1.1` | static |
| DHCP server | `192.168.1.5/24` | static |
| PC3 (management PC) | `192.168.1.10/24` | static |
| AP1 | `192.168.1.20` | DHCP |
| AP2 | `192.168.1.21` | DHCP |
| Wireless clients | `192.168.1.22` and up | DHCP |

### DHCP pool

| Setting | Value |
|---------|-------|
| Pool name | `serverPool` |
| Default gateway | `192.168.1.1` |
| DNS server | `4.4.4.4` |
| Start address / mask | `192.168.1.20` / `255.255.255.0` |
| Maximum users | `200` |
| WLC address | `192.168.1.2` |

### WLAN

| Setting | Value |
|---------|-------|
| WLAN ID / type | `1` / WLAN |
| Profile name and SSID | `CHANGE_ME_SSID` |
| Interface | `management` |
| Layer 2 security | WPA+WPA2, WPA2 policy with AES |
| Key management | PSK, pass phrase `CHANGE_ME_WPA2_PASSPHRASE` |

---

## ✅ Usage & Verification

Details and expected output are in [docs/verification.md](docs/verification.md).

On a wireless client (Command Prompt):

```
C:\> ipconfig
Wireless0 Connection:(default port)
   IPv4 Address.....................: 192.168.1.29
   Subnet Mask......................: 255.255.255.0
   Default Gateway..................: 192.168.1.1

C:\> ping 192.168.1.29
Reply from 192.168.1.29: bytes=32 time=21ms TTL=128
...
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

On the controller (`https://192.168.1.2`):

- **Monitor → Summary**: management IP `192.168.1.2`, 802.11a and 802.11b/g enabled, 2 of 2 APs up, 4 clients
- **WLANs**: WLAN 1 enabled with `[WPA2][Auth(PSK)]`
- **Wireless → All APs**: AP1 `192.168.1.20` and AP2 `192.168.1.21`, model AIR-CAP3702I-A-K9, status REG (registered)

---

## 🔍 How It Works

1. The switch connects each AP, the DHCP server, the WLC and the management PC on one subnet.
2. Each AP boots as a **lightweight AP** and asks the DHCP server for an address. The server also tells it where the controller is.
3. The AP builds a **CAPWAP** tunnel to the WLC at `192.168.1.2` and registers. From then on the controller pushes it the WLAN configuration.
4. A client joins the SSID on whichever AP it is near and proves it knows the WPA2 key.
5. Client traffic travels through the AP, over the tunnel to the controller, and out to the LAN, so the clients on AP1 and AP2 share one network and can ping each other.

More background is in [docs/concepts.md](docs/concepts.md).

---

## 🖼️ Screenshots

| # | Screenshot | File |
|---|------------|------|
| 1 | Packet Tracer network diagram | [01-network-diagram.png](screenshots/01-network-diagram.png) |
| 2 | WLC Monitor → Summary (management IP, radios, APs up, clients) | [02-wlc-monitor-summary.png](screenshots/02-wlc-monitor-summary.png) |
| 3 | WLANs page (WLAN 1, WPA2-PSK, enabled) | [03-wlc-wlans.png](screenshots/03-wlc-wlans.png) |
| 4 | Wireless → All APs (AP1 and AP2 registered) | [04-wlc-access-points.png](screenshots/04-wlc-access-points.png) |
| 5 | Laptop2 and Smartphone1 `ipconfig`, ping between them | [05-clients-ipconfig-and-ping.png](screenshots/05-clients-ipconfig-and-ping.png) |

Sensitive fields (names, IDs, the SSID, the key and the controller's system name) are blacked out.

---

## 🔐 Security Notes

- The SSID, WPA2 pass phrase and admin password in the docs are placeholders. The `.pkt` file is the original lab build and uses its own lab values, so use your own strong values in anything real.
- The default service-port login is for first-time setup only. Replace it with a new admin account straight away.
- Use WPA2 (AES) or newer. Avoid WEP and TKIP.
- Keep controller management on `https` and limit it to a management VLAN or host in a real network.

---

## 📖 References

- Cisco: Wireless LAN Controller (WLC) 2500 series documentation
- Cisco: CAPWAP and lightweight access point deployment guides
- Cisco Packet Tracer documentation
