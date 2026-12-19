---
title: "EIGRP: Packet from ourselves ignored"
date: 2009-12-02
original_url: https://ccie11440.blogspot.com/2009/12/eigrp-packet-from-ourselves-ignored.html
source: https://ccie11440.blogspot.com/
---

本週在上ICND2的時候，有同學突然問了我一個問題，他在測試debug eigrp時出現了一個 log message 

02:36:26: EIGRP: Packet from ourselves ignored

一下子我還真的無法回答上來，後來趁著休息時間上網找了一些資料，終於在[CCIE Practical Studies: Security (CCIE Self-Study)](http://books.google.com.tw/books?id=eskSfkT3QMkC&pg=PA272&lpg=PA272&dq=Packet+from+ourselves+ignored+EIGRP&source=bl&ots=QZgrZnOCXh&sig=I1HFCvWlVaUKCbFDFuVl2TfMlEU&hl=zh-TW&ei=RB8WS52jMM-IkAW-ntSTBw&sa=X&oi=book_result&ct=result&resnum=7&ved=0CCcQ6AEwBjgU#v=onepage&q=Packet%20from%20ourselves%20ignored%20EIGRP&f=false)這本書中找到相關說明(感謝Google圖書館)。

原來是因為在Router上建立的loopback interface啟動了EIGRP，EIGRP Router也會在loopback interface上發送hello的封包，然後又被自己接收到，EIGRP知道這個hello封包是由自己送出的，因此忽略它不再嘗試去建立neighbor關係。

解決方案就是如果有類似的情況又不想看到這樣的訊息，可以試著加上passive-interface的指令來讓EIGRP router不要在loopback interface上送出hello封包。

CCIE#11440 (R&S, SP)
CCSI#31346
