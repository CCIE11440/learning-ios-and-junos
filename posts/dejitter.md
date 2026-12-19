---
title: "Dejitter"
date: 2007-11-16
original_url: https://ccie11440.blogspot.com/2007/11/dejitter.html
source: https://ccie11440.blogspot.com/
---

The dejitter buffer size determines the ability of the emulated circuit to tolerate network jitter. The dejitter buffer in CEoIP software is configurable up to 500 milliseconds; the maximum amount of network jitter that CEoIP can tolerate is ±250 milliseconds.  
  
**dejitter-buffer size**   
Example:   
Router(config-cem)# dejitter-buffer 80  
  
(Optional) Specifies the size of the dejitter buffer used to compensate for the network filter.  
Use the size argument to specify the size of the buffer in milliseconds. Default is 60.

CCIE#11440 (R&S, SP)
CCSI#31346
