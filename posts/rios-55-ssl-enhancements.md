---
title: "RiOS 5.5 SSL Enhancements"
date: 2009-08-21
original_url: https://ccie11440.blogspot.com/2009/08/rios-55-ssl-enhancements.html
source: https://ccie11440.blogspot.com/
---

[![](../assets/rios-55-ssl-enhancements/01.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhtoOzll89solJCRK236pa-rpOrZS3kw44FE4m1hwjeKcoqDzjBVq5DAEe1edZNUyiNmhPdKhl110YN-ssNRNqvo6hNxZnwXUehAppJkLloMMsahzEAfchnsoHRX_BqYdm7tpiTSQ/s1600-h/riverbed_ssl.jpg)  

With 5.0, we have SSL auto-discovery so that administrators can whitelist or blacklist peers very easily and the peers are automatically discovered upon the first SSL connection and appear in the self-signed peer gray list. You simply mark them as trusted. **The connections are not optimized until after you move the peers to the trusted** **whitelist****.** Both the client-side and server-side Steelhead appliances must use RiOS 5.0 or later.

**•****SSL Certificates and private keys copied to server-side Steelhead appliance  
(no certificate faking in branch offices)**

•Auto-discovery of SSL Steelhead peers with gray-list capability

•Automatic optimization of SSL traffic

•Support for certificate domain wildcards

CCIE#11440 (R&S, SP)
CCSI#31346
