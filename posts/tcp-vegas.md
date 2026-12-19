---
title: "TCP Vegas"
date: 2009-12-14
original_url: https://ccie11440.blogspot.com/2009/12/tcp-vegas.html
source: https://ccie11440.blogspot.com/
---

TCP 的傳送端利用RTT 針測由傳送端到接收端之間queue的長度並藉此調整congestion window 的值，主要修改的部份有三點：

1. Slow Start: 大約2 個RTT時間，cwnd 才會增加一倍；
2. Congestion Avoidance：Vegas 藉由比較預期的速率與實際傳送的速率算出Diff 的值,並限制Diff 的值必須介於alpha 與beta 之間，若Diff < alpha，則增加傳送的速率，反之，若Diff > beta，則減少傳送的速率；
3. 藉由觀察RTT 的值比判斷是否已經有packet timeout

  
資料來源： <http://admin.csie.ntust.edu.tw/IEET/syllabus/course/962_CS5021701_106_5pyq5YiG5oiQ57i+6auY5L2OMS5wZGY=.pdf>

CCIE#11440 (R&S, SP)
CCSI#31346
