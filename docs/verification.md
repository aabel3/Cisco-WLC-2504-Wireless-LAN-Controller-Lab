# Verification

## Checklist

| # | Check | Where | Expected |
|---|-------|-------|----------|
| 1 | Management address | Monitor → Summary | `192.168.1.2` |
| 2 | Radios enabled | Monitor → Summary | 802.11a and 802.11b/g **Enabled** |
| 3 | APs registered | Monitor → Summary | 2 of 2 APs up, 0 down |
| 4 | WLAN present | WLANs | WLAN 1 **Enabled**, `[WPA2][Auth(PSK)]` |
| 5 | AP details | Wireless → All APs | AP1 `192.168.1.20`, AP2 `192.168.1.21`, model AIR-CAP3702I-A-K9, status REG |
| 6 | Client leases | Client `ipconfig` | `192.168.1.x`, mask `255.255.255.0`, gateway `192.168.1.1` |
| 7 | Client reachability | `ping` between clients on different APs | 0% loss |
| 8 | Client count | Monitor → Summary | 4 current clients |

## Evidence

**Controller summary** ([screenshot](../screenshots/02-wlc-monitor-summary.png)): management IP `192.168.1.2`, software version `8.3.111.0`, 802.11a and 802.11b/g enabled, two access points up and four current clients.

**WLANs** ([screenshot](../screenshots/03-wlc-wlans.png)): one WLAN, enabled, secured with WPA2 and a pre-shared key.

**Access points** ([screenshot](../screenshots/04-wlc-access-points.png)): both 3702i APs registered with the DHCP-assigned addresses.

**Clients** ([screenshot](../screenshots/05-clients-ipconfig-and-ping.png)):

```
Laptop2:       IPv4 192.168.1.29  mask 255.255.255.0  gateway 192.168.1.1
Smartphone1:   IPv4 192.168.1.22  mask 255.255.255.0  gateway 192.168.1.1

Smartphone1> ping 192.168.1.29
Reply from 192.168.1.29: bytes=32 time=21ms TTL=128
Reply from 192.168.1.29: bytes=32 time=12ms TTL=128
Reply from 192.168.1.29: bytes=32 time=13ms TTL=128
Reply from 192.168.1.29: bytes=32 time=18ms TTL=128
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Round trip: Minimum = 12ms, Maximum = 21ms, Average = 16ms
```

Smartphone1 and Laptop2 sit in different coverage areas, so the successful ping shows that both APs bridge their clients onto the same LAN through the controller.
