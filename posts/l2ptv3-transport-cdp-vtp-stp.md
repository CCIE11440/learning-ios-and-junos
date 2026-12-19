---
title: "L2PTv3 transport CDP, VTP, STP"
date: 2008-08-08
original_url: https://ccie11440.blogspot.com/2008/08/l2ptv3-transport-cdp-vtp-stp.html
source: https://ccie11440.blogspot.com/
---

Layer 2 Tunneling Protocol(L2TP)可以傳送CDP, VTP, STP跨越SP Backbone，這是Dot1q Tunneling(請參考[Q-in-Q(Dot1Q Tunnel) Sample Configuration](http://ccie11440.blogspot.com/2008/08/q-in-qdot1q-tunnel-sample-configuration.html))的額外附加功能，預設並未啟用，啟用的指令如下：  
  
`SW1(config)#int f0/1  
SW1(config-if)#l2protocol-tunnel cdp  
SW1(config-if)#l2protocol-tunnel stp  
SW1(config-if)#l2protocol-tunnel vtp  
  
SW2(config)#int f0/1  
SW2(config-if)#l2protocol-tunnel cdp  
SW2(config-if)#l2protocol-tunnel stp  
SW2(config-if)#l2protocol-tunnel vtp`

CCIE#11440 (R&S, SP)
CCSI#31346
