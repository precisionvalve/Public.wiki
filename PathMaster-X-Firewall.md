# PMX Firewall Guidlines

## Overview

PathMasterX (PMX) communicates with machine controllers and other devices over Ethernet. For configured TCP devices, the connection port is specified in the device's **Connection** settings in PMX. GigE Vision cameras use a separate UDP-based protocol and may not show a configurable port in PMX.

- **PMX as client (most common):** PMX initiates the connection. The port configured in PMX is the **remote destination port** (outbound from the PMX PC).
- **PMX as server:** PMX listens for a connection from another system. The port configured in PMX is the **local listening port** (inbound to the PMX PC). This may apply to some Hermes configurations, depending on how the connection is configured.

## Standard Controller Connections

The following rules apply when PMX initiates communication with the listed devices:

| Device | Protocol | Remote IP address (example) | Remote TCP port | Direction from PMX PC |
| --- | --- | --- | --- | --- |
| Galil DMC-4xx0 motion controller | TCP | `100.100.100.101` | `23` | Outbound |
| Beckhoff BC9xx0 I/O controller | Modbus TCP | `100.100.100.110` | `502` | Outbound |

> **Note:** The IP addresses above reflect an example PMX configuration. Use the actual IP addresses and port settings configured for the customer's machine.

## GigE Vision Camera (Matrox Imaging Library / MIL)

PMX uses **Matrox Imaging Library (MIL)** to communicate with its GigE Vision camera. Unlike the controller connections above, GigE Vision uses UDP for both camera control and image streaming. The camera connection may therefore have **no port setting in PMX**.

| Camera function | Protocol | Port | Direction relative to PMX PC |
| --- | --- | --- | --- |
| Discovery and camera control (GVCP) | UDP | Camera destination port `3956` | Outbound; allow replies to PMX |
| Image streaming (GVSP) | UDP | PMX destination port assigned dynamically by MIL/host | Inbound from camera |
| Camera events (if used) | UDP | May use dynamically allocated host ports | Inbound from camera |

**Camera firewall considerations:**

- Allow PMX-to-camera UDP traffic on **destination port 3956**, including discovery traffic where applicable.
- Allow camera-to-PMX **UDP control replies and image-stream packets** on the host ports used by MIL. Image streaming is not necessarily treated as return traffic for the UDP control channel, even by a stateful firewall.
- Limit inbound permissions to the **camera IP address and dedicated camera network**, where supported.
- The host UDP ports depend on the MIL configuration, driver, and operating system. **Do not assume a fixed image-stream port or that opening UDP 3956 alone is sufficient.**
- Verify the **Matrox GigE Vision Filter Driver** is installed and enabled on the camera network adapter. Its presence does not establish that every firewall product will allow streaming traffic automatically.

> **Customer IT note:** If a firewall policy requires explicit inbound destination ports, identify the actual host UDP ports used during MIL image acquisition before finalizing the rule. On modern Windows installations, the default dynamic UDP range is commonly `49152–65535`, but the effective range and driver behavior must be confirmed. A dedicated camera NIC with tightly scoped camera-IP rules is preferable to broadly opening inbound traffic on other interfaces.

## Firewall Configuration

### Stateful Firewalls

Most modern firewalls track established connections. When PMX initiates a permitted outbound TCP connection, responses on that connection are normally allowed automatically.

For the standard client connections above, allow:

- Outbound TCP to the **Galil controller** on destination port **23**.
- Outbound TCP to the **Beckhoff I/O controller** on destination port **502**.

Separate inbound rules are normally **not required** for responses to these TCP connections. **This does not eliminate the need to allow inbound GigE Vision image streaming.**

### Stateless Firewalls or Restrictive Network Rules

If the firewall does **not** track connection state, the return traffic must also be permitted. PMX's local TCP source port is generally assigned dynamically by the operating system.

| Traffic | Source | Source port | Destination | Destination port |
| --- | --- | --- | --- | --- |
| Galil request | PMX PC | Dynamic | Galil controller | TCP `23` |
| Galil response | Galil controller | TCP `23` | PMX PC | Dynamic |
| Beckhoff request | PMX PC | Dynamic | Beckhoff controller | TCP `502` |
| Beckhoff response | Beckhoff controller | TCP `502` | PMX PC | Dynamic |

For stateless filtering, customer IT should verify the PMX PC's operating-system dynamic TCP port range and restrict rules to the relevant device IP addresses wherever possible.

## Other Ethernet Connections

The controller rules and the GigE Vision camera guidance above address the device types discussed here. Hermes interfaces, remote support, and additional Ethernet devices or services may require their own rules depending on configuration. In particular, any service for which PMX **listens** for incoming connections requires an inbound rule on its configured listening port.


## Reference Information

- [Teledyne Vision Solutions — Getting Started with Matrox Imaging Library](https://www.teledynevisionsolutions.com/en-gb/support/support-center/application-note/iis/getting-started-with-matrox-imaging-library/) — GigE Vision setup and Matrox filter driver.
- [The Imaging Source — GigE Vision Ports](https://www.theimagingsource.com/en-us/support/knowledge-base/gigevision-ports/) — standard UDP control port and dynamically assigned host ports.
- [Basler — Interfacing GigE Vision Cameras with Matrox MIL (PDF)](https://www2.baslerweb.com/media/downloads/documents/application_notes/AW00064805000_Interfacing_GigE_USB3_Cameras_with_Matrox_MIL.pdf) — camera firewall considerations.
