---
title: "MPLS over ATM"
date: 2008-08-14
original_url: https://ccie11440.blogspot.com/2008/08/mpls-over-atm.html
source: https://ccie11440.blogspot.com/
---

在ATM interface上啟用MPLS Cell Mode：  
`Router(config)#int atm 1/0.100 mpls  
Router(config-if)#mpls ip`  
  
在Router和ATM switch之間利用VPI:10 VCI:20來進行tag和非IP資料的通訊：  
`Router(config-if)#mpls atm control-vc 10 20`  
  
在Router和ATM switch之間利用VPI:10~15 VCI:200~300的範圍來傳遞資料：  
`Router(config-if)#mpls atm vpi 10-15 vci 200-300`

CCIE#11440 (R&S, SP)
CCSI#31346
