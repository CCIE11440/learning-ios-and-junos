---
title: "Web Proxy Auto-Discovery(WPAD)"
date: 2008-06-26
original_url: https://ccie11440.blogspot.com/2008/06/web-proxy-auto-discoverywpad.html
source: https://ccie11440.blogspot.com/
---

Web Proxy Auto-Discovery (WPAD) 功能可以不必透過設定，讓網站客戶端自動偵測代理伺服器所在。WPAD 所使用的演算法是利用一個叫 "wpad" 的主機名稱(hostname)映對到完整的網域名稱(full-qualified domain name)後面，然後逐漸移除子網域的部份名稱，直到找到一台 WPAD 伺服器或是剩下三層網域為止。  
  
惡意使用者可以架設一台WPAD伺服器並偽裝為代理伺服器，藉此針對那些次級網域發動中間人攻擊(man-in-the-middle attacks)。當使用者設定了主要的DNS尾碼時(DNS suffix)，Windows的解析器會嘗試利用所有次網域進行解析。舉例來說，如果DNS尾碼為corp.contoso.co.us，當試著解析wpad名稱時，DNS解析器會送出wpad.corp.contoso.co.us ，如果找不到，接著會嘗試wpad.contoso.co.us請求，如果還是找不到，接著會嘗試wpad.co.us，即使它不屬於contoso.co.us網域。

CCIE#11440 (R&S, SP)
CCSI#31346
