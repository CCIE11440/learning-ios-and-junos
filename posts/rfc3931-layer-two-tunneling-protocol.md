---
title: "RFC3931 - Layer Two Tunneling Protocol - Version 3 (L2TPv3)"
date: 2007-10-11
original_url: https://ccie11440.blogspot.com/2007/10/rfc3931-layer-two-tunneling-protocol.html
source: https://ccie11440.blogspot.com/
---

...(略)  
  
1. Introduction  
  
  
The Layer Two Tunneling Protocol (L2TP) provides a dynamic mechanism for tunneling Layer 2 (L2) "circuits" across a packet-oriented data network (e.g., over IP). L2TP, as originally defined in RFC 2661, is a standard method for tunneling Point-to-Point Protocol (PPP) [RFC1661] sessions. L2TP has since been adopted for tunneling a number of other L2 protocols. In order to provide greater modularity, this document describes the base L2TP protocol, independent of the L2 payload that is being tunneled.  
The base L2TP protocol defined in this document consists of (1) the control protocol for dynamic creation, maintenance, and teardown of L2TP sessions, and (2) the L2TP data encapsulation to multiplex and demultiplex L2 data streams between two L2TP nodes across an IP network. Additional documents are expected to be published for each L2 data link emulation type (a.k.a. pseudowire-type) supported by L2TP (i.e., PPP, Ethernet, Frame Relay, etc.). These documents will contain any pseudowire-type specific details that are outside the scope of this base specification.  
  
When the designation between L2TPv2 and L2TPv3 is necessary, L2TP as defined in RFC 2661 will be referred to as "L2TPv2", corresponding to the value in the Version field of an L2TP header. (Layer 2 Forwarding, L2F, [RFC2341] was defined as "version 1".) At times, L2TP as defined in this document will be referred to as "L2TPv3". Otherwise, the acronym "L2TP" will refer to L2TPv3 or L2TP in general.  
  
...(略)  
  
6.6. Incoming-Call-Request (ICRQ)  
  
  
Incoming-Call-Request (ICRQ) is the control message sent by an LCCE to a peer when an incoming call is detected (although the ICRQ may also be sent as a result of a local event). It is the first in a three-message exchange used for establishing a session via an L2TP control connection.  
The ICRQ is used to indicate that a session is to be established between an LCCE and a peer. The sender of an ICRQ provides the peer with parameter information for the session. However, the sender makes no demands about how the session is terminated at the peer (i.e., whether the L2 traffic is processed locally, forwarded, etc.).  
  
**The following AVPs MUST be present in the ICRQ:  
  
．Message Type  
．Local Session ID  
．Remote Session ID  
．Serial Number  
．Pseudowire Type  
．Remote End ID  
．Circuit Status**   
The following AVPs MAY be present in the ICRQ:  
  
．Random Vector  
．Message Digest  
．Assigned Cookie  
．Session Tie Breaker  
．L2-Specific Sublayer  
．Data Sequencing  
．Tx Connect Speed  
．Rx Connect Speed  
．Physical Channel ID  
  
...(略)

CCIE#11440 (R&S, SP)
CCSI#31346
