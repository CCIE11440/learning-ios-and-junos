---
title: "MPLS FAQ For Beginners"
date: 2007-10-12
original_url: https://ccie11440.blogspot.com/2007/10/mpls-faq-for-beginners.html
source: https://ccie11440.blogspot.com/
---

...(略)  
  
Q. What protocol and port numbers do LDP and TDP use to distribute labels to LDP/TDP peers?  
  
A. **LDP uses TCP port 646, and TDP uses TCP port 711**. These ports are opened on the router interface only when mpls ip is configured on the interface. The use of TCP as a transport protocol results in reliable delivery of LDP/TDP information with robust flow control and congestion handling mechanisms.  
  
...(略)

CCIE#11440 (R&S, SP)
CCSI#31346
