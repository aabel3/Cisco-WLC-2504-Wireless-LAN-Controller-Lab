# Concepts

Short notes on the ideas this lab exercises.

## Lightweight versus autonomous access points

| | Autonomous AP | Lightweight AP |
|---|---|---|
| Configuration | Each AP is configured on its own | Pushed centrally by the controller |
| Management | One device at a time | One place for the whole network |
| Dependence | Works standalone | Needs a controller (or it cannot serve clients) |
| Fits | Very small sites | Campus and enterprise networks |

Lightweight APs such as the 3702i trade standalone ability for central control of the radio settings, security, roaming and updates.

## CAPWAP

**CAPWAP** (Control And Provisioning of Wireless Access Points) is the protocol between a lightweight AP and its controller. The AP finds the controller (here through the DHCP server's WLC address or the configured primary controller), joins it, and from then on receives its configuration and sends client traffic through the tunnel.

## Controller interfaces

- **Management interface**: used for management traffic and for communication with the APs. This lab's WLAN is mapped to it (`192.168.1.2`).
- **Dynamic interfaces**: map WLANs to VLANs and subnets so different SSIDs can use different client networks.
- **Virtual interface**: a logical address used for client-facing functions such as web authentication, DHCP relay and mobility.
- **Service port**: a separate port used for first-time setup and recovery, as in the initial configuration here.

## Power over Ethernet (PoE)

**PoE** is *Power over Ethernet*: power is delivered to a device over the same Ethernet cable as data. The WLC-2504 front panel in the screenshots shows four gigabit ports with the last two marked PoE, so an AP can be powered directly from the controller.

## Capacity

A real WLC-2504 supports up to 75 access points, depending on licensing. The Packet Tracer model shows `25 Access Points Supported` on its Monitor page, so use the simulator's figure when working in the simulator.

## Choosing an AP

A client normally associates with the AP that gives it the best mix of **signal strength**, **signal quality** (low interference) and **available capacity** (how many clients that AP already serves).
