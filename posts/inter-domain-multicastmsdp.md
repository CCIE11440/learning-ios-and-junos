---
title: "Inter Domain  Multicast(MSDP)"
date: 2008-08-10
original_url: https://ccie11440.blogspot.com/2008/08/inter-domain-multicastmsdp.html
source: https://ccie11440.blogspot.com/
---

針對Inter Domain Multicast traffic我們可以透過MSDP(Multicast Source Discovery Protocol) peer來交換Source-Active(SA)訊息。  
  
`R1(config)#ip msdp peer 2.2.2.2 connect-source loopback 0 remote-as 200  
R2(config)#ip msdp peer 1.1.1.1 connect-source loopback 0 remote-as 100  
  
R1(config)#ip multicast-routing  
R1(config)#int loopback 0  
R1(config-if)#ip address 1.1.1.1 255.255.255.255  
!Loopback必須加入IGP  
R1(config-if)#ip pim sparse-dense-mode  
R1(config-if)#int f0/0  
R1(config-if)#ip pim sparse-dense-mode  
  
R1(config)#ip pim rp-address 100.100.100.100  
!如果使用sparse-mode，必需要有RP  
  
R2(config)#ip multicast-routing  
R2(config)#int loopback 0  
R2(config-if)#ip address 2.2.2.2 255.255.255.255  
!Loopback必須加入IGP  
R2(config-if)#ip pim sparse-dense-mode  
R2(config-if)#int f0/0  
R2(config-if)#ip pim sparse-dense-mode  
  
R2(config)#ip pim rp-address 100.100.100.100  
!如果使用sparse-mode，必需要有RP`

CCIE#11440 (R&S, SP)
CCSI#31346
