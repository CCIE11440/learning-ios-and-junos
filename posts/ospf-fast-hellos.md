---
title: "OSPF Fast Hellos"
date: 2008-08-11
original_url: https://ccie11440.blogspot.com/2008/08/ospf-fast-hellos.html
source: https://ccie11440.blogspot.com/
---

我們想要在R1,R2之間的Serial interface啟用OSPF Fast Hello,定期每100ms發送一次hello,加速OSPF收歛：  
  
`R1(config)#int s0/0/0  
R1(config-if)#ip ospf dead-interval minimal hello-multiplier 10  
! 10代表每一秒送10個hello，也就是1000ms/10 = 100ms  
  
R2(config)#int s0/0/0  
R2(config-if)#ip ospf dead-interval minimal hello-multiplier 10  
! 10代表每一秒送10個hello，也就是1000ms/10 = 100ms`  
  
PS:Dead Interval最小為1 sec，無法設定成更小的數值

CCIE#11440 (R&S, SP)
CCSI#31346
