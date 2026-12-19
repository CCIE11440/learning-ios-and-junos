---
title: "Multilink Frame-Relay"
date: 2008-08-08
original_url: https://ccie11440.blogspot.com/2008/08/multilink-frame-relay.html
source: https://ccie11440.blogspot.com/
---

各位可能用過Multilink PPP，不過可能沒有用過Multilink Frame-Relay，不過只要是R/S CCIE Candidates一定會聽過，因為這個topic近年來可以說是重點項目。  
  
假設現在有兩個Router R1和R2，分別利用兩個Serial Interface對連，以下就是Multilink Frame-Relay的Sample Configuration:  
  
`R1(config)#frame-relay switching  
R1(config)int mfr 1  
R1(config-if)#frame intf-type dce  
R1(config)#int mfr 1.1 point-to-point  
R1(config-subif)#ip address 10.1.1.1 255.255.255.252  
R1(config-subif)#frame-relay interface-dlci 102  
R1(config-fr-dlci)#exit  
R1(config-subif)#bandwidth 512  
  
R1(config)#int s0/0/0  
R1(config-if)#encapsulation frame-relay mfr 1  
R1(config)#int s0/0/1  
R1(config-if)#encapsulation frame-relay mfr 1  
  
R2(config)#frame-relay switching  
R2(config)int mfr 1  
R2(config)#int mfr 1.1 point-to-point  
R2(config-subif)#ip address 10.1.1.2 255.255.255.252  
R2(config-subif)#frame-relay interface-dlci 102  
  
R2(config)#int s0/0/0  
R2(config-if)#encapsulation frame-relay mfr 1  
R2(config)#int s0/0/1  
R2(config-if)#encapsulation frame-relay mfr 1`

CCIE#11440 (R&S, SP)
CCSI#31346
