---
title: "Frame-Relay Traffic Shaping"
date: 2008-08-27
original_url: https://ccie11440.blogspot.com/2008/08/frame-relay-traffic-shaping.html
source: https://ccie11440.blogspot.com/
---

在Frame Relay網路中設定FRTS(Frame Relay Traffic Shaping)幾乎可以說是R/S, S/P共通的重點項目之一，比較特別的是要設定map-class。在面對這樣的題目最難的不是設定command，而是要了解題意內容的暗示(cisco不會主動告知你用何種方式，只會告知不可用特定方式來限制你的方向)。  
(1)假設題目內容是要求你在frame-relay interface上設定限速10Mbps，但是如果有超過20個以上的封包被放進佇列中等待傳遞時，該路由器會改變限速上限為8Mbps。請參考以下設定：   
`Router(config)#map-class frame-relay FRTS  
Router(config-map-class)#frame-relay cir 10000000   
Router(config-map-class)#frame-relay mincir 8000000   
Router(config-map-class)#frame-relay adaptive-shaping interface-congestion 20  
!  
Router(config)#interface serial0/0  
Router(config-if)#frame-relay class FRTS  
Router(config-if)#frame-relay traffic-shaping`  
(2)如果在相同的條件下，但是題目不允許你使用frame-relay traffic-shaping的指令怎麼辦呢? 這就是CCIE Lab最喜歡的考試方向，所以請務必在作Lab練習時一定要針對相同的題目給予不同的假設條件，然後自己問自己除了你所知道的解法之後還有沒有其他的解法? 另外一種方式那就是使用MQC的指令來設定Shaping(假設Tc=50ms)：   
`Router(config)#policy-map FRTS  
Router(config-pmap)#class class-default  
Router(config-pmap-c)#shape average 10000000 500000 1000000  
Router(config-pmap-c)#shape adaptive 8000000  
!  
Router(config)#int S0/0   
Router(config-if)#service-policy output FRTS`

CCIE#11440 (R&S, SP)
CCSI#31346
