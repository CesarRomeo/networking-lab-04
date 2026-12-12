# R3 – Device Configuration

| Parameter | Value |
| --- | --- |
| Model | Cisco 2911 |
| Role | Backup transit router |
| Router ID | `3.3.3.3` |
| Routing protocol | OSPFv2 |
| OSPF area | 0 |

Both transit interfaces have an explicit OSPF cost of 10. Gi0/2 is labeled unused, but no explicit `shutdown` appears in the supplied running configuration.

## Running configuration

Sanitized Cisco Packet Tracer snapshot, captured before the failover test. Credential hashes and hardware identifiers are omitted. For documentation only, not a restoration script.

```cisco
! Sanitized running-config snapshot from Cisco Packet Tracer.
! Credential hashes and hardware identifiers omitted for public sharing.
! Documentation only; not a ready-to-paste restoration script.
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname R3
!
! enable secret omitted
!
ip cef
no ipv6 cef
!
! username admin privilege 15 secret omitted
!
! license udi omitted
!
ip ssh version 2
no ip domain-lookup
ip domain-name enterprise.lab
!
spanning-tree mode pvst
!
interface GigabitEthernet0/0
 description connection to R1
 ip address 10.0.0.10 255.255.255.252
 ip ospf cost 10
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 description Connection to R4
 ip address 10.0.0.13 255.255.255.252
 ip ospf cost 10
 duplex auto
 speed auto
!
interface GigabitEthernet0/2
 description UNUSED PORT
 no ip address
 duplex auto
 speed auto
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 router-id 3.3.3.3
 log-adjacency-changes
 network 10.0.0.8 0.0.0.3 area 0
 network 10.0.0.12 0.0.0.3 area 0
!
ip classless
!
ip flow-export version 9
!
banner motd ^CUnauthorized access is prohibited!^C
!
line con 0
 ! password omitted
 logging synchronous
 login
!
line aux 0
!
line vty 0 4
 login local
 transport input ssh
line vty 5 15
 login local
 transport input ssh
!
end
```
