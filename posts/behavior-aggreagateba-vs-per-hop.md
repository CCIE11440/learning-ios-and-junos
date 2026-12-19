---
title: "Behavior Aggreagate(BA) VS Per-Hop-Behavior(PHB)"
date: 2007-08-01
original_url: https://ccie11440.blogspot.com/2007/08/behavior-aggreagateba-vs-per-hop.html
source: https://ccie11440.blogspot.com/
---

**◎Behavior Aggreagate(BA)**

  

DiffServ把基於相同PHB轉發的同一群組封包稱為行為聚集(Behavior Aggregate, BA)。每一種DSCP數值可辨識一種BA。

  

**◎(Per-Hop-Behavior, PHB)**

  

DiffServ將重點放在資料流匯集以及適用於整個網路服務等級的"逐跳行為(PHB)"上。我們可以根據預先確定的規則對資料流進行分類，進而將多種應用資料流匯集成有限的幾種資料流等級。核心路由器在調度轉發IP封包時以資料流匯集為服務對象，根據IP封包表頭不同的DSCP提供不同的轉發服務QoS，這種對不同類型的數據封包進行轉發的方式，稱為"逐跳行為"(Per-Hop-Behavior, PHB)，實際上是一種相對優先等級機制。

CCIE#11440 (R&S, SP)
CCSI#31346
