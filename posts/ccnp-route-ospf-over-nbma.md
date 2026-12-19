---
title: "CCNP ROUTE - OSPF over NBMA 快速記憶法"
date: 2012-05-08
original_url: https://ccie11440.blogspot.com/2012/05/ccnp-route-ospf-over-nbma.html
source: https://ccie11440.blogspot.com/
---

第一次學習OSPF的同學遇到NBMA時總會覺得大腦不夠用，怎麼記都很容易搞混，到底什麼時候要設定Neighbor，什麼時候要選擇DR/BDR? (請參考下圖)  
  

[![](http://3.bp.blogspot.com/-IDay_VGrTnc/T6im0ij2xHI/AAAAAAACo1I/5jQ7LV10A2o/s640/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2012-05-08+%E4%B8%8B%E5%8D%8812.49.49.png)](http://3.bp.blogspot.com/-IDay_VGrTnc/T6im0ij2xHI/AAAAAAACo1I/5jQ7LV10A2o/s1600/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2012-05-08+%E4%B8%8B%E5%8D%8812.49.49.png)

  
我在這邊提供兩個快速記憶法：  
  

1. 只要是OSPF Mode內含nonbroadcast字串(包含NBMA)皆需手動設定Neighbor

* 因為不支持broadcast(multicast)無法傳送multicast hello，所以一定要設定Neighbor改用unicast

2. 只要是OSPF Mode開頭為Point-to-XXX字串皆不須選擇DR or BDR

* Point-to-XXX常見於WAN的環境，因此沒有DR/BDR這類代表multiaccess broadcast的需求

3. 除了標準LAN(Broadcast)/WAN(Point-to-Point)之外的OSPF Mode Hello Timer皆為30 secs

  

希望對各位在學習過程中可以有些幫助!

CCIE#11440 (R&S, SP)
CCSI#31346
