---
title: "一次性密碼(One-time password, OTP)"
date: 2008-02-12
original_url: https://ccie11440.blogspot.com/2008/02/one-time-password-otp.html
source: https://ccie11440.blogspot.com/
---

一次性密碼(One-time password, OTP)的產生方式，主要是以時間差做為伺服器與密碼產生器的同步條件，密碼產出器在使用者有登入需求時，將亂數產出只可使用一次的密碼，用以解決密碼容易遭到破解的問題。  
  
現有提供一次性密碼技術的廠商包括RSA、Authenex、ActiveCard等。  
  
OTP一般分為計次使用以及計時使用兩種，計次使用的OTP產出後，可在不限時間內使用；計時使用的OTP則可設定密碼有效時間，從30秒到兩分鐘不等。歐陽宏明說，當使用者登入釣魚攻擊的假網頁後，駭客將可在密碼有效期間內登入認證伺服器，獲取所想要的個人資訊或進行不當行為。

CCIE#11440 (R&S, SP)
CCSI#31346
