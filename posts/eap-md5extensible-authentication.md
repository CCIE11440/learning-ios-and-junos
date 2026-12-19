---
title: "EAP-MD5(Extensible Authentication Protocol-Message Digest 5)"
date: 2008-12-11
original_url: https://ccie11440.blogspot.com/2008/12/eap-md5extensible-authentication.html
source: https://ccie11440.blogspot.com/
---

EAP-MD5, defined in RFC 3748, is the only IETF Standards Track based EAP method. It offers minimal security; the MD5 hash function is vulnerable to dictionary attacks, and does not support key generation, which makes it unsuitable for use with dynamic WEP, or WPA/WPA2 enterprise. EAP-MD5 differs from other EAP methods in that it only provides authentication of the EAP peer to the EAP server but not mutual authentication. By not providing EAP server authentication, this EAP method is vulnerable to man-in-the-middle attacks.

CCIE#11440 (R&S, SP)
CCSI#31346
