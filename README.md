# CCNA Capstone Network Lab

A complete medium-sized enterprise network design and implementation built in **Cisco Packet Tracer** (`medium_business_topology.pkt`), covering core **CCNA 200-301** concepts across Layer 2 switching, Layer 3 routing, redundancy, wireless, IP services, and network security.

---

## Scenario Overview

- **Headquarters (HQ):** Redundant Layer 2/Layer 3 LAN with Multilayer Switches (HSRP + Rapid PVST+ + LACP), dedicated Server Farm (DNS, Web, Syslog, NTP, AAA), and Wireless LAN Controller (WLC) with Lightweight APs.
- **Branch Office:** Single-router site using Router-on-a-Stick (ROAS), connected to HQ via a private WAN link and to the ISP via a backup link.
- **ISP (Simulated):** External router and public web/DNS server used to verify NAT/PAT, static NAT, and Internet reachability.

---

## Topology

![Network Topology](./topology.png)

_Topology file:_ [`medium_business_topology.pkt`](./medium_business_topology.pkt)

---

## VLSM Addressing Plan

### 1. Headquarters (HQ) — Base Block: `10.10.0.0/23`

> **Gateway Convention (HSRP):** Each HQ VLAN reserves **+3 IPs** for redundancy:
> - **1st usable IP** → HSRP Virtual IP (Default Gateway)
> - **2nd usable IP** → `HQ-MLS1` SVI
> - **3rd usable IP** → `HQ-MLS2` SVI

| VLAN | Name | Hosts Required (+HSRP) | Network Address | Subnet Mask | Usable Host Range | Broadcast Address |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **50** | `GUEST_WIFI` | 110 (+3 = 113) | `10.10.0.0/25` | `255.255.255.128` | `10.10.0.1` – `10.10.0.126` | `10.10.0.127` |
| **20** | `SALES` | 55 (+3 = 58) | `10.10.0.128/26` | `255.255.255.192` | `10.10.0.129` – `10.10.0.190` | `10.10.0.191` |
| **60** | `VOICE` | 45 (+3 = 48) | `10.10.0.192/26` | `255.255.255.192` | `10.10.0.193` – `10.10.0.254` | `10.10.0.255` |
| **30** | `HR_FINANCE` | 25 (+3 = 28) | `10.10.1.0/27` | `255.255.255.224` | `10.10.1.1` – `10.10.1.30` | `10.10.1.31` |
| **10** | `IT_ADMIN` | 10 (+3 = 13) | `10.10.1.32/28` | `255.255.255.240` | `10.10.1.33` – `10.10.1.46` | `10.10.1.47` |
| **40** | `SERVERS` | 10 (+3 = 13) | `10.10.1.48/28` | `255.255.255.240` | `10.10.1.49` – `10.10.1.62` | `10.10.1.63` |
| **99** | `MGMT` | 10 (+3 = 13) | `10.10.1.64/28` | `255.255.255.240` | `10.10.1.65` – `10.10.1.78` | `10.10.1.79` |
| **P2P** | `HQ-R1 ↔ HQ-MLS1` | 2 | `10.10.1.80/30` | `255.255.255.252` | `10.10.1.81` – `10.10.1.82` | `10.10.1.83` |
| **P2P** | `HQ-R1 ↔ HQ-MLS2` | 2 | `10.10.1.84/30` | `255.255.255.252` | `10.10.1.85` – `10.10.1.86` | `10.10.1.87` |
| **999** | `BLACKHOLE` | — | _Unused / Native VLAN_ | — | — | — |

---

### 2. Branch Office — Base Block: `10.20.0.0/24`

> **Gateway Convention (ROAS):** Each Branch VLAN reserves **+1 IP** (the **1st usable IP**) for the `BR-R1` subinterface.

| VLAN | Name | Hosts Required (+ROAS) | Network Address | Subnet Mask | Usable Host Range | Broadcast Address |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **110** | `BR_USERS` | 50 (+1 = 51) | `10.20.0.0/26` | `255.255.255.192` | `10.20.0.1` – `10.20.0.62` | `10.20.0.63` |
| **120** | `BR_WIFI_GUEST` | 25 (+1 = 26) | `10.20.0.64/27` | `255.255.255.224` | `10.20.0.65` – `10.20.0.94` | `10.20.0.95` |
| **130** | `BR_VOICE` | 20 (+1 = 21) | `10.20.0.96/27` | `255.255.255.224` | `10.20.0.97` – `10.20.0.126` | `10.20.0.127` |
| **199** | `BR_MGMT` | 5 (+1 = 6) | `10.20.0.128/29` | `255.255.255.248` | `10.20.0.129` – `10.20.0.134` | `10.20.0.135` |

