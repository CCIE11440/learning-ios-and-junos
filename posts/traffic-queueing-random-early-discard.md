---
title: "Traffic Queueing - Random Early Discard Sample Configuration"
date: 2008-09-09
original_url: https://ccie11440.blogspot.com/2008/09/traffic-queueing-random-early-discard.html
source: https://ccie11440.blogspot.com/
---

* Traffic marked as flash-override should be candidate for drop if there are 20 packets in the output queue
* If there are 30 packets of flash-override in the output queue one out six should be dropped
* Traffic marked as priority should be candidate for drop if there are 12 packets in the output queue
* If there are 18 packets of priority in the output queue two out of eighteen should be dropped

  
  
`Router(config)#interface f0/0  
Router(config-if)#random-detect  
Router(config-if)#random-detect precedence 1 12 18 9   
Router(config-if)#random-detect precedence 4 20 30 6`

CCIE#11440 (R&S, SP)
CCSI#31346
