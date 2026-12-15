# Phase 1.5 Network Infrastructure & Security

## Objective

Establish a segmented, secure and internet-connected lab environment for practising enterprise IT support, networking and system administration without disrupting the existing home network or homelab.

> **Privacy notice:** Home network addresses and management IP addresses in this document have been anonymised. Internal lab addressing has been retained for technical clarity. Credentials, cryptographic keys and other sensitive configuration information have been excluded.

## Proxmox Network Configuration

Two Linux bridges provide separation between the management network and the internal lab environment.

| Setting      | vmbr0          | vmbr1                |
| ------------ | -------------- | -------------------- |
| Purpose      | Management     | Internal lab network |
| Network      | 192.168.x.0/24 | 10.0.0.0/24          |
| Host IP      | 192.168.x.10   | None                 |
| Gateway      | 192.168.x.1    | None                 |
| Physical NIC | Connected      | None                 |

The internal bridge operates as an isolated virtual switch without a physical network interface or an IP address assigned to the Proxmox host.

## OPNsense Deployment

OPNsense was deployed as a dedicated virtual firewall and router.

### Virtual Machine Configuration

|Setting|Value|
|---|---|
|VM name|OPNsense-FW|
|CPU|2 cores|
|RAM|2 GB|
|Storage|20 GB|
|Network adapters|2 × VirtIO|
|WAN bridge|vmbr0|
|LAN bridge|vmbr1|

### Network Configuration

| Setting             | Value            |
| ------------------- | ---------------- |
| WAN IP              | 192.168.x.20     |
| WAN assignment      | DHCP reservation |
| LAN IP              | 10.0.0.254/24    |
| DHCP range          | 10.0.0.100–200   |
| Management protocol | HTTPS            |
| Outbound NAT        | Automatic        |
| Routed IPv6         | Disabled         |

### Security Configuration

- Changed default administrative credentials.
- Retained HTTPS for management access.
- Generated a self-signed certificate.
- Reserved a consistent WAN IP address.
- Restricted unauthorised access to private networks.
- Established IP-restricted management access.

## Network Architecture

```mermaid
flowchart TD
    Internet[Internet]
    Router[Home Router]
    Home[Home Network<br/>192.168.x.0/24]
    Bridge0[vmbr0 - Management Bridge]
    PVE[Proxmox Management]
    WAN[OPNsense WAN]
    FW[OPNsense Firewall]
    LAN[OPNsense LAN<br/>10.0.0.254]
    Bridge1[vmbr1 - Isolated Bridge]
    TestVM[Temporary Test VM]

    Internet --- Router
    Router --- Home
    Home --- Bridge0
    Bridge0 --- PVE
    Bridge0 --- WAN
    WAN --- FW
    FW --- LAN
    LAN --- Bridge1
    Bridge1 --- TestVM
```

## Firewall Aliases

| Alias            | Content        | Purpose                      |
| ---------------- | -------------- | ---------------------------- |
| HOME_NETWORK     | 192.168.x.0/24 | Home and management network  |
| PRIVATE_NETWORKS | 10.0.0.0/8     | RFC1918 private network      |
| PRIVATE_NETWORKS | 172.16.0.0/12  | RFC1918 private network      |
| PRIVATE_NETWORKS | 192.168.0.0/16 | RFC1918 private network      |
| ADMIN_PC         | Withheld       | Authorised management device |

Aliases were implemented to improve firewall rule readability, consistency and maintainability.

## LAN Firewall Configuration

### Firewall Rules

Rules are evaluated in the following order.

|Priority|Action|Protocol|Source|Destination|Port|
|---|---|---|---|---|---|
|1|Pass|TCP/UDP|LAN net|LAN address|53|
|2|Pass|ICMP|LAN net|LAN address|N/A|
|3|Block|IPv4 Any|LAN net|PRIVATE_NETWORKS|Any|
|4|Pass|IPv4 Any|LAN net|Any|Any|

Automatic DHCP and anti-lockout rules are retained.

### Firewall Policy

|Traffic|Policy|
|---|---|
|Lab to internet|Allow|
|Lab to home network|Block|
|Lab to Proxmox management|Block|
|Lab to unauthorised private networks|Block|
|Lab to OPNsense DNS|Allow|
|Lab to gateway ICMP|Allow|
|Routed IPv6 traffic|Block|

The firewall implements an allow-by-exception approach for routed private network access while maintaining general outbound IPv4 internet connectivity.

Devices within the same Layer 2 network can communicate directly without traversing the firewall.