---

### 3. WAN Links

| Link | Base Block | Network Address | Subnet Mask | Usable Host Range | Broadcast Address |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `HQ-R1 ↔ BR-R1` (Private WAN) | `172.16.0.0/28` | `172.16.0.0/30` | `255.255.255.252` | `172.16.0.1` – `172.16.0.2` | `172.16.0.3` |
| `HQ-R1 ↔ ISP-R1` (Primary Internet) | `203.0.113.0/29` | `203.0.113.0/30` | `255.255.255.252` | `203.0.113.1` – `203.0.113.2` | `203.0.113.3` |
| `BR-R1 ↔ ISP-R1` (Backup Internet) | `203.0.113.0/29` | `203.0.113.4/30` | `255.255.255.252` | `203.0.113.5` – `203.0.113.6` | `203.0.113.7` |

---

## Access Switch Port Assignments

### `HQ-SW1`
| Ports | Mode | VLAN | Description |
| :--- | :--- | :--- | :--- |
| `Fa0/1 – Fa0/3` | Access | **VLAN 10** (`IT_ADMIN`) | IT Admin PCs |
| `Fa0/4 – Fa0/6` | Access + Voice | **VLAN 20** (`SALES`) + **Voice 60** | Sales PCs & IP Phones |
| `Fa0/7 – Fa0/9` | Access + Voice | **VLAN 30** (`HR_FINANCE`) + **Voice 60** | HR/Finance PCs & IP Phones |
| `Fa0/10 – Fa0/11` | Access | **VLAN 20** (`SALES`) | HQ Corporate Access Point (`AP-Corp`) |
| `Fa0/12 – Fa0/24` | Access (Shutdown) | **VLAN 999** (`BLACKHOLE`) | Unused ports |
| `Gig0/1` | Trunk | Allowed: `10,20,30,40,50,60,99` (Native `999`) | Uplink to `HQ-MLS1` |
| `Gig0/2` | Trunk | Allowed: `10,20,30,40,50,60,99` (Native `999`) | Uplink to `HQ-MLS2` |

### `HQ-SW2`
| Ports | Mode | VLAN | Description |
| :--- | :--- | :--- | :--- |
| `Fa0/1 – Fa0/5` | Access | **VLAN 40** (`SERVERS`) | Internal Servers (DNS, Web, Syslog/NTP, AAA) |
| `Fa0/6 – Fa0/7` | Access | **VLAN 20** (`SALES`) | Sales PCs |
| `Fa0/8 – Fa0/9` | Access | **VLAN 50** (`GUEST_WIFI`) | HQ Guest Access Point (`AP-Guest`) |
| `Fa0/10 – Fa0/24` | Access (Shutdown) | **VLAN 999** (`BLACKHOLE`) | Unused ports |
| `Gig0/1` | Trunk | Allowed: `10,20,30,40,50,60,99` (Native `999`) | Uplink to `HQ-MLS1` |
| `Gig0/2` | Trunk | Allowed: `10,20,30,40,50,60,99` (Native `999`) | Uplink to `HQ-MLS2` |

### `BR-SW1`
| Ports | Mode | VLAN | Description |
| :--- | :--- | :--- | :--- |
| `Fa0/1 – Fa0/4` | Access + Voice | **VLAN 110** (`BR_USERS`) + **Voice 130** | Branch PCs & IP Phones |
| `Fa0/5 – Fa0/6` | Access | **VLAN 120** (`BR_WIFI_GUEST`) | Branch Guest AP |
| `Fa0/7 – Fa0/24` | Access (Shutdown) | **VLAN 999** (`BLACKHOLE`) | Unused ports |
| `Gig0/1` | Trunk | Allowed: `110,120,130,199` (Native `999`) | Uplink to `BR-R1` (ROAS) |

---

## Multilayer Switches (`HQ-MLS1` & `HQ-MLS2`)

