---
title: "BGP Dual AS Configuration : neighbor local-as 參數釋疑(Part 4)"
date: 2007-06-24
original_url: https://ccie11440.blogspot.com/2007/06/bgp-dual-as-configuration-neighbor_4003.html
source: https://ccie11440.blogspot.com/
---

**replace-as**  
  
*Prepends only the local AS number to the AS-path attribute. The AS number from the local BGP routing process is not prepended.*  
  
基本上我覺得這一段話真的很像英文文言文，我看了很久還是看不懂它所要表達的意義…我看我們還是來看看實際實驗結果來檢查AS-Path的變化吧。  
  
**網路架構圖:**  
[![](http://2.bp.blogspot.com/_gqvvz70sS-Y/Rn4VbFSxHDI/AAAAAAAAAQI/PZy9OiBnrUs/s400/bgp_dual_as.PNG)](http://2.bp.blogspot.com/_gqvvz70sS-Y/Rn4VbFSxHDI/AAAAAAAAAQI/PZy9OiBnrUs/s1600-h/bgp_dual_as.PNG)  
  
在R2上直接再加上replace-as這個參數：  
  
R2#conf t  
Enter configuration commands, one per line. End with CNTL/Z.  
R2(config)#router bgp 100  
R2(config-router)# neighbor 192.168.1.10 local-as 200 no-prepend replace-as  
00:16:35: %SYS-5-CONFIG\_I: Configured from console by console  
00:16:35: %BGP-5-ADJCHANGE: neighbor 192.168.1.10 Down Local AS change[OK]  
00:17:14: %BGP-5-ADJCHANGE: neighbor 192.168.1.10 Up  
R2#  
  
接著我們來看看每個Router上的BGP Table  
  
R1#sh ip bgp  
BGP table version is 8, local router ID is 10.3.3.11  
Status codes: s suppressed, d damped, h history, \* valid, > best, i - internal,  
 r RIB-failure, S Stale  
Origin codes: i - IGP, e - EGP, ? - incomplete  
  
 Network Next Hop Metric LocPrf Weight Path  
\*> 10.3.3.11/32 0.0.0.0 0 32768 i  
\*>i10.3.3.22/32 192.168.1.2 0 100 0 i  
**\*>i10.3.3.33/32 192.168.1.10 0 100 0 300 i**  
\* i192.168.1.0/30 192.168.1.2 0 100 0 ?  
\*> 0.0.0.0 0 32768 ?  
\*>i192.168.1.8/30 192.168.1.2 0 100 0 ?  
  
R2#sh ip bgp  
BGP table version is 8, local router ID is 10.3.3.22  
Status codes: s suppressed, d damped, h history, \* valid, > best, i - internal,  
 r RIB-failure, S Stale  
Origin codes: i - IGP, e - EGP, ? - incomplete  
  
 Network Next Hop Metric LocPrf Weight Path  
\*>i10.3.3.11/32 192.168.1.1 0 100 0 i  
\*> 10.3.3.22/32 0.0.0.0 0 32768 i  
**\*> 10.3.3.33/32 192.168.1.10 0 0 300 i**  
\* i192.168.1.0/30 192.168.1.1 0 100 0 ?  
\*> 0.0.0.0 0 32768 ?  
\* 192.168.1.8/30 192.168.1.10 0 0 300 ?  
\*> 0.0.0.0 0 32768 ?  
  
R3#sh ip bgp  
BGP table version is 12, local router ID is 10.3.3.33  
Status codes: s suppressed, d damped, h history, \* valid, > best, i - internal,  
 r RIB-failure, S Stale  
Origin codes: i - IGP, e - EGP, ? - incomplete  
  
 Network Next Hop Metric LocPrf Weight Path  
**\*> 10.3.3.11/32 192.168.1.9 0 200 i  
\*> 10.3.3.22/32 192.168.1.9 0 0 200 i**  
\*> 10.3.3.33/32 0.0.0.0 0 32768 i  
\*> 192.168.1.0/30 192.168.1.9 0 0 200 ?  
\* 192.168.1.8/30 192.168.1.9 0 0 200 ?  
\*> 0.0.0.0 0 32768 ?  
  
各位可以仔細觀察一下這幾個BGP Table中的AS-Path變化，不論是R1, R2 or R3，AS-Path都只有一個AS了，因此各位可以想像成是當R2 advertise BGP routes到R1時，只prepend AS200而不再prepend AS100，也就是只利用AS200直接"replace" AS100，這樣各位會比較容易記起來!  
  
  
  
**dual-as**  
  
Configure the EBGP neighbor to establish a peering session using the real AS number(from the local BGP routing process) or by using the AS number configured with the **ip-address** argument(**local-as**)  
  
最後，我們來談到dual-as這個參數，這個參數有沒有使用對於BGP Table沒有太大的差異，事實上這個參數是讓neighbor可以同時接受使用不同的AS來建立bgp session(在本例中，R2可以使用AS100 or AS200來跟R3建立BGP session，也就是R3那端的bgp configure中的neighbor X.X.X.X remote-as後面可接100 or 200)；不過就我實驗的結果來看，似乎從idle到established完全的狀態會比一般的設定來得久，超過50秒甚至超過1分鐘以上才完成，各位如果有任何這方面的實務使用心得，歡迎給我一些回饋，讓更多人對這些參數的應用有更深一步的認知。

CCIE#11440 (R&S, SP)
CCSI#31346
