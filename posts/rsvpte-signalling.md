---
title: "RSVP/TE Signalling"
date: 2008-08-14
original_url: https://ccie11440.blogspot.com/2008/08/rsvpte-signalling.html
source: https://ccie11440.blogspot.com/
---

◎預設，RSVP允許任何路由器保留頻寬。我們可以透過在interface上設置ACL來限制只接受特定RSVP鄰居的RSVP訊息。  
  
`Router(config)#access-list 1 permit 10.1.1.1  
Router(config)#int f0/0  
Router(config-if)#ip rsvp bandwidth neighbor 1`  
  
  
  
◎RSVP message over UDP encapsulation on multicast address  
如果利用UDP封裝發現其他RSVP鄰居，路由器會自動產生UDP封裝訊息。你必須指示路由器當它產生IP封裝的multicast時產生UDP封裝的RSVP multicast。  
  
`R1(config)#int s0/0  
R1(config-subif)#ip rsvp udp-multicast 224.1.1.1  
  
R2(config)#int s0/0  
R2(config-subif)#ip rsvp udp-multicast 224.1.1.1`  
  
  
  
◎MPLS TE Headend router可能會收到一個RSVP現存tunnel的"No Route" Error message或是"Link Down"來自於tunnel link failure的訊號。Headend router忽略這個鏈結直到IGP接受到網路架構的變化訊息或是鏈結Hold-down timeout發生。  
  
`Router(config)#mpls traffic-eng topology holddown sigerr 20  
!忽略CSPF計算等待至少20秒`  
  
  
  
◎預設RSVP routers產生RSVP訊息沒有任何rate-limit限制，有可能因此影響RSVP運作效率甚至導致packet lost。啟用RSVP rate-limit feature可以預防這類訊息的flooding導致input-queue超載。  
  
`R1(config)#ip rsvp signalling rate-limit  
R2(config)#ip rsvp signalling rate-limit  
!不加任何參數則使用預設值  
!Max msg per interval: 4  
!Interval length (msec): 20  
!Max queue size: 500  
!Max msgs per second: 200`  

CCIE#11440 (R&S, SP)
CCSI#31346