* **EtherChannel:** LACP (`Port-channel 1`, `mode active`) connecting `HQ-MLS1 ↔ HQ-MLS2` (802.1Q trunk, Native VLAN `999`, Allowed: `10,20,30,40,50,60,99`).
* **Spanning Tree (Rapid PVST+):**
  * `HQ-MLS1`: Root Primary for VLANs `10, 20, 30, 40` · Root Secondary for VLANs `50, 60, 99`
  * `HQ-MLS2`: Root Primary for VLANs `50, 60, 99` · Root Secondary for VLANs `10, 20, 30, 40`
* **Inter-VLAN Routing:** `ip routing` enabled on both MLSs, with HSRP v2 Active gateways aligned to the STP Root Bridge for each VLAN (`priority 110` + `preempt` on Active).

### SVI & HSRP Plan
| VLAN | Name | Subnet Mask | HSRP Virtual IP | `HQ-MLS1` SVI | `HQ-MLS2` SVI | Active Gateway / STP Root |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `IT_ADMIN` | `255.255.255.240` | `10.10.1.33` | `10.10.1.34` | `10.10.1.35` | `HQ-MLS1` |
| **20** | `SALES` | `255.255.255.192` | `10.10.0.129` | `10.10.0.130` | `10.10.0.131` | `HQ-MLS1` |
| **30** | `HR_FINANCE` | `255.255.255.224` | `10.10.1.1` | `10.10.1.2` | `10.10.1.3` | `HQ-MLS1` |
| **40** | `SERVERS` | `255.255.255.240` | `10.10.1.49` | `10.10.1.50` | `10.10.1.51` | `HQ-MLS1` |
| **50** | `GUEST_WIFI` | `255.255.255.128` | `10.10.0.1` | `10.10.0.2` | `10.10.0.3` | `HQ-MLS2` |
| **60** | `VOICE` | `255.255.255.192` | `10.10.0.193` | `10.10.0.194` | `10.10.0.195` | `HQ-MLS2` |
| **99** | `MGMT` | `255.255.255.240` | `10.10.1.65` | `10.10.1.66` | `10.10.1.67` | `HQ-MLS2` |

### Layer 3 Uplinks (`no switchport`)
| Device | Link | Interface IP | Subnet Mask |
| :--- | :--- | :--- | :--- |
| `HQ-MLS1` | `HQ-MLS1 ↔ HQ-R1` | `10.10.1.82` | `255.255.255.252` |
| `HQ-MLS2` | `HQ-MLS2 ↔ HQ-R1` | `10.10.1.86` | `255.255.255.252` |

---

## Routers & WAN Routing (`HQ-R1`, `BR-R1`, `ISP-R1`)

### Router Interface Plan
| Device | Link / Role | IP Address | Subnet Mask |
| :--- | :--- | :--- | :--- |
| `HQ-R1` | `HQ-R1 ↔ HQ-MLS1` | `10.10.1.81` | `255.255.255.252` |
| `HQ-R1` | `HQ-R1 ↔ HQ-MLS2` | `10.10.1.85` | `255.255.255.252` |
| `HQ-R1` | `HQ-R1 ↔ BR-R1` (Private WAN) | `172.16.0.1` | `255.255.255.252` |
| `HQ-R1` | `HQ-R1 ↔ ISP-R1` (Primary Internet) | `203.0.113.1` | `255.255.255.252` |
| `BR-R1` | `BR-R1 ↔ HQ-R1` (Private WAN) | `172.16.0.2` | `255.255.255.252` |
| `BR-R1` | `BR-R1 ↔ ISP-R1` (Backup Internet) | `203.0.113.5` | `255.255.255.252` |
| `ISP-R1` | `ISP-R1 ↔ HQ-R1` | `203.0.113.2` | `255.255.255.252` |
| `ISP-R1` | `ISP-R1 ↔ BR-R1` | `203.0.113.6` | `255.255.255.252` |
| `ISP-R1` | External Server LAN (`8.8.8.8/24`) | `8.8.8.1` | `255.255.255.0` |

### Branch Router-on-a-Stick (`BR-R1` Subinterfaces)
| Subinterface | Encapsulation | IP Address | Subnet Mask | VLAN Name |
| :--- | :--- | :--- | :--- | :--- |
| `.110` | `dot1Q 110` | `10.20.0.1` | `255.255.255.192` | `BR_USERS` |
| `.120` | `dot1Q 120` | `10.20.0.65` | `255.255.255.224` | `BR_WIFI_GUEST` |
| `.130` | `dot1Q 130` | `10.20.0.97` | `255.255.255.224` | `BR_VOICE` |
| `.199` | `dot1Q 199` | `10.20.0.129` | `255.255.255.248` | `BR_MGMT` |
| `.999` | `dot1Q 999 native` | — | — | `BLACKHOLE` (Native) |

