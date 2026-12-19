---
title: "IS-IS Limit Flooding"
date: 2008-08-10
original_url: https://ccie11440.blogspot.com/2008/08/is-is-limit-flooding.html
source: https://ccie11440.blogspot.com/
---

假設網路架構為Frame-Relay Point-to-Point模式，共有三個Router，R1,R2,R3彼此之間PVC Full-Mesh，為了減少IS-IS flooding我們可以使用mesh-group這個功能來達成目的。在mesh group interface上接收到IS-IS LSPs不會被flooded至同一個  
mesh-group其他的interface。  
  
`R1(config)#int s0/0/0.1  
R1(config-subif)#isis mesh-group 1  
R1(config-subif)#int s0/0/0.2  
R1(config-subif)#isis mesh-group 1  
  
R2(config)#int s0/0/0.1  
R2(config-subif)#isis mesh-group 1  
R2(config-subif)#int s0/0/0.2  
R2(config-subif)#isis mesh-group 1  
  
R3(config)#int s0/0/0.1  
R3(config-subif)#isis mesh-group 1  
R3(config-subif)#int s0/0/0.2  
R3(config-subif)#isis mesh-group 1`

CCIE#11440 (R&S, SP)
CCSI#31346
