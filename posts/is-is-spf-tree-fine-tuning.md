---
title: "IS-IS SPF Tree Fine Tuning"
date: 2008-08-11
original_url: https://ccie11440.blogspot.com/2008/08/is-is-spf-tree-fine-tuning.html
source: https://ccie11440.blogspot.com/
---

◎當網路發生變化時，整個SPT都會重新計算。在很多情況下，並不需要重新計算整個SPT因為大部份的樹狀架構維持不變。Incremental SPF允許系統只重新計算SPF中被影響的部份，藉此加快IS-IS收歛並且節省CPU資源。在此例中我們設定IS-IS L1-L2 router必須至少等待30秒才能觸發SPF計算：  
  
`Router(config)#router isis  
Router(config-router)#ispf level-1-2 30`  
  
  
  
◎在預設情況下，當偵測到網路架構發生變化時IOS會利用下列的方式來產生IS-IS PDU：  
1. 接收到第一個觸發事件之後會在50 milliseconds產生第一個LSP  
2. 在兩個連續的LSP之間的間隔將會是5000 milliseconds的時間  
3. 一旦網路穩定下來並且沒有偵測到任何變化事件直到lsp-max-interval(預設為5秒)，原始的lsp-initial-wait期間就會被恢復。  
  
【例】假設R1在接收到第一個網路事件之後1秒會傳送出第一個LSP。在後續的LSP送出之前，中間的間隔至少要2秒。在產生LSP之前最大的等待間隔不應該超過5秒。  
`Router(config)#router isis  
Router(config-router)#lsp-gen-interval 5 1000 2000  
! lsp-gen-interval lsp-max-wait [lsp-initial-wait lsp-second-wait]  
! lsp-max-wait單位:Second  
! lsp-initial-wait單位:Milliseconds  
! lsp-second-wait單位:Milliseconds`  
  
  
  
◎預設每15分鐘，IS-IS Router重新產生LSP更新LSDB。  
`Router(config)#router isis  
Router(config-router)#lsp-refresh-interval 5  
! 單位：Minitue`  
  
  
  
◎如果當網路沒有變化時，在300秒之後仍沒有接收到"相同"的LSP再次refresh，設定IS-IS Router purge old LSP：  
`Router(config)#router isis  
Router(config-router)#max-lsp-lifetime 5`

CCIE#11440 (R&S, SP)
CCSI#31346
