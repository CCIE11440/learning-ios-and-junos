---
title: "柔和噪音產生器(Comfort Noise Generator, CNG)"
date: 2007-11-23
original_url: https://ccie11440.blogspot.com/2007/11/comfort-noise-generator-cng.html
source: https://ccie11440.blogspot.com/
---

VoP是支援採用語音行為探測(VAD)的模式。在一般的電話通話過程中，50%或更多的時間都沒有語音信號，只有一些背景噪聲。如果在一個時間內沒有語音信號，可以不用傳送數據包。這會大幅降低對RTP處理器和網路呼叫客戶端的要求。在這種模式下運行時，通常感覺上語音品質比較差。但**柔和噪音產生器(Comfort noise Generator)**能藉由添加背景噪音來改善聲音效果，因為在話音間斷期間完全沒有聲音會讓人感覺不舒服。  
  
因此，在進行網路閘道設計時，確定在何處產生RTP以及是否啟用VAD對設計工程師而言都非常重要，這些都會大幅影響VoP網路閘道設計的整體品質。

CCIE#11440 (R&S, SP)
CCSI#31346
