# Enterprise Network Lab (Cisco Packet Tracer)

A simulated company network with separate departments, guest Wi-Fi, CCTV and a separate network for managing the switches. Each security rule was tested before and after it was applied.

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
| 99 | MANAGEMENT | 10.10.99.0/24 | 10.10.99.2 |
| 999 | UNUSED | none | none |

Switch addresses in VLAN 99: ACC1 is `10.10.99.11` and ACC2 is `10.10.99.12`.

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

ACC1 is managed over SSH only, with a local user and a 2048-bit RSA key. Its management IP was first in the IT VLAN, as shown here, and was later moved to VLAN 99 (section 6).

![SSH from IT](screenshots/03-ssh-from-it.png)

## 3. Restricted trunk

**Problem:** someone with access to ACC2 could move their port into the IT VLAN and join it directly.

**Fix:** the trunk to ACC2 only carries the VLANs that floor needs.

```
interface GigabitEthernet1/0/2
 switchport mode trunk
 switchport trunk allowed vlan 30,50
```

VLAN 99 was added to this list later, so ACC2 can be managed (section 6).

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

## 6. Switch login for IT only

**Problem:** a Sales PC could open the login of ACC1 over SSH. CORE1 and ACC2 had no SSH and no enable password.

**Fix:** SSH version 2 with local users and an enable secret on all three switches, and a standard ACL on the login lines. The ACL is on the VTY lines instead of a VLAN interface, so it only filters logins, on every IP address the switch has.

```
ip access-list standard ONLY-IT
 permit 10.10.20.0 0.0.0.255
!
line vty 0 15
 access-class ONLY-IT in
 login local
 transport input ssh
```

CORE1 is stricter and only permits PC IT (`10.10.20.12`).

ACC1 and ACC2 have their management IP in VLAN 99, which has no PCs in it. Each one uses CORE1 (`10.10.99.2`) as its default gateway, so IT can reach it from another VLAN. The trunk to ACC2 now allows VLANs 30, 50 and 99.

| | |
|---|---|
| Before: Sales logs in to ACC1 | ![Before](screenshots/28-sales-ssh-to-acc1-before-acl.png) |
| After: Admin is refused by ACC1 | ![Admin refused](screenshots/29-admin-ssh-refused-after-acl.png) |
| After: Sales is refused by ACC1 and ACC2 | ![Sales refused](screenshots/41-sales-ssh-refused-on-both.png) |
| PC IT logs in to CORE1 | ![IT to CORE1](screenshots/33-it-ssh-to-core1.png) |
| PC IT 2 is refused by CORE1 | ![IT 2 refused](screenshots/34-it2-ssh-to-core1-refused.png) |
| VLAN 99 allowed on the trunk to ACC2 | ![Trunk](screenshots/35-core1-trunk-vlan99.png) |
| PC IT logs in to ACC2 in VLAN 99 | ![IT to ACC2](screenshots/37-it-ssh-to-acc2.png) |
| ACC1 in VLAN 99: refused from ACC2, allowed from PC IT | ![IT to ACC1](screenshots/40-it-ssh-to-acc1-vlan99.png) |

## 7. Locked switch ports

**Problem:** the empty ports on ACC1 and ACC2 were on, so anyone could plug in a device. The used ports accepted any device too: a visitor laptop on the Sales cable reached the Admin PC.

**Fix:** all 42 empty ports are shut down (20 on ACC1, 22 on ACC2). The ports with a PC, server or camera use port security: each one learns the MAC address of its device and shuts down if another device is connected.

```
interface range FastEthernet0/1 - 5
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 switchport port-security
```

The guest access point port does not use port security, because many phones connect through it. Port security does not stop someone who copies the MAC address of an allowed device.

| | |
|---|---|
| Before: empty ports on ACC1 are on | ![ACC1 before](screenshots/42-acc1-empty-ports-before.png) |
| After: empty ports on ACC1 are disabled | ![ACC1 after](screenshots/43-acc1-empty-ports-disabled.png) |
| After: empty ports on ACC2 are disabled | ![ACC2 after](screenshots/45-acc2-empty-ports-disabled.png) |
| Before: the visitor laptop on the Sales port reaches Admin | ![Visitor gets in](screenshots/46-visitor-gets-in-before-port-security.png) |
| ACC2 learns the MAC address of PC SALES | ![Learned MAC](screenshots/47-acc2-port-security-learned-sales.png) |
| After: the same laptop is blocked and the port goes down | ![Visitor blocked](screenshots/48-visitor-blocked-port-red.png) |
| ACC2 logs the MAC address of the visitor laptop | ![Violation log](screenshots/49-acc2-violation-log.png) |
| The port is in secure-shutdown | ![Secure shutdown](screenshots/50-acc2-port-secure-shutdown.png) |
| The port is opened again with `shutdown` and `no shutdown` | ![Port reopened](screenshots/51-acc2-port-reopened.png) |
| PC SALES works again | ![Sales works](screenshots/52-sales-works-after-port-reopened.png) |
| All five used ports on ACC1 are protected | ![ACC1 port security](screenshots/53-acc1-port-security-all-ports.png) |

