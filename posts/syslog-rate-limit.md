---
title: "Syslog Rate Limit"
date: 2008-08-29
original_url: https://ccie11440.blogspot.com/2008/08/syslog-rate-limit.html
source: https://ccie11440.blogspot.com/
---

設定路由器上的syslog在產生一個log封包前如果等待超過10個封包的話就會被拒絕。產生額外log訊息的頻率最多不得超過兩秒鐘。  
  
```` ```
Router(config)#ip access-list logging interval 2  
Router(config)#ip access-list log-update threshold 10
``` ````

CCIE#11440 (R&S, SP)
CCSI#31346
