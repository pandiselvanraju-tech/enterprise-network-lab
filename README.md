# Enterprise Network Lab

## About This Project
I built and configured an enterprise network lab in **Cisco Packet Tracer** to practice real-world routing, switching, and network security concepts. The lab connects a main office (HQ) with two separate departments (IT and HR) to a remote branch/web server over a WAN link.

<img width="1710" height="1107" alt="network screenshot file at 01 12 03" src="https://github.com/user-attachments/assets/97a452a0-ecae-4610-bdab-36e6e854bbc9" />


## What I Configured
* **VLANs & Trunking (802.1Q):** Created **VLAN 10 (IT)** and **VLAN 20 (HR)** on the switch (`SW1`) to keep department traffic separate, and configured `GigabitEthernet0/1` as an 802.1Q trunk port to the HQ router.
* **Inter-VLAN Routing:** Set up Router-on-a-Stick on `R1-HQ` using subinterfaces (`G0/0.10` and `G0/0.20`) so each VLAN has its own default gateway.
* **DHCP:** Configured `R1-HQ` to automatically assign IP addresses to the IT and HR PCs while excluding the gateway IPs.
* **OSPF Routing:** Enabled single-area OSPF (`Area 0`) on both `R1-HQ` and `R2-BRANCH` so all networks can dynamically learn routes and communicate.
* **Firewall Rule (Extended ACL):** Applied an Extended Access Control List (`ACL 101`) on the HR subinterface (`G0/0.20`) to block HR (`192.168.20.0/24`) from accessing the IT network (`192.168.10.0/24`), while still allowing HR to reach the external server.

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Role |
| :--- | :--- | :--- | :--- | :--- |
| **R1-HQ** | `G0/0.10` | `192.168.10.1` | `255.255.255.0` | VLAN 10 (IT) Gateway |
| **R1-HQ** | `G0/0.20` | `192.168.20.1` | `255.255.255.0` | VLAN 20 (HR) Gateway |
| **R1-HQ** | `G0/1` | `10.0.0.1` | `255.255.255.252` | WAN Link to Branch |
| **R2-BRANCH** | `G0/1` | `10.0.0.2` | `255.255.255.252` | WAN Link to HQ |
| **R2-BRANCH** | `G0/0` | `203.0.113.1` | `255.255.255.0` | Branch/Server Gateway |
| **Server0** | `FastEthernet0` | `203.0.113.10` | `255.255.255.0` | Remote Web Server |
| **PC1 (IT)** | `FastEthernet0` | `192.168.10.2` (DHCP) | `255.255.255.0` | IT Workstation |
| **PC0 (HR)** | `FastEthernet0` | `192.168.20.2` (DHCP) | `255.255.255.0` | HR Workstation |

## How I Tested & Verified It
* **DHCP Check:** Verified that both `PC1` (`192.168.10.2`) and `PC0` (`192.168.20.2`) pulled their IP addresses automatically from `R1-HQ`.
* **Connectivity Test:** Pinged `Server0` (`203.0.113.10`) from `PC1` (`192.168.10.2`) and confirmed successful replies across OSPF.
* **Security Test:** Pinged `PC1` (`192.168.10.2`) from `PC0` (`192.168.20.2`) and confirmed `Destination host unreachable`, verifying that my ACL blocks HR from reaching IT.

## Files Included
* `Enterprise_Network_Lab.pkt` — Cisco Packet Tracer lab file
* `topology.png` — Screenshot of the network diagram
