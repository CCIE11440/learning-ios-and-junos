---
title: "L2F(Layer 2 Forwarding) vs L2TP(Layer TunnelingProtocol)"
date: 2008-05-26
original_url: https://ccie11440.blogspot.com/2008/05/l2tplayer-tunnelingprotocol.html
source: https://ccie11440.blogspot.com/
---

1996年，Cisco提出L2F（Layer 2 Forwarding）隧道協議，它也支持多協議，但其主要用Cisco的路由器和撥號訪問服務器。1997年底，Micorosoft和Cisco公司把PPTP協議和L2F協議的優點結合在一起，形成了L2TP協議。  
  
L2TP是經由Cisco的L2F(Layer Two Forwarding)和Microsoft的PPTP合作並在IETF的規範下發展而成。利用PPP支援Multi-Protocol的特性，間接使L2TP支援多重通訊協定如IP、IPX、NetBUIT．．．等。L2TP的傳輸介面為UDP封包、與下層介面無關。實質傳輸介面(Physical Layer)的改變，只要不影響UDP封包傳輸，並不會影響L2TP封包的運送。透過L2TP所啟動的PPP，加上NCP協調的動作可依使用者的需要彈性設計私有網路的節點或特殊節點。兩端點之間之同一撥接連線(Connection)，可提供多人使用，其間以不同Call ID分別。透過Internet來傳遞PPP以取代傳統電話連線(PSTN)長途撥接的高額成本。  
  
L2TP的運作模式：  
1. 遠端使用者先和ISP端建立普通的PPP連線。   
  
2. 遠端使用者透過ISP和遠端L2TP Server進行協調。   
  
3. 遠端使用者透過ISP和遠端L2TP Server建立自願性通道。

CCIE#11440 (R&S, SP)
CCSI#31346
