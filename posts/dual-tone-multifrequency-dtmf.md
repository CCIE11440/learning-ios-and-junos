---
title: "雙音多頻信號(Dual-Tone MultiFrequency, DTMF) vs 脈衝式撥號(Pulse Dialing)"
date: 2007-11-24
original_url: https://ccie11440.blogspot.com/2007/11/dual-tone-multifrequency-dtmf.html
source: https://ccie11440.blogspot.com/
---

**雙音多頻信號（DTMF）：**  

雙音多頻式電話，見下圖，顧名思義是建基於雙音調、多頻率 (Dual Tone Multi-Frequency, DTMF) 的概念。這種技術與傳統的十位脈衝式電話中以電脈衝的形式傳送訊號有所不同，DTMF電話所撥出的每個數字都由兩個音調組成，並以可聽得到的音調傳送到電話交換機。

![](http://macao.communications.museum/images/exhibits/small/2_6_1_4.png)

雙音多頻式電話

DTMF電話配有一個按鍵式的撥號盤，上面有0至9的撥號數字，另外還有星號“\*”及井號“#”用作完成一些特定的功能。如下圖所示，按鍵是以四列三行的二維陣列形式排列，對於每一列或行，都有特定頻率的音調。行的音調頻率較高而列的音調頻率則較低。當某一按鍵被按下時，由兩個不同頻率所組成的雙音調訊號會產生，這兩個頻率一個屬於低頻率群組而另一個則屬於高頻率群組。就是這個原因，所以我們才稱這種技術為“雙音多頻”。在這種技術中，由7個不同頻率的音調 (4個列頻率 ＋ 3個行頻率) 可組成12種不同的頻率組合 (4 x 3)。舉例來說，若我們按下按鍵“5”，由770 Hz及1336 Hz組成的音調訊號會一起被傳送到電話交換機譯碼再分辨出所撥的是哪一個號碼。

![](http://macao.communications.museum/images/exhibits/small/2_6_1_5_chi.png)

按鍵號碼及其對應的頻率對應表

  
**脈衝式撥號（PULSE DIALING）：**  
使用於較老式的轉盤式號碼盤. 電話機，當號碼盤轉動時，以脈衝的多寡代表所播出的號碼。

CCIE#11440 (R&S, SP)
CCSI#31346
