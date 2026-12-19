---
title: "PIM-DM Pruning"
date: 2012-02-01
original_url: https://ccie11440.blogspot.com/2012/02/pim-dm-pruning.html
source: https://ccie11440.blogspot.com/
---

PIM-DM sends Prune messages under the following conditions:  

* Traffic arriving on non-RPF point-to-point interfaces
* Leaf router and no directly connect receivers
* Non-Leaf router on a point-to-point link that has received a Prune from its neighbor
* Non-Leaf router on a LAN segment (with no directly connected receivers) that has received a Prune from a neighbor on the LAN segment and another neighbor on the LAN segment does not override the Prune.

CCIE#11440 (R&S, SP)
CCSI#31346
