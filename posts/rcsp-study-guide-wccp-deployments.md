---
title: "RCSP Study Guide - WCCP Deployments"
date: 2009-08-03
original_url: https://ccie11440.blogspot.com/2009/08/rcsp-study-guide-wccp-deployments.html
source: https://ccie11440.blogspot.com/
---

The WCCP protocol is a stateful language that the router and Steelhead appliance can use to redirect traffic to the Steelhead appliance in order for it to optimize. Several functions will have to be covered to make it stateful and scalable. Failover, load distribution, and negotiation of connection parameters will all have to be communicated throughout the cluster that the Steelhead appliance and router form upon successful negotiation. The protocol has four messages to encompass all of the above functions:  
  
**• HERE\_I\_AM** Sent by Steelhead appliances to announce themselves.

**• I\_SEE\_YOU**  
Sent by WCCP enabled routers to respond to announcements.

**• REDIRECT\_ASSIGN**  
Sent by the designated Steelhead appliance to determine flow distribution.

**• REMOVAL\_QUERY**  
Sent by router to check a Steelhead appliance after missed HERE\_I\_AM messages.

CCIE#11440 (R&S, SP)
CCSI#31346
