# Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Cannot open the controller page | PC3 is in the wrong subnet, or the controller is still saving | Check PC3 is `192.168.1.10/24`, wait for the save to finish, use `https://` |
| First-time page unreachable on `192.168.1.1` | Cable is not on the service port | Move the link to the service port and retry |
| APs do not appear under Wireless → All APs | AP is not on DHCP, the DHCP service is off, or no WLC address | Set the AP to DHCP, turn the DHCP service on, add the WLC address `192.168.1.2` or set the primary controller on the AP's WLC tab |
| AP gets a `169.254.x.x` address | DHCP server unreachable | Check the cable to the switch and that the server is `192.168.1.5` with the service on |
| Laptop shows no wireless interface | Wired module still installed | Power off, replace it with **WPC300N**, power on |
| Client will not associate | SSID or key typed differently, or the wrong security type | Match the SSID exactly and use WPA2-PSK with AES on both sides |
| Client associates but has no address | DHCP pool exhausted or missing | Check the pool starts at `192.168.1.20` and Maximum users is `200` |
| Ping between clients fails | Client still has an old or link-local address | Renew the lease (toggle Wireless0 or set DHCP again) and retry |
| Settings lost on reopening | Configuration was not saved | Use **Save Configuration** on the controller and **Save** on the DHCP pool |
