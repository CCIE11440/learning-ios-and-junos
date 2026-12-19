---
title: "Multicast TTL Boundary"
date: 2008-08-10
original_url: https://ccie11440.blogspot.com/2008/08/multicast-ttl-boundary.html
source: https://ccie11440.blogspot.com/
---

為了以TTL為根據來限制封包，我們可以使用"ip multicast ttl-threshold"這個指令。Multicast boundary將可以讓你限制你將允許的群組為何。  
  
`R1(config)#int f0/0.1  
R1(config-if)#ip pim sparse-dense-mode  
R1(config-if)#ip multicast ttl-threshold 32  
!只允許轉送擁有TTL數值大於32的multicast封包  
  
R1(config)#access-list 1 permit 224.1.2.3  
R1(config)#int f0/0.1  
R1(config-if)#ip multicast boundary 1  
!只允許224.1.2.3 multicast group`

CCIE#11440 (R&S, SP)
CCSI#31346
