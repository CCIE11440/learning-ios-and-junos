---
title: "Pragmatic General Multicast (PGM)"
date: 2010-01-22
original_url: https://ccie11440.blogspot.com/2010/01/pragmatic-general-multicast-pgm.html
source: https://ccie11440.blogspot.com/
---

Pragmatic General Multicast (PGM) is a reliable multicast transport protocol for applications that require ordered, duplicate-free, multicast data delivery from multiple sources to multiple receivers. PGM guarantees that a receiver in the group either receives all data packets from transmissions and retransmissions or can detect unrecoverable data packet loss.  
  
There are no PGM global commands. PGM is configured per interface with the ip pgm command. You must enable Multicast routing on the router with PIM on the interface.

CCIE#11440 (R&S, SP)
CCSI#31346
