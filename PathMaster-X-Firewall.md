# PMX Firewall Requirements

## Overview

PathMasterX (PMX) communicates with machine controllers and other devices over Ethernet. The TCP port for each connection is specified in the device's **Connection** settings in PMX.

- **PMX as client (most common):** PMX initiates the connection. The port configured in PMX is the **remote destination port** (outbound from the PMX PC).
- **PMX as server:** PMX listens for a connection from another system. The port configured in PMX is the **local listening port** (inbound to the PMX PC). This may apply to some Hermes configurations, depending on how the connection is configured.

## Standard Controller Connections

The following rules apply when PMX initiates communication with the listed devices:

| Device | Protocol | Remote IP address (example) | Remote TCP port | Direction from PMX PC |
| --- | --- | --- | --- | --- |
| Galil DMC-4xx0 motion controller | TCP | `100.100.100.101` | `23` | Outbound |
| Beckhoff BC9xx0 I/O controller | Modbus TCP | `100.100.100.110` | `502` | Outbound |

> **Note:** The IP addresses above reflect an example PMX configuration. Use the actual IP addresses and port settings configured for the customer's machine.

## Firewall Configuration

### Stateful Firewalls

Most modern firewalls track established connections. When PMX initiates a permitted outbound TCP connection, responses on that connection are normally allowed automatically.

For the standard client connections above, allow:

- Outbound TCP to the **Galil controller** on destination port **23**.
- Outbound TCP to the **Beckhoff I/O controller** on destination port **502**.

Separate inbound rules are normally **not required** for responses to these connections.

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

These rules cover **only the Galil and Beckhoff connections listed above**. Cameras, Hermes interfaces, remote support, and other Ethernet devices or services may require additional rules depending on their configuration and communication protocols. In particular, any service for which PMX **listens** for incoming connections requires an inbound rule on its configured listening port.

## Troubleshooting

A blocked connection can prevent PMX from communicating with a device, but a machine motion or position error does not by itself establish that a firewall is responsible. Check device connectivity and PMX/device logs at the time of the error before attributing it to firewall settings.
