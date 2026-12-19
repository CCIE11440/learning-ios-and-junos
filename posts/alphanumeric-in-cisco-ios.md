---
title: "? alphanumeric in Cisco IOS"
date: 2008-08-13
original_url: https://ccie11440.blogspot.com/2008/08/alphanumeric-in-cisco-ios.html
source: https://ccie11440.blogspot.com/
---

有一個從古早以前的CCIE Lab常常會不經意問到的經典題目，而且幾乎沒有什麼Document會提到，查詢Cisco Document CD我也找不到在那邊有相關說明。  
  
我在此先把問題提出來，但是我暫時先賣個關子先不把答案說出來，如果各位知道的話，歡迎直接feedback分享給大家~  
  
【Question】我們要求在兩個Router之間使用BGP Authentication，密碼為:Pass?word，請問要如何輸入?  
`R1(config)#router bgp 100  
R1(config-router)#neighbor 2.2.2.2 remote-as 100  
R1(config-router)#neighbor 2.2.2.2 password Pass?  
% Unrecognized command`  
  
以上就是當你在Cisco IOS CLI中使用了?這個字元時會出現的情況，請問各位如果你遇到這樣的問題該如何解決?

CCIE#11440 (R&S, SP)
CCSI#31346
