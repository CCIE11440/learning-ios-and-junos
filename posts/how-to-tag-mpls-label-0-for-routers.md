---
title: "How to tag MPLS label 0 for Router's specific ip address?"
date: 2008-08-16
original_url: https://ccie11440.blogspot.com/2008/08/how-to-tag-mpls-label-0-for-routers.html
source: https://ccie11440.blogspot.com/
---

`R1(config)#int loopback 0  
R1(config-if)#ip address 1.1.1.1 255.255.255.255  
  
R1(config)#access-list 10 permit 1.1.1.1  
R1(config)#mpls ldp explicit-null for 10`

CCIE#11440 (R&S, SP)
CCSI#31346
