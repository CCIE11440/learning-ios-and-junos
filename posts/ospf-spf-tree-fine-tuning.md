---
title: "OSPF SPF Tree Fine Tuning"
date: 2008-08-11
original_url: https://ccie11440.blogspot.com/2008/08/ospf-spf-tree-fine-tuning.html
source: https://ccie11440.blogspot.com/
---

◎一個OSPF router可以通知其他OSPF neighbor不要考慮此router為最佳下一跳(best next-hop)，這將可以強迫所有的routers改走其他的可行路徑。  
  
`Router(config)#router ospf 1  
Router(config-router)#max-metric router-lsa`  
  
這個指令將會使得此router將自己宣告成一個stub router，將路由設定成infinity bit 0xFFFF。  
  
  
  
◎設定OSPF LSDB overload protection，只允許1000 LSAs避免過大的LSDB導致記憶體不足：  
  
`Router(config)#router ospf 1  
Router(config-router)#max-lsa 1000`  
  
  
  
◎調整SPF initial schedule為5msec，在接收到第一個SPF事件之後至少等待50msec再進行下一次的SPF計算；最大的等待經過時間為5000msec：  
  
`Router(config)#router ospf 1  
Router(config-router)#timer throttle spf 5 50 5000`

CCIE#11440 (R&S, SP)
CCSI#31346
