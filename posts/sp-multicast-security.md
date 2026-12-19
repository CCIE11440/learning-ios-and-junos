---
title: "SP Multicast Security"
date: 2008-09-12
original_url: https://ccie11440.blogspot.com/2008/09/sp-multicast-security.html
source: https://ccie11440.blogspot.com/
---

Dynamic Intra-AS RP assignments should not leak out to other service providers.  
  
(1)Auto-RP  
```` ```
interface F0/0  
 ip multicast boundary 1  
!  
access-list 1 deny 224.0.1.39  
access-list 1 deny 224.0.1.40  
access-list 1 permit 224.0.0.0 15.255.255.255
``` ````  
  
(2)BSR  
```` ```
interface F0/0  
 ip pim bsr-border
``` ````

CCIE#11440 (R&S, SP)
CCSI#31346
