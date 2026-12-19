---
title: "Lost Calls Cleared(LCC) vs Lost Calls Held(LCH) vs Lost Calls Delayed(LCD)"
date: 2007-11-23
original_url: https://ccie11440.blogspot.com/2007/11/lost-calls-clearedlcc-vs-lost-calls.html
source: https://ccie11440.blogspot.com/
---

Lost Calls Cleared(LCC)(遺失通話清除)  
LCC假設當電話被撥打時，伺服器(網路)正處於忙碌或是無法提供服務的狀態，該通話消失於系統中(沒有紀錄)。因此你放棄了並且嘗試去進行其他的動作。  
  
Lost Calls Held(LCH)(遺失通話保留)  
LCH假設一個電話在系統中維持保留的期間內，不論該電話號碼是否被撥打。因此在你放棄之前，你持續地去重撥直到保留時間結束。  
  
Lost Calls Delayed(LCD)(遺失通話延遲)  
LCD意謂當電話被撥打時，它維持在一個佇列中的等待時間直到伺服器準備好去處理這筆通話。  
  
Note: LCC導致在主繼幹線(trunk)中的所需要的通話數量被低估；另一方面，LCH導致高估了在主繼幹線(trunk)中所需要的通話數量。

CCIE#11440 (R&S, SP)
CCSI#31346
