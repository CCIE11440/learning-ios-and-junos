---
title: "緊急回應定位(Emergency Response Location, ERL) vs 緊急定位辨識號碼(Emergency Location Identification Number, ELIN)"
date: 2007-11-22
original_url: https://ccie11440.blogspot.com/2007/11/emergency-response-location-erl-vs.html
source: https://ccie11440.blogspot.com/
---

**緊急回應定位(Emergency Response Location, ERL)**指的是緊急電話(911/119)撥打的所在位置。在網路電話網路中常見VoIP號碼可攜，來電號碼並非總是代表緊急電話所在位置，因為發話者維持相同的代表號不論他們真實的所在位置。將設備及Port與一個ERL群組產生關聯性讓ERL可以被使用於號碼可攜網路中。  
  
**緊急定位辨識號碼(Emergency Location Identification Number, ELIN)**是一個NANP(North American Numbering Plan)電話號碼用來使得緊急電話被導引至適當的PSAP。在一個可攜號碼網路中，來電號碼(Automatic Number Identification, ANI)是使用者所使用的可攜號碼，當通話被傳送至PSAP時，來電號碼就會被ELIN所取代。這樣的取代使得PSAP可以紀錄來電號碼並且可以回撥如果有這方面的需求時。每一個ERL都有一個唯一的ELIN相關聯。當一個漫遊的使用者登入網路電話系統時，這個網路電話號碼的ELIN就會根據網路電話連接的Port上相關聯的ERL而被確認。

CCIE#11440 (R&S, SP)
CCSI#31346
