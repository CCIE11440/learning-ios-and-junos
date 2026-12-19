---
title: "Implementing the DiffServ Tunneling Models in Cisco IOS - Short Pipe Model"
date: 2008-08-26
original_url: https://ccie11440.blogspot.com/2008/08/implementing-diffserv-tunneling-models_8706.html
source: https://ccie11440.blogspot.com/
---

MPLS DiffServ Short Pipe Model  

* Egress PE

```` ```
!!! Egress interace:  
!  
class-map TOS  
  match ip precedence 2 4  
!  
policy-map TOS_OUT_QOS  
  class TOS  
    bandwidth percent 40  
    random-detect precedence-based  
!  
interface ethernet 0/0  
  service-policy output TOS_OUT_QOS
``` ````

CCIE#11440 (R&S, SP)
CCSI#31346
