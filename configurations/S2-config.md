# S2 – Device Configuration

| Parameter | Value |
| --- | --- |
| Model | Cisco 2960 |
| Role | Branch office access switch |
| Management IP (VLAN 1) | `192.168.20.2/24` |
| Default gateway | `192.168.20.1` |

Fa0/1 and Fa0/2 are access ports with PortFast; unused ports are administratively shut down.

## Running configuration

Sanitized Cisco Packet Tracer snapshot, captured before the failover test. Credential hashes and hardware identifiers are omitted. For documentation only, not a restoration script.

```cisco
! Sanitized running-config snapshot from Cisco Packet Tracer.
! Credential hashes and hardware identifiers omitted for public sharing.
! Documentation only; not a ready-to-paste restoration script.
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname S2
!
! enable secret omitted
!
ip ssh version 2
no ip domain-lookup
ip domain-name enterprise.lab
!
! username admin secret omitted
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
 description Connection to BR1
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/2
 description Connection to BR2
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/3
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/4
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/5
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/6
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/7
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/8
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/9
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/10
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/11
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/12
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/13
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/14
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/15
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/16
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/17
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/18
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/19
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/20
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/21
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/22
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/23
 description UNUSED PORT
 shutdown
!
interface FastEthernet0/24
 description UNUSED PORT
 shutdown
!
interface GigabitEthernet0/1
 description Connection to R4
 switchport mode access
!
interface GigabitEthernet0/2
 description UNUSED PORT
 shutdown
!
interface Vlan1
 description Managment Interface
 ip address 192.168.20.2 255.255.255.0
!
ip default-gateway 192.168.20.1
!
banner motd ^CUnauthorized access is prohibited!^C
!
line con 0
 ! password omitted
 logging synchronous
 login
!
line vty 0 4
 ! password omitted
 login local
 transport input ssh
line vty 5 15
 ! password omitted
 login local
 transport input ssh
!
end
```
