---
title: "c-BPDU(configuration BPDU) vs tcn-BPDU(topology change BPDU)"
date: 2010-01-21
original_url: https://ccie11440.blogspot.com/2010/01/c-bpduconfiguration-bpdu-vs-tcn.html
source: https://ccie11440.blogspot.com/
---

There are two types of BPDU's: configuration BPDU's (c-BPDU) and topology change BPDU's (tcn-BPDU).   
  
Designated Bridges generate c-BPDU's. Root Ports and BLocked Ports listen for c-BPDU's.   
  
c-BPDU's originate from the root bridge and flow out towards the edge of the spanning tree, c-BPDU's are re-generated at every bridging device that receives them.   
  
tcn-BPDU's originate from root ports and flow towards the Root Bridge.   
  

c-BPDU's are the heartbeat of the Spanning Tree,

tcn-BPDU's are the heart attack of the spanning tree.

CCIE#11440 (R&S, SP)
CCSI#31346
