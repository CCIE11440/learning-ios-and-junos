---
title: "Dial Peer Hunting Group Selection Order"
date: 2009-02-03
original_url: https://ccie11440.blogspot.com/2009/02/dial-peer-hunting-group-selection-order.html
source: https://ccie11440.blogspot.com/
---

Gateway(config)#dial-peer hunt <0-7>

<0-7> Dial-peer hunting choices, listed in hunting order within each choice:

* 0: Longest match in the phone number, explicit preference, random selection. ***(This is the default hunt-order number.)***
* 1: Longest match in the phone number, explicit preference, least recent use.
* 2: Explicit preference, longest match in the phone number, random selection.
* 3: Explicit preference, longest match in the phone number, least recent use.
* 4: Least recent use, longest match in the phone number, explicit preference.
* 5: Least recent use, explicit preference, longest match in the phone number.
* 6: Random selection.
* 7: Least recent use.

CCIE#11440 (R&S, SP)
CCSI#31346
