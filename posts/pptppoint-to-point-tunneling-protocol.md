---
title: "PPTP(Point-to-Point Tunneling Protocol)"
date: 2008-05-26
original_url: https://ccie11440.blogspot.com/2008/05/pptppoint-to-point-tunneling-protocol.html
source: https://ccie11440.blogspot.com/
---

PPTP是由Microsoft、3COM、U.S. Robotics、Ascend、ECI等企業所聯合發展。由於Microsoft的全力支援，在Windows的作業系統中都內建PPTP，加上Windows Play form的熱賣對於撥接方面的市場有相當大的市場影響力。PPTP支援Multi-Protocol因此可等說是它相當大的優點如IP、IPX、NetBEUI、AppleTalk。   
  
PPTP的傳輸介面為IP封包、與下層介面無關。實質傳輸介面(Physical Layer)的改變，只要不影響IP封包傳輸，並不會影響PPTP封包的運送。透過PPTP所啟動的PPP，加上NCP協調的動作可依使用者的需要彈性設計私有網路的節點或特殊節點。兩端點之間之同一通道(Tunneling)，可提供多人使用，其間以不同Call ID分別。透過Internet來傳遞PPP以取代傳統電話連線(PSTN)長途撥接的高額成本。   
  
PPTP的運作模式：  
1. PPTP Tunneling建立的方式有Client-initiated經由客戶端撥接至ISP，並和ISP，再由客戶端啟動PPTP的Session和欲建立的另一端PPTP Server建立通道。   
  
2. ISP-initiated客戶端和ISP的Access Server建立PPP連線後，經由ISP的Access Server和目的端PPTP Server建立通道，客戶端不需安裝PPTP Client完全由ISP-PPTP-enable。   
  
3. LAN-to-LAN tunneling在PPTP Server兩端建立PPTP tunneling，如在NT Server上加裝Microsoft的Routing and Remote Access Service(R&RAS)。

CCIE#11440 (R&S, SP)
CCSI#31346
