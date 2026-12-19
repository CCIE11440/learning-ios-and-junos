---
title: "FEC(Forwarding Equivalence Class)"
date: 2008-05-25
original_url: https://ccie11440.blogspot.com/2008/05/fecforwarding-equivalence-class.html
source: https://ccie11440.blogspot.com/
---

…(略)  
  
MPLS 徹底改變了網際網路的網路建置及管理方式，它將網際網路協定 (IP) 納為原生的資料單元。在網路邊緣，MPLS 路由器的閘道介面模組負責連結 (及聚合) 傳統網路，這通常涵蓋了各種乙太網路、訊框傳送、SONET，當然，還包括 ATM。但是在網路核心，原生的 IP 封包則以一種叫做 FEC 的容器 (container) 傳送。每個 FEC (Forwarding Equivalence Class, 相同轉送類別) 載送指定的 IP 封包類型 (其類型由網路管理員或最終用戶定義)，同時，MPLS 網路則根據網路應用的要求，而非網路的特定現狀，路由和轉送這些 FEC。映射到 FEC 的封包都被分配到一個固定長度數值的標籤 (label)，並根據這些標籤轉送和路由 FEC。   
  
在 MPLS 網路，FEC 被路由到虛擬資料路徑中，此路徑叫標籤交換路徑 (LSP)。LSP 取代了 ATM PVC 的永久性，可以動態修改。當網路發生擁塞或故障時，MPLS 立即利用快速重路由功能 (Fast Re-route, FRR)，將 FEC (及其 IP 封包) 送到替代路徑。LSP 也可以根據網路應用的需求彈性調整，針對即時性網路應用「保留」頻寬並保障品質。這種 MPLS 流量工程 (MPLS-Traffic Engineering, MPLS-TE) 確保了端到端的服務品質 (QoS)，在 MPLS 出現之前，這是不可能實現的。   
  
(略)...  
  
資料摘錄自  
MPLS — 通向未來的新途徑  
作者：游源濱，Juniper 網路公司香港/台灣區技術總監  
http://tw.juniper.net/company/presscenter/features/2005/0205.html

CCIE#11440 (R&S, SP)
CCSI#31346
