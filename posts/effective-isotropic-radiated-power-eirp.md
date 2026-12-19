---
title: "有效全向輻射功率(Effective Isotropic Radiated Power, EIRP)"
date: 2008-02-14
original_url: https://ccie11440.blogspot.com/2008/02/effective-isotropic-radiated-power-eirp.html
source: https://ccie11440.blogspot.com/
---

衛星通信中的一種重要參數。有效全向輻射功率EIRP為衛星轉發器在指定方向上的輻射功率。它為天線增益與功放輸出功率之對數和，單位為dBW。EIRP的計算公式為 EIRP = P Loss + 式中的P為放大器的輸出功率，Loss為功放輸出端與天線饋源之間的饋線損耗， 為衛星天線的發送增益。   
  
透過對比同一顆通信衛星的C頻段EIRP分佈圖和Ku頻段EIRP分佈圖可知，C頻段轉發器的服務區大，通常覆蓋幾乎所有的可見陸地，適用於遠距離的國際或洲際業務；Ku頻段轉發器的服務區小，通常只覆蓋一個大國或數個小國，只適用於國內業務。C頻段轉發器的EIRP通常為36到42dBW，G/T通常為-5到+1dB/k，地面天線的口徑一般不小於1.8米；Ku頻段轉發器的EIRP通常為44到56dBW，G/T通常為-2到+8dB/k，地面天線口徑有可能小於1米。另一方面，C頻段因為電波傳播通常不受氣候條件的影響，適用於可靠性較高的業務；Ku頻段轉發器則因電波傳播可能遭受降雨衰耗的影響，只適用於建網條件較差、天線尺寸和成本受限的業務。   
  
來自EEWiki.

CCIE#11440 (R&S, SP)
CCSI#31346
