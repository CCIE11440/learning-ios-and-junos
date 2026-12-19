---
title: "How to block routers sending CSNP in IS-IS MultiAccess Network?"
date: 2008-08-16
original_url: https://ccie11440.blogspot.com/2008/08/how-to-block-routers-sending-csnp-in-is.html
source: https://ccie11440.blogspot.com/
---

在IS-IS broadcast網路中如果只有一個設備，那麼我們可以利用修改IS-IS network type的方式來加速收歛時間，因為不需要選擇DIS，也避免了DIS定期發出CSNP的flooding，簡化了SPF的計算。  
  
`R1(config)#int f0/0.1  
R1(config-if)#is-is network point-to-point  
  
R2(config)#int f0/0.1  
R2(config-if)#is-is network point-to-point`  
  
PS:這個方式不能使用於Frame Relay NBMA介面上

CCIE#11440 (R&S, SP)
CCSI#31346
