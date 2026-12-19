---
title: "NetFlow Sample Configuration(Default Port:2055)"
date: 2008-07-26
original_url: https://ccie11440.blogspot.com/2008/07/netflow-sample-configurationdefault.html
source: https://ccie11440.blogspot.com/
---

`R1(config)#ip flow-export destination 172.16.1.1 2055  
R1(config)#ip flow-export version 5 origin-as bgp-nexthop  
R1(config)#int s0/0/0  
R1(config-if)#ip route-cache flow`  
  
以上的組態內容：172.16.1.1為cflowd serverIP，2055為Netflow的預設Port，使用NetFlow version 5包含每一個flow的origin及destination AS資訊

CCIE#11440 (R&S, SP)
CCSI#31346
