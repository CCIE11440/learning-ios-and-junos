---
title: "IS-IS Limit on Number of Redistributed Routes"
date: 2008-08-11
original_url: https://ccie11440.blogspot.com/2008/08/is-is-limit-on-number-of-redistributed.html
source: https://ccie11440.blogspot.com/
---

將IS-IS Router設定只允許1000個ISIS prefixes。當超過800個prefixed時必須產生log message。  
  
`Router(config)#router isis  
Router(config-router)#redistribute maximum-prefix 1000 80  
! Maximum = 100, Threshold = 80%`

CCIE#11440 (R&S, SP)
CCSI#31346
