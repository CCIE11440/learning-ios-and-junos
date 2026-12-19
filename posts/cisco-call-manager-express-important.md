---
title: "Cisco Call Manager Express Important Configuration - 'create cnf-files'"
date: 2009-03-29
original_url: https://ccie11440.blogspot.com/2009/03/cisco-call-manager-express-important.html
source: https://ccie11440.blogspot.com/
---

以下是讓IP Phone註冊到Cisco Call Manager Express最基本的指令。其中有一行非常重要的指令就是create cnf-files。如果沒有這個指令，當IP Phone嘗試去註冊到CME時，CME將不會建立xml檔案來發放給IP Phone。這個問題在我之前嘗試要連到TP新加坡Remote Lab時就遇過了，VPN確定通了但是IP Phone就是無法完成註冊，結果請新加坡那邊的負責Remote Lab 的同事協助查了很久還是找不到問題，後來幸好有Chris Yang幫忙，終於找到Remote Lab HQ Router(CME)上缺少了這個config才把這個問題給解決。不過很奇怪的是…經過了幾個月之後，這個星期又請公司admin幫忙再跟新加坡借了一次CVOICE Remote Lab，結果有問題的initial config到現在還是有問題，唉，同時是華人，怎麼台灣跟新加坡的華人工作態度卻是大大不同。

telephony-service  
max-ephones 2  
max-dn 2  
ip source-address 172.16.1.1 port 2000  
create cnf-files  
!  
!  
ephone-dn 1  
number 1001  
!  
!  
ephone 1  
button 1:1

CCIE#11440 (R&S, SP)
CCSI#31346
