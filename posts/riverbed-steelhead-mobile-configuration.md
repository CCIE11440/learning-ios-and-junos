---
title: "Riverbed Steelhead Mobile Configuration Steps"
date: 2009-08-05
original_url: https://ccie11440.blogspot.com/2009/08/riverbed-steelhead-mobile-configuration.html
source: https://ccie11440.blogspot.com/
---

1. Create MSI package and Endpoint and Acceleration policies on the Steelhead Mobile Controller

2. The MSI software package is **pushed** to the Steelhead Mobile Client(the endpoint) and installed.

3. Once connected, the Steelhead Mobile Controller utilizes the Deployment ID(DID) to link the Endpoint and Acceleration policies to the Mobile Client.

4. The Assignment occurs when an Endpoint or Acceleration policy is matched to a DID.

![](http://www.riverbed.com/products/steelhead_mobile/images/shm-deployment.jpg)

CCIE#11440 (R&S, SP)
CCSI#31346
