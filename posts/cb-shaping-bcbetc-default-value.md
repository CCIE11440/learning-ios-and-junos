---
title: "CB Shaping : Bc/Be/Tc Default Value"
date: 2009-05-03
original_url: https://ccie11440.blogspot.com/2009/05/cb-shaping-bcbetc-default-value.html
source: https://ccie11440.blogspot.com/
---

在QoS 2.2 P.7-43中有一段敘述，告訴我們在Traffic Shaping中Bc, Be的預設值建議由Cisco IOS自動計算它們的最佳數值(與Policing不同，Police預設是Bc=1500 bytes或CIR/32，由這兩個數值中挑選最大值當Bc)，所以經過一些實驗及資料的查詢，終於整理出以下規則供各位參考：  
  
指令如下：  
  
shape {average peak} CIR [Bc] [Be]  
  
(1) If line rate <= 320kbps, **Bc=8000 bits**, Be=Bc=8000 bits  
(2) If line rate > 320kbps, **Tc=25ms**, Bc=CIR\*Tc, Be=Bc=CIR\*Tc

CCIE#11440 (R&S, SP)
CCSI#31346
