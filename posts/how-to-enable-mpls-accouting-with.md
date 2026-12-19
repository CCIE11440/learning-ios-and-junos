---
title: "How to enable MPLS Accouting with Netflow Feature?"
date: 2008-10-18
original_url: https://ccie11440.blogspot.com/2008/10/how-to-enable-mpls-accouting-with.html
source: https://ccie11440.blogspot.com/
---

如果要讓Netflow支援MPLS這種比較進階的traffic flow，就必須使用version 9。  
建議各位可以參考以下幾份文章：  
  
MPLS Egress NetFlow Accounting  
http://ciscosystems.com/en/US/docs/ios/12\_0st/12\_0st10/feature/guide/egress.html  
  
Configuring MPLS Egress NetFlow Accounting  
http://www.cisco.com/en/US/docs/ios/12\_4/netflow/configuration/guide/onf\_dmeg.html  
  
MPLS-aware NetFlow  
http://www.cisco.com/en/US/docs/ios/12\_0s/feature/guide/fsmnf24.html  
  
Configuring MPLS-aware NetFlow  
http://www.cisco.com/en/US/docs/ios/12\_4/netflow/configuration/guide/onf\_dmnf.html  
  
假設現在題目要求在Serial 0/0介面上進行MPLS Label Accounting，同時要將資料輸出到100.1.1.1 Port 1001這台Netflow Server：  
  
`interface Serial0/0  
ip route-cache flow  
mpls netflow egress  
!  
ip flow-export version 9  
ip flow-export destination 100.1.1.1 1001  
ip flow-cache mpls label-positions`

CCIE#11440 (R&S, SP)
CCSI#31346