### Routing & NAT Summary
* **OSPFv2 (Area 0):**
  * Manual Router IDs: `HQ-R1` (`1.1.1.1`), `HQ-MLS1` (`2.2.2.2`), `HQ-MLS2` (`3.3.3.3`), `BR-R1` (`4.4.4.4`).
  * `passive-interface default` on `HQ-MLS1`, `HQ-MLS2`, and `BR-R1` (allowing adjacencies only on routed links and `Vlan99` between MLSs).
  * `default-information originate` on `HQ-R1` to advertise the default Internet route to all internal devices.
* **Static & Backup Routing:**
  * `HQ-R1`: Primary default route `0.0.0.0/0` via `203.0.113.2` (`ISP-R1`).
  * `BR-R1`: Floating static backup default route `0.0.0.0/0` via `203.0.113.6` with **AD `120`** (activates automatically if the OSPF-learned default route via HQ fails).
* **PAT (NAT Overload):** Configured on both `HQ-R1` (for `10.0.0.0/8`) and `BR-R1` (for `10.20.0.0/24` on backup failover).

---

## IP Services & Server Farm (VLAN 40 — `10.10.1.48/28`)

All internal servers connect to `HQ-SW2` (`Fa0/1 – Fa0/4`) with Subnet Mask `255.255.255.240`, Default Gateway `10.10.1.49` (HSRP VIP), and DNS `10.10.1.52`.

| Server | Port (`HQ-SW2`) | Static IP | Services |
| :--- | :--- | :--- | :--- |
| `SRV-DNS-DHCP` | `Fa0/1` | `10.10.1.52` | Centralized DHCP (HQ & Branch pools) + DNS |
| `SRV-WEB` | `Fa0/2` | `10.10.1.53` | Internal HTTP Server (exposed externally via Static PAT) |
| `SRV-SYSLOG-NTP` | `Fa0/3` | `10.10.1.54` | Centralized Syslog + NTP Time Server |
| `SRV-AAA` | `Fa0/4` | `10.10.1.55` | RADIUS Server for WLC (`10.10.1.70`) WPA2-Enterprise |

### Key Service Configurations
* **DHCP & DHCP Relay:** Centralized pools configured for all HQ and Branch client VLANs (including WLC address option `10.10.1.70` in the `HQ_MGMT` pool for LAP discovery). `ip helper-address 10.10.1.52` configured on `HQ-MLS1`, `HQ-MLS2`, and `BR-R1`.
* **DNS:** A-records for `www.nova.com` → `10.10.1.53` and `www.external.com` → `8.8.8.8`.
* **Static PAT (Port Forwarding):** Configured on `HQ-R1` (`tcp 10.10.1.53:80` mapped to external interface `203.0.113.1:80`).
* **NTP & Syslog:** Internal network devices configured to synchronize time and forward `informational` logs with timestamps to `10.10.1.54`.

---

## Wireless (WLAN)

| Access Point | Location / Switch Port | SSID | VLAN | Security | DHCP Pool |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `AP-Corp` (`AP-PT`) | HQ (`HQ-SW1 Fa0/10`) | `Corp-WiFi` | **VLAN 20** (`SALES`) | WPA2-PSK (AES) | `HQ_SALES` (`10.10.0.132+`) |
| `AP-Guest` (`AP-PT`) | HQ (`HQ-SW2 Fa0/8`) | `Guest-WiFi` | **VLAN 50** (`GUEST_WIFI`) | WPA2-PSK (AES) | `HQ_GUEST` (`10.10.0.4+`) |
| `AP-Branch` (`AP-PT`) | Branch (`BR-SW1 Fa0/5`) | `Branch-Guest` | **VLAN 120** (`BR_WIFI_GUEST`) | WPA2-PSK (AES) | `BR_GUEST` (`10.20.0.66+`) |

