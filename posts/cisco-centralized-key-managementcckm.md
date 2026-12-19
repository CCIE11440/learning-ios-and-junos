---
title: "Cisco Centralized Key Management(CCKM)"
date: 2008-12-11
original_url: https://ccie11440.blogspot.com/2008/12/cisco-centralized-key-managementcckm.html
source: https://ccie11440.blogspot.com/
---

CCKM is a term used in wireless networks. It stands for Cisco Centralized Key Management, which is a form of Fast Roaming. When a wireless LAN is configured for fast reconnection, a LEAP enabled client device can roam from one access point to another without involving the main server. Using Cisco (TM) Centralized Key Management (CCKM), an access point configured to provide Wireless Domain Services (WDS) takes the place of the RADIUS server and authenticates the client without perceptible delay in voice or other time-sensitive applications.  
  
Actually, the WDS (which can be run as a service on a Cisco Access Point or on various router modules) caches the user credentials after the initial log-on. The user must authenticate with the Radius server the first time - then he can roam between access points using cached credentials. This saves time in the roaming process, especially valuable for IP Telephones.  
  
The current implementation of CCKM requires Cisco compatible hardware and either LEAP, EAP-Fast (CCXv3) or PEAP-GTC, PEAP-MSCHAP, EAP-TLS (CCXv4).

CCIE#11440 (R&S, SP)
CCSI#31346
