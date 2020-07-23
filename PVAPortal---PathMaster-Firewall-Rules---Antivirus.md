<br>

[[Images/PVA.png]]

<br>

***


<h2>Notice</h2>

<p class="MsoNormal" style="text-align: justify"><strong><em>This document, including the information contained herein, is the property of Precision Valve &amp; Automation, Inc. and is considered confidential and proprietary information.&nbsp; It is delivered on the express condition that it not be used, disclosed, or reproduced in whole or in part, for any reason without prior written consent of Precision Valve &amp; Automation, Inc.</em></strong>

<br>
<br>

_**Revision History:**_
 * Created 2/5/2016 (TMB)
 * Added Process Names 12/13/17 (TMB)
 * Transition to Github 7/23/20 (TMB)

<br>
<br>


# Firewall Rules:
The following tables outline inbound and outbound firewall rules required for proper PC to controller communication on all PVAPortal and PathMaster sytems.

<br>


# Outbound Rules:


| Outbound | Protocol | Local IP | Remote IP       | Local Port | Remote Port | Description                              |
|:---------|:---------|:---------|:----------------|:-----------|:------------|:-----------------------------------------|
| 1        | UDP      | Any      | 255.255.255.255 | 67         | 68          | Assign IP to unassigned Controller       |
| 2        | UDP      | Any      | 239.255.19.56   | 50000      | 50001       | Look for Controller with an IP           |
| 3        | UDP      | Any      | Any             | Any        | 60001-60007 | Secondary Connection port                |
| 4        | UDP      | Any      | Any             | Any        | 23          |  Portal connection port (UDP)            |
| 5        | TCP      | Any      | Any             | Any        | 23          |  Portal connection port (TCP)            |
| 6        | TCP      | Any      | Any             | Any        | 5000        |  PathMaster port (TCP)                   |

<br>

# Inbound Rules:

| Inbound | Protocol | Local IP        | Remote IP | Local Port | Remote Port | Description                           |
|:--------|:---------|:----------------|:----------|:-----------|:------------|:--------------------------------------|
| 1       | UDP      | 255.255.255.255 | 0.0.0.0   | 67         | 68          | Request for IP signal from Controller |


<br>

# Process Names:
The following process names must be exempt from interference by firewalls and antivirus software.

<br>

| Process Name           | Owning Application        |
|:-----------------------|:--------------------------|
| PVAPortal.exe          | PVAPortal                 |
| PortalComms.exe        | PVAPortal                 |
| PortalPermissions.exe  | PVAPortal                 |
| PortalDataView.exe     | PVAPortal                 |
| CamCal.exe             | PVAPortal / Vision Module |
| PathMaster.exe         | PathMaster                |

<br>
<br>
<br>
<br>

