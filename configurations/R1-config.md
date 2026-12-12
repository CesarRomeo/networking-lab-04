# R1 – Device Configuration

| Parameter | Value |
| --- | --- |
| Model | Cisco 2911 |
| Role | Headquarters edge router |
| Router ID | `1.1.1.1` |
| Routing protocol | OSPFv2 |
| OSPF area | 0 |

Gi0/1 has an explicit OSPF cost of 10. Gi0/2 is passive in OSPF.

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
hostname R1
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
 description Connection to R2
 ip address 10.0.0.1 255.255.255.252
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 description Connection to R3
 ip address 10.0.0.9 255.255.255.252
 ip ospf cost 10
 duplex auto
 speed auto
!
interface GigabitEthernet0/2
 description Connection to S1
 ip address 192.168.10.1 255.255.255.0
 duplex auto
 speed auto
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 passive-interface GigabitEthernet0/2
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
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
