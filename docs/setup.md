# Setup

Step-by-step build of the lab in Packet Tracer. Values come from [../configs/wlc-lab-settings.txt](../configs/wlc-lab-settings.txt). Replace every `CHANGE_ME_*` placeholder with your own value.

## 1. First-time controller setup (service port)

Before building the whole network, connect only **PC3** to the WLC's **service port**.

1. On PC3 open **Desktop → IP Configuration** and set a static address in the service-port subnet: `192.168.1.10`, mask `255.255.255.0`.
2. Open **Desktop → Web Browser** and go to the service-port address `http://192.168.1.1`.
3. Sign in with the first-time setup account supplied for the simulator, then run the start-up wizard.
4. Set the controller's **management interface** to `192.168.1.2`, mask `255.255.255.0`, gateway `192.168.1.1`, and create your own admin account (`CHANGE_ME_ADMIN_USER` / `CHANGE_ME_ADMIN_PASSWORD`).
5. Apply, confirm the prompt and wait for the configuration to save.

After this the controller is reached at `https://192.168.1.2`.

## 2. Build the full topology

Cable the devices as shown in [topology.md](topology.md): switch to AP1, AP2, the DHCP server, the WLC and PC3. Place the clients near their APs: Laptop1 and Smartphone1 around AP1, Laptop2 and Smartphone0 around AP2.

## 3. Management PC and controller

1. On the WLC open **Config → Management** and confirm `192.168.1.2` / `255.255.255.0` / gateway `192.168.1.1` / DNS `4.4.4.4`.
2. On PC3 set the static address `192.168.1.10/24`, gateway `192.168.1.1`, DNS `4.4.4.4`.
3. From PC3's Web Browser open `https://192.168.1.2` and sign in with the admin account you created.

## 4. DHCP server

1. Give the server a static address: `192.168.1.5/24`, gateway `192.168.1.1`, DNS `4.4.4.4`.
2. Open **Services → DHCP**, turn the service **On** and fill in:

| Field | Value |
|-------|-------|
| Pool name | `serverPool` |
| Default gateway | `192.168.1.1` |
| DNS server | `4.4.4.4` |
| Start IP address | `192.168.1.20` |
| Subnet mask | `255.255.255.0` |
| Maximum number of users | `200` |
| WLC address | `192.168.1.2` |

3. Click **Add**, then **Save**.

## 5. Access points

1. Open each AP, go to **Config → Settings** and set **Gateway/DNS IPv4** to **DHCP**.
2. If an AP does not find the controller on its own, open its **WLC** tab and set the primary controller to `192.168.1.2`.
3. Wait a minute, then check **Wireless → All APs** on the controller. AP1 should have `192.168.1.20` and AP2 `192.168.1.21`.

## 6. Create the WLAN

On the controller, go to **WLANs**, choose **Create New → Go** and set:

1. Profile name and SSID: `CHANGE_ME_SSID`, status **Enabled**, interface `management`.
2. **Security → Layer 2**: `WPA+WPA2`, tick **WPA2 Policy** and **AES**.
3. **Authentication Key Management**: tick **PSK Enable** and enter `CHANGE_ME_WPA2_PASSPHRASE`.
4. Apply and save the configuration.

## 7. Clients

1. **Laptops**: power off, drag the existing module out, drag a **WPC300N** module in and power on. Smartphones already have a wireless interface.
2. Open **Config → Wireless0** on each client, set the SSID to `CHANGE_ME_SSID`, authentication **WPA2-PSK** with `CHANGE_ME_WPA2_PASSPHRASE` and encryption **AES**.
3. Set IP configuration to **DHCP** and confirm each client receives an address.

Continue with [verification.md](verification.md).
