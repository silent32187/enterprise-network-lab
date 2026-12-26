# Enterprise Network Lab (Cisco Packet Tracer)

A simulated company network with separate departments, guest Wi-Fi and CCTV. Each security rule was tested before and after it was applied.

![Topology](screenshots/topology.png)

## Devices

| Device | Model | Role |
|---|---|---|
| CORE1 | Cisco 3650 (Layer 3) | Routes between VLANs and applies the ACLs |
| ACC1 | Cisco 2960 (Layer 2) | Access switch for Admin, IT and CCTV |
| ACC2 | Cisco 2960 (Layer 2) | Access switch for Sales and the guest access point |
| AP GUEST | Access point | Guest Wi-Fi with WPA2-PSK |
| CCTV Server, CAM-1 | Server and webcam | Camera monitoring |

## VLANs and addressing

| VLAN | Name | Network | Gateway (CORE1) |
|---|---|---|---|
| 10 | ADMIN | 10.10.10.0/24 | 10.10.10.2 |
| 20 | IT | 10.10.20.0/24 | 10.10.20.2 |
| 30 | SALES | 10.10.30.0/24 | 10.10.30.2 |
| 50 | GUEST | 10.10.50.0/24 | 10.10.50.2 |
| 60 | CCTV | 10.10.60.0/24 | 10.10.60.2 |

## 1. VLANs and inter-VLAN routing

Each department has its own VLAN. Before routing was added, PCs in different VLANs could not reach each other. CORE1 now routes between them.

| | |
|---|---|
| VLANs on ACC1 | ![ACC1 VLANs](screenshots/20-acc1-vlan60-cctv.png) |
| Different VLANs, no routing: blocked | ![VLAN isolation](screenshots/02-vlan-isolation.png) |
| CORE1 routing table | ![Routes](screenshots/21-core1-routes-with-cctv.png) |
| Admin to IT through CORE1 | ![Ping and tracert](screenshots/07-inter-vlan-ping-tracert.png) |
| Sales to IT and Admin | ![Sales ping](screenshots/09-sales-to-it-and-admin.png) |

## 2. SSH management on ACC1

ACC1 is managed over SSH only, with a local user and a 2048-bit RSA key. Its management IP is in the IT VLAN.

![SSH from IT](screenshots/03-ssh-from-it.png)

## 3. Restricted trunk

**Problem:** someone with access to ACC2 could move their port into the IT VLAN and join it directly.

**Fix:** the trunk to ACC2 only carries the VLANs that floor needs.

```
interface GigabitEthernet1/0/2
 switchport mode trunk
 switchport trunk allowed vlan 30,50
```

| | |
|---|---|
| All VLANs allowed: the PC joins VLAN 20 directly (TTL 128, no router in between) | ![Attack works](screenshots/12-vlan20-attack-without-lock.png) |
| Restricted trunk: blocked | ![Attack blocked](screenshots/11-vlan20-attack-blocked.png) |
| Allowed VLANs on the trunk | ![Trunk](screenshots/14-trunk-allowed-30-50.png) |

## 4. Guest Wi-Fi

**Problem:** visitors need Wi-Fi, but a phone on the guest network could reach the IT PC.

**Fix:** an extended ACL on the guest VLAN gateway.

```
ip access-list extended GUEST-BLOCK
 deny ip any 10.10.10.0 0.0.0.255
 deny ip any 10.10.20.0 0.0.0.255
 deny ip any 10.10.30.0 0.0.0.255
 permit ip any any
!
interface Vlan50
 ip access-group GUEST-BLOCK in
```

| | |
|---|---|
| Before: guest reaches IT | ![Before](screenshots/16-guest-to-it-before-acl.png) |
| After: guest is blocked from IT, its gateway still answers | ![After](screenshots/18-guest-to-it-after-acl.png) |
| Sales still reaches IT | ![Sales](screenshots/19-sales-to-it-after-acl.png) |

## 5. CCTV

**Problem:** the camera page was open to guests.

**Fix:** an ACL on the CCTV VLAN that only permits IT. Everything else is dropped by the implicit deny.

```
ip access-list extended CCTV-ONLY-IT
 permit ip 10.10.20.0 0.0.0.255 any
!
interface Vlan60
 ip access-group CCTV-ONLY-IT out
```

| | |
|---|---|
| Live camera view from IT | ![Live view](screenshots/22-cctv-live-view-from-it.png) |
| Before: guest opens the CCTV login | ![Before](screenshots/23-guest-opens-cctv-before-acl.png) |
| After: guest blocked | ![Guest blocked](screenshots/24-guest-cctv-blocked-after-acl.png) |
| After: Sales blocked | ![Sales blocked](screenshots/25-sales-cctv-blocked-after-acl.png) |
| After: IT still allowed | ![IT allowed](screenshots/26-it-cctv-allowed-after-acl.png) |

## Open the lab

Open `enterprise-network-lab.pkt` in Cisco Packet Tracer. All passwords in the file are lab-only values.


### Known issue: ACLs must be applied again after opening

Packet Tracer 9.0.0 does not save `ip access-group` on VLAN interfaces. The command works when it is entered, but it never appears in `show running-config`, so it is lost when the file is reopened. The access lists themselves are saved.

After opening the lab, enter this on CORE1:

```
enable
configure terminal
interface vlan 50
 ip access-group GUEST-BLOCK in
interface vlan 60
 ip access-group CCTV-ONLY-IT out
end
```

To check it, ping `10.10.20.12` from PHONE GUEST. The ping should be blocked.
