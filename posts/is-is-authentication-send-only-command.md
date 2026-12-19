---
title: "IS-IS Authentication 'send-only' Command"
date: 2008-08-16
original_url: https://ccie11440.blogspot.com/2008/08/is-is-authentication-send-only-command.html
source: https://ccie11440.blogspot.com/
---

IS-IS允許路由器每個PDU被加上認證資訊，但是若是"send-only"參數將可以讓IS-IS路由器在接收PDU時不看認證資訊。通常我們在進行網路昇級migration時，可以利用這樣的參數暫時忽略掉認證。  
  
  
假設R1-R2-R3，其中R1,R3已設置完成IS-IS Authentication，但是R2不設置任何IS-IS Authentication configuration，為了這些IS-IS形成Adjacency，我們可以在R1,R3路由器連接至R2的interface上設置"send-only"參數。  
  
`R1(config)#int S0/0.1  
R1(config-if)#isis authentication send-only  
  
R3(config)#int S0/0.1  
R3(config-if)#isis authentication send-only`

CCIE#11440 (R&S, SP)
CCSI#31346
