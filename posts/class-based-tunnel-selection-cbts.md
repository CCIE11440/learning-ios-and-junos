---
title: "Class-Based Tunnel Selection: CBTS"
date: 2013-03-11
original_url: https://ccie11440.blogspot.com/2013/03/class-based-tunnel-selection-cbts.html
source: https://ccie11440.blogspot.com/
---

## **Class-Based Tunnel Selection: CBTS**

* EXP-based selection between multiple tunnels to same destination
* Local mechanism at head-end (no IGP extensions)
* Tunnel master bundles tunnel members
* Tunnel selection configured on tunnel master (auto-route, etc.)
* Bundle members configured with EXP values to carry
* Bundle members may be configured as default
* Supports VRF traffic, IP-to-MPLS and MPLS-to-MPLS switching paths

  
**Reference:**  

* http://meetings.apnic.net/\_\_data/assets/pdf\_file/0010/45010/MPLS-TE.pdf

CCIE#11440 (R&S, SP)
CCSI#31346