### Native VLAN

Untagged traffic on the trunks went to VLAN 1, the default. The native VLAN is now 999 on both ends of both trunks. No device uses VLAN 999 and it has no gateway.

```
switchport trunk native vlan 999
```

| | |
|---|---|
| The mismatch warning stops when both ends match | ![Mismatch fixed](screenshots/54-core1-native-vlan-fixed.png) |
| Both trunks use native VLAN 999 | ![Trunks](screenshots/55-core1-trunks-native-999.png) |
| Sales still reaches Admin across both trunks | ![Sales ping](screenshots/56-sales-works-after-native-vlan.png) |

## 8. DHCP

**Problem:** the IP address, mask and gateway of every PC were typed in by hand, which is slow and can lead to mistakes or duplicate addresses.

**Fix:** CORE1 is now the DHCP server for the Admin, IT, Sales and Guest VLANs, with one pool for each. CORE1 already has an address in every VLAN, so it picks the pool that matches the VLAN the request came from.

```
ip dhcp excluded-address 10.10.30.1 10.10.30.10
!
ip dhcp pool SALES
 network 10.10.30.0 255.255.255.0
 default-router 10.10.30.2
```

The other pools use the same commands with their own network. The first 10 addresses of each network are reserved.

PC IT keeps its fixed address, because CORE1 only accepts SSH from `10.10.20.12` (section 6). That address is excluded from the IT pool, so no other device can get it. The switches and the CCTV devices are not in a pool either.

```
ip dhcp excluded-address 10.10.20.12
```

| | |
|---|---|
| Before: the address of PC SALES is typed in | ![Static](screenshots/57-sales-static-before-dhcp.png) |
| The Sales pool on CORE1 | ![Sales pool](screenshots/58-core1-dhcp-pool-sales.png) |
| After: PC SALES gets its address from CORE1 | ![Sales address](screenshots/59-sales-dhcp-address.png) |
| The gateway comes from CORE1 too | ![Sales gateway](screenshots/60-sales-dhcp-gateway.png) |
| CORE1 lists the address and the MAC address of PC SALES | ![Sales binding](screenshots/61-core1-dhcp-binding-sales.png) |
| Sales still reaches IT | ![Sales ping](screenshots/62-sales-dhcp-ping-it.png) |
| The Admin pool | ![Admin pool](screenshots/63-core1-dhcp-pool-admin.png) |
| PC ADMIN gets its address | ![Admin address](screenshots/64-admin-dhcp-address.png) |
| PC ADMIN gets its gateway | ![Admin gateway](screenshots/65-admin-dhcp-gateway.png) |
| The IT pool, without the address of PC IT | ![IT pool](screenshots/66-core1-dhcp-pool-it.png) |
| PC IT 2 gets its address | ![IT 2 address](screenshots/67-it2-dhcp-address.png) |
| PC IT 2 gets its gateway | ![IT 2 gateway](screenshots/68-it2-dhcp-gateway.png) |
| The Guest pool, with the ACLs applied again | ![Guest pool](screenshots/69-core1-dhcp-pool-guest.png) |
| PHONE GUEST gets its address over Wi-Fi | ![Phone address](screenshots/70-guest-phone-dhcp-address.png) |
| All four devices on CORE1 | ![All bindings](screenshots/71-core1-dhcp-binding-all.png) |
| The guest is still blocked from IT | ![Guest blocked](screenshots/72-guest-dhcp-still-blocked.png) |

## Open the lab

Open `enterprise-network-lab.pkt` in Cisco Packet Tracer. The switches ask for these passwords. They are simple, lab-only values and are not used anywhere else.

| Login on CORE1, ACC1 and ACC2 | Username | Password |
|---|---|---|
| `enable` | none | `123456` |
| SSH, from PC IT | `admin` | `123456` |


### Known issue: ACLs must be applied again after opening

Packet Tracer 9.0.0 does not save `ip access-group` on VLAN interfaces. The command works when it is entered, but it never appears in `show running-config`, so it is lost when the file is reopened. The access lists themselves are saved.

After opening the lab, enter this on CORE1. The password for `enable` is in the table above.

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
