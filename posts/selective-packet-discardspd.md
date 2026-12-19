---
title: "Selective Packet Discard(SPD)"
date: 2007-10-11
original_url: https://ccie11440.blogspot.com/2007/10/selective-packet-discardspd.html
source: https://ccie11440.blogspot.com/
---

**Selective Packet Discard**  
  
• When a link goes to a saturated state, you will drop packets. The problem is that you will drop any type of packets – Including your routing protocols.  
  
**• Selective Packet Discard (SPD) will attempt to drop non-routing packets instead of routing packets when the link is overloaded.**  
  
*ip spd enable*  
  
• Enabled by default from 11.2(5)P and later releases, available option in 11.1CA/CC.

CCIE#11440 (R&S, SP)
CCSI#31346
