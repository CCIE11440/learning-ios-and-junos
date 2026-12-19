---
title: "OSI 7層參考模式"
date: 2008-09-20
original_url: https://ccie11440.blogspot.com/2008/09/osi-7.html
source: https://ccie11440.blogspot.com/
---

各個國際標準組織如CCITT, IAB/Internet Society, IEEE, ISO等，無不投注極多人力及物力來推動標準化的工作。例如IAB/Internet Society的TCP/IP已成工業標準，並為目前世界上最廣泛使用的電腦網路通訊協定。此外，如ISO 的OSI （Open System Interconnection） 也為學、研各界及各國政府極力推廣成為網路通信的標準規範。  
  
國際標準組織（ISO）為了促進網路通訊協定的標準化，於 1983 年制訂了開放式系統連接（Open System Interconnection，簡稱 OSI）標準，以作為網路開發者在發展軟硬體設備時共同遵循的規範。OSI 參考模式具備階層式協定（Layered Protocol），總共定義了7個不同層級，其中愈上層編號愈大，愈下層編號愈小。  
  
7 應用層（Application Layer）  
6 表達層（Presentation Layer）  
5 會議層（Session Layer）  
4 傳輸層（Transport Layer）  
3 網路層（Network Layer）  
2 資料鏈結層（Data Link Layer）  
1 實體層（Physical Layer）  
  
  
◎應用層（Application Layer）：  
支援使用者應用作業，如檔案傳輸、電子郵件、虛擬終端、名錄服務、訊息處理系統。   
  
相關網路設備：Firewall、L7 Switch  
  
◎表現層（Presentation Layer） ：  
確認使用者應用作業格式以使其能夠彼此交換資料，如將 ASCII 轉換成 EBCDIC、內碼轉換、壓縮與解壓縮、加密與解密  
  
◎會談層（Session Layer）：  
提供使用者應用作業同步及控制。此階層提供會談連結的建立，建立會談以及終止會談。建立傳輸規則  
  
◎傳輸層（Transport Layer）：  
確保資料輸送的品質及可靠性，提供兩個系統間一可靠穩定並無錯誤的資料傳輸管道，如Connection management、Flow control、End-to-end error control  
  
相關網路設備：L4 Switch(Load-Balance Device)  
  
◎網路層（Network Layer）：  
指定使用者資料轉送至網路的界面，負責資料的包封及傳輸途徑的設定。如：Addressing、Routing  
  
相關網路設備：Router、L3 Switch  
  
◎資料鏈結層（Data Link Layer）：  
將要送經網路的資料包裝及拆裝，組織這些位元。負責將資料切割成真正的資料框，並將之送至傳輸媒介上。如：Framing，錯誤控制以及媒體存取控制（Media Access Control）。  
  
相關網路設備：Switch、Bridge  
  
◎實體層（Physical Layer）：  
控制電腦介面如何經由網路來交談，這個階層指定了電子規格。如EIA-232, V.22 bis,V.35等傳輸介質的規格、接頭的規格、資料在介質上的呈現方式  
  
相關網路設備：RJ-45、NIC(Network Information Card)、Hub、Repeater

CCIE#11440 (R&S, SP)
CCSI#31346