## Controlled Management Access

An IP-restricted WAN firewall rule was implemented to permit management access from an authorised workstation.

### WAN Firewall Rule

|Setting|Value|
|---|---|
|Action|Pass|
|Quick|Enabled|
|Direction|In|
|IP version|IPv4|
|Protocol|TCP|
|Source|ADMIN_PC|
|Source port|Any|
|Destination|WAN address|
|Destination port|HTTPS (443)|
|Gateway|Default|
|Reply-to|Disabled|
|Logging|Enabled|

WAN private network blocking was disabled because OPNsense operates behind an existing private network router.

### Management Security

- HTTPS management restricted to an authorised source IP.
- Unauthorised home devices blocked from WAN management access.
- LAN management retained as a recovery option.
- No public HTTPS port forwarding configured.
- Future migration to VPN-based management access considered.

Source IP restrictions provide network-level access control but are not a replacement for strong administrative authentication.

## Verification and Testing

### Network Connectivity

|Test|Result|
|---|---|
|DHCP address allocation|PASS|
|Gateway connectivity|PASS|
|Correct default gateway|PASS|
|Internet connectivity|PASS|
|DNS resolution|PASS|
|HTTP connectivity|PASS|
|HTTPS connectivity|PASS|
|Package repository access|PASS|
|WAN DHCP reservation|PASS|

### Network Security

|Test|Result|
|---|---|
|Lab-to-home restrictions|PASS|
|Proxmox management restrictions|PASS|
|Private network restrictions|PASS|
|IPv6 restrictions|PASS|
|Authorised WAN management access|PASS|
|Unauthorised WAN management restrictions|PASS|
|LAN management access|PASS|
|Internet access following firewall hardening|PASS|

All reported verification tests were completed successfully.

## Troubleshooting Records

### Incident 001 — Firewall Restrictions Ineffective

**Category:** Network security / Firewall administration

**Symptoms:**

- Lab devices could access the home router.
- Lab devices could communicate with the Proxmox management interface.
- The intended firewall restriction was ineffective.

**Investigation:**

- Reviewed firewall aliases.
- Reviewed LAN firewall rules.
- Examined firewall rule priority.
- Repeated network connectivity tests.

**Root Cause:**

The default LAN allow rule was positioned above the private network block rule. Traffic matched the allow rule before reaching the intended restriction.

**Resolution:**

Moved the block rule above the default allow rule and applied the configuration.

**Outcome:**

- Home network access blocked.

- Proxmox management access blocked.

- Internet connectivity remained operational.

**Lessons Learned:**

- Firewall rule order directly affects traffic filtering.

- Quick firewall rules are evaluated on a first-match basis.

- Network segmentation alone does not guarantee network isolation.

---

### Incident 002 — OPNsense WAN Management Failure

**Category:** Network connectivity / Routing / Remote administration

**Symptoms:**

- OPNsense Web GUI inaccessible from the authorised management workstation.

- TCP port 443 was reachable.

- Firewall logs confirmed permitted traffic.

- TLS connections were reset.

- LAN management remained operational.

**Investigation:**

Tested TCP connectivity using PowerShell:

```
Test-NetConnection -ComputerName <FIREWALL_WAN_IP> -Port 443
```

Tested HTTPS connectivity:

```
curl.exe -vk https://<FIREWALL_WAN_IP>
```

Verified the firewall's web service was listening:

```
sockstat -4 -l | grep ':443'
```

Reviewed:

- WAN firewall rules.

- Firewall live logs.

- HTTPS configuration.

- Web service interface bindings.

- WAN return-routing behaviour.

**Root Cause:**

Automatic WAN reply-to behaviour was identified as the cause of the management connection failure. Disabling it resolved the issue, consistent with incorrect return routing.

**Resolution:**

Disabled reply-to on the specific authorised WAN management firewall rule.

**Outcome:**

- HTTPS management access restored.

- Existing firewall restrictions remained operational.

- No global firewall settings needed to be weakened.

**Lessons Learned:**

- Successful TCP connectivity does not guarantee application-level connectivity.

- Permitted firewall traffic can still encounter routing problems.

- Return-path behaviour is an important troubleshooting consideration.

- Targeted configuration changes are preferable to unnecessary global changes.

## Phase 2 Planning — Approved Network Architecture

Due to hardware resource limitations, Windows workloads will be hosted on a separate physical workstation using Hyper-V.

The WreckLab Proxmox host will remain responsible for centralised network infrastructure.

