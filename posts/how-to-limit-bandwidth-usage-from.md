---
title: "How to limit bandwidth usage from a specific mac address ?"
date: 2008-10-03
original_url: https://ccie11440.blogspot.com/2008/10/how-to-limit-bandwidth-usage-from.html
source: https://ccie11440.blogspot.com/
---

假設我們現在要設定來自於某設備的流量不得超過512K，但是不能使用ACL的方式來過濾條件，我們可以轉個彎找出該設備的MAC來加以過濾(必須是直連或是同屬一個segment的設備，否則經過Layer 3的設備後，Frame中的來源MAC會被取代掉)。  
  
```` ```
class-map match-all MAC  
 match source-address mac 1111.2222.3333  
!  
policy-map CAR  
 class MAC  
  police 512000  
!  
interface s0/0  
 service-policy input CAR
``` ````

CCIE#11440 (R&S, SP)
CCSI#31346