> **Design Note (WLC-2504 Limitation in Packet Tracer):** An initial **WLC-2504 + Lightweight AP (CAPWAP)** architecture with dynamic VLAN interfaces (`vlan20_corp`, `vlan50_guest`) and **RADIUS** (`SRV-AAA`) authentication was configured and tested. Due to known **Cisco Packet Tracer 9.0.1** simulation bugs affecting WLC dynamic interface VLAN tagging and DHCP relay, the HQ wireless layer was transitioned to dedicated autonomous APs (`AP-PT`) mapped per VLAN to keep end-to-end DHCP, routing, and ACL testing reliable.

---

## Security (Layer 2 & Layer 3)

### Layer 2 Security (`HQ-SW1`, `HQ-SW2`, `BR-SW1`)
* **Port Security:** Enabled on PC/IP Phone access ports (`maximum 2`, `mac-address sticky`, `violation restrict`). Unused ports are shut down and assigned to `VLAN 999` (`BLACKHOLE`).
* **DHCP Snooping:** Enabled on client VLANs (`10,20,30,50,60,99` in HQ; `110,120,130,199` in Branch) with `no ip dhcp snooping information option` for relay compatibility. Only trunk uplinks and the `SRV-DNS-DHCP` port (`HQ-SW2 Fa0/1`) are configured as `trust`.
* **Dynamic ARP Inspection (DAI):** Enabled on DHCP-served VLANs (`10,20,30,50,60` in HQ; `110,120,130` in Branch), trusting only trunk uplinks to prevent ARP spoofing without disrupting static-IP servers.

### Layer 3 Security (ACLs & Device Hardening)
* **Device Hardening:** SSHv2 only (Telnet disabled), `enable secret`, `service password-encryption`, MOTD banners, and `no ip domain-lookup` across all internal devices.
* **Standard ACL (`SSH_ADMIN_ONLY`):** Applied `in` on VTY lines of all internal switches, MLSs, and routers — permits SSH strictly from `IT_ADMIN` (`10.10.1.32/28`) and denies/logs all other sources.
* **Extended ACL (`GUEST_ISOLATION` / `BR_GUEST_ISOLATION`):** Applied `in` on `Vlan50` (`HQ-MLS1` & `HQ-MLS2`) and `Gig0/0.120` (`BR-R1`) — allows DNS (`10.10.1.52:53`) and public Internet access while blocking all traffic to private RFC 1918 networks (`10.0.0.0/8`, `172.16.0.0/12`).
* **Extended ACL (`SALES_POLICY`):** Applied `in` on `Vlan20` (`HQ-MLS1` & `HQ-MLS2`) — blocks `SALES` (`10.10.0.128/26`) from accessing `HR_FINANCE` (`10.10.1.0/27`) while permitting access to servers and Internet.

---

## Device Credentials & SSH (Lab Only)

* **IP Domain Name:** `nova.com`
* **SSH Username:** `Admin01`
* **SSH Password:** `Admin01Pa55`

| Device | Enable Secret |
| :--- | :--- |
| `HQ-SW1` | `hq1pa55` |
| `HQ-SW2` | `hq2pa55` |
| `BR-SW1` | `br1pa55` |
| `HQ-R1` | `hq1pa55` |
| `BR-R1` | `br1pa55` |

---

## Implementation Checklist

- [x] Network design & VLSM addressing plan
- [x] **Layer 2 Switching:** VLANs, 802.1Q Trunks (custom Native VLAN, DTP disabled), LACP EtherChannel, Rapid PVST+ (Primary/Secondary Root), PortFast & BPDU Guard
- [x] **Inter-VLAN Routing & FHRP:** SVIs + HSRP in HQ; Router-on-a-Stick (ROAS) in Branch
- [x] **Routing:** OSPFv2 (Area 0, manual Router IDs, `passive-interface`, `default-information originate`) + Static / Floating Static default routes
- [x] **IP Services:** DHCP + DHCP Relay (`ip helper-address`), PAT (NAT Overload), Static PAT (Port Forwarding) for internal Web server, DNS, NTP, Syslog, RADIUS (`SRV-AAA`)
- [x] **Wireless (WLAN):** Segmented Wi-Fi (`Corp-WiFi`, `Guest-WiFi`, `Branch-Guest` with WPA2-PSK AES) mapped to dedicated VLANs
- [x] **Security (L2 & L3):** SSHv2, encrypted passwords, Port Security, DHCP Snooping, Dynamic ARP Inspection (DAI), Standard & Extended ACLs
- [x] **Verification & Documentation:** Exported device running configurations to [`configs/`](./configs/) and added final topology diagram ([`topology.png`](./topology.png))