### Infrastructure Allocation

|Component|Hosting platform|
|---|---|
|OPNsense firewall|Proxmox|
|WireGuard VPN endpoint|OPNsense|
|VPN gateway VM|Hyper-V|
|Windows Server|Hyper-V|
|Windows 11 client|Hyper-V|
|Active Directory|Windows Server|
|DNS|Windows Server|
|DHCP|OPNsense and future Windows DHCP deployment|

### Network Addressing

| Network             | Subnet         | Status      |
| ------------------- | -------------- | ----------- |
| Home and management | 192.168.x.0/24 | Operational |
| Proxmox lab LAN     | 10.0.0.0/24    | Operational |
| WireGuard tunnel    | 10.0.1.0/24    | Planned     |
| Hyper-V lab LAN     | 10.0.2.0/24    | Planned     |

### Planned Device Addressing

|Device|IP address|
|---|---|
|OPNsense WireGuard|10.0.1.1|
|Hyper-V VPN gateway tunnel|10.0.1.2|
|Hyper-V VPN gateway LAN|10.0.2.254|
|Domain Controller (DC01)|10.0.2.10|
|Windows client (CL01)|10.0.2.100|

### Planned Hyper-V Switches

| Switch       | Type     | Purpose                          |
| ------------ | -------- | -------------------------------- |
| WreckLab-WAN | External | VPN gateway uplink               |
| WreckLab-LAN | Private  | Isolated Windows lab environment |

### Proposed Network Topology

```mermaid
flowchart TD
    Internet[Internet]
    Home[Home Network]

    Internet --- Home

    subgraph Proxmox[WreckLab - Proxmox]
        FW[OPNsense Firewall]
        WG1[WireGuard Endpoint<br/>10.0.1.1]
        LAN1[Proxmox Lab LAN<br/>10.0.0.0/24]
        FW --- WG1
        FW --- LAN1
    end

    subgraph HyperV[Workstation - Hyper-V]
        EXT[External Virtual Switch]
        VPN[VPN Gateway VM]
        WG2[WireGuard Peer<br/>10.0.1.2]
        PRIV[Private Virtual Switch<br/>10.0.2.0/24]
        DC[DC01 - Windows Server]
        CL[CL01 - Windows 11]

        EXT --- VPN
        VPN --- WG2
        VPN --- PRIV
        PRIV --- DC
        PRIV --- CL
    end

    Home --- FW
    Home --- EXT
    WG1 <-. WireGuard Tunnel .-> WG2
```

A lightweight VPN gateway VM will establish a site-to-site WireGuard tunnel with OPNsense.

Windows workloads will connect exclusively to the private virtual switch. Outbound internet traffic will be routed through OPNsense.

The implementation will include safeguards against:

- Direct access to the home network.

- Unauthorised inter-network communication.

- VPN tunnel bypass.

- Traffic leakage during VPN failure.

This architecture has been approved but has not yet been deployed or tested.

## 11. Skills Developed

- Proxmox administration

- Virtual network configuration

- Network segmentation

- Network isolation

- IPv4 addressing

- Subnetting and CIDR notation

- OPNsense administration

- Firewall rule configuration

- Firewall rule prioritisation

- Firewall aliases

- Stateful firewall concepts

- Network Address Translation

- DHCP administration

- DHCP reservations

- DNS troubleshooting

- TCP connectivity testing

- HTTPS troubleshooting

- Return-routing troubleshooting

- Firewall log analysis

- Controlled remote administration

- Infrastructure resource planning

- Network architecture design

- Technical documentation

## Project Status

### Completed

- Proxmox management network configuration

- Isolated lab network configuration

- OPNsense deployment

- WAN and LAN configuration

- DHCP configuration

- Internet connectivity verification

- Firewall hardening

- Private network restrictions

- IPv6 restrictions

- WAN DHCP reservation

- Controlled management access

- WireGuard network planning

- Hyper-V network planning

### Remaining

- [ ] Store network and firewall documentation.
- [ ] Export and securely store OPNsense configuration backup.
- [ ] Shut down and retain the temporary test VM.

## Next Phase

Phase 2 will focus on implementing the distributed lab architecture and deploying core Windows domain infrastructure.

Planned objectives:

- WireGuard deployment

- Hyper-V virtual networking

- Site-to-site VPN configuration

- Routing and firewall integration

- Network isolation verification

- Windows Server deployment

- Active Directory Domain Services

- DNS configuration

- Windows client deployment

- Domain joining

- Group Policy administration

---
