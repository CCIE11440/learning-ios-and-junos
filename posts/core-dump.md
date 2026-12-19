---
title: "Core Dump"
date: 2008-08-11
original_url: https://ccie11440.blogspot.com/2008/08/core-dump.html
source: https://ccie11440.blogspot.com/
---

利用FTP上傳的方式可以將Cisco重要的exception log file自動傳到FTP Server上：  
  
`R1(config)#exception core-file DUMP  
R1(config)#exception protocol ftp  
R1(config)#ip ftp username cisco  
R1(config)#ip ftp password cisco  
R1(config)#exception dump 100.100.100.100`

CCIE#11440 (R&S, SP)
CCSI#31346
