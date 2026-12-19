---
title: "Riverbed Steelhead Enhanced Auto-Discovery(EAD) - The Structure of a Probe Response"
date: 2009-08-10
original_url: https://ccie11440.blogspot.com/2009/08/riverbed-steelhead-enhanced-auto.html
source: https://ccie11440.blogspot.com/
---

![](../assets/riverbed-steelhead-enhanced-auto/01.jpg)[![](../assets/riverbed-steelhead-enhanced-auto/02.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi04Y3Q1ligzeHwv1Ezbq3g0XXidxxeN_z-hG3-kOYpuIiWv_Sfn_kXl-6LWa8DLWtllNGRlwJy7GsLpLsyPeXCrBAsS5cLN2rwEQRqUz_Q-dFJixwSp5Dn5iE-ftAonzWVqOSfGg/s1600-h/EAD_Sniffer.jpg)

**Standard probe:**

**0x4c = Riverbed Probe Option**

**0x0e = Length (14 bytes)**

0x11 = Type/Version

0x11 = Current TTL/Max TTL

0x0a – 0xed = Client SH in-path IP (10.0.103.237)

0x0a – 0xee = Server SH in-path IP (10.0.103.238)

0x1e – 0x78 = In-path port number (7800)

Note: Port 7800 for internal channel

**Port 7801 for out-of-path channel**

**Additional probe:**

0x4c = Riverbed Probe Option

**0x04 = Length (4 bytes)**

0x0e = Version/Type

0x01 = Info field indicating server SH connected to server already

(This value will be 0x0d in 5.x which also indicates the server SH supports transparency mode)

CCIE#11440 (R&S, SP)
CCSI#31346
