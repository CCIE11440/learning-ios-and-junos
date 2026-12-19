---
title: "RCSP Study Guide - NetFlow Timers"
date: 2009-08-03
original_url: https://ccie11440.blogspot.com/2009/08/rcsp-study-guide-netflow-timers.html
source: https://ccie11440.blogspot.com/
---

**Adjusting NetFlow Timers**

**By default, the Steelhead appliance will export active flows every 30 minutes and inactive flows every 15 seconds. An inactive flow is defined as a flow where no traffic has been sent in the last 15 seconds.**

**Terminated flows (either with a FIN or RST packet) will be exported immediately. Some NetFlow collectors provide real-time reporting and the 30 minutes export may be too long. In this case, you can use the CLI command to change the timeout.**

  
  
`ip flow-setting active_to (seconds)  
ip flow-setting inactive_to (seconds)`

CCIE#11440 (R&S, SP)
CCSI#31346
