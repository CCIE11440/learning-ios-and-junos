---
title: "漫談Unicast/Broadcast/Multicast"
date: 2008-09-20
original_url: https://ccie11440.blogspot.com/2008/09/unicastbroadcastmulticast.html
source: https://ccie11440.blogspot.com/
---

**1.Unicast(單點傳播)**  
通常指的是特定的目的地位址，一般是主機之間互相傳遞封包的方式，也是最常見的網路通訊方式。  
因此我們有時稱之為One-to-One的通訊方式。  
![](../assets/unicastbroadcastmulticast/01.jpg)  
  
**2.Broadcast(廣播)**  
通常發生於MultiAccess網路媒介中，例如區域網路(Local Area Network)。在Layer 2中表頭的MAC目的地位址通常是FF-FF-FF-FF-FF-FF，在Layer 3中表頭的IP目的地位址通常是255.255.255.255。連接至同一個網段(Segment)網路媒介上的所有主機及網路設備都會接收到這個封包並進行處理。因此我們稱之為One-to-All的通訊方式。  
![](../assets/unicastbroadcastmulticast/02.jpg)  
  
**3.Multicast(多播/群播)**一般應用於相同的來源資料要同時傳送給一群特定的接收者(Multicast Group Client)，但是來源端只要發送一份資料，因此頻寬的使用量不會因為接收者增加而增加，是網路視訊(如VoD/遠距教學/視訊會議)的最佳解決方案。因此我們稱之為One-to-Many(or Many-to-Many)的通訊方式。  
![](../assets/unicastbroadcastmulticast/03.jpg)

CCIE#11440 (R&S, SP)
CCSI#31346
