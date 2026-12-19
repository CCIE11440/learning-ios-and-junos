---
title: "Understanding BGP TTL Security - Packet Life"
date: 2009-11-23
original_url: https://ccie11440.blogspot.com/2009/11/understanding-bgp-ttl-security-packet.html
source: https://ccie11440.blogspot.com/
---

[Understanding BGP TTL Security - Packet Life](http://packetlife.net/blog/2009/nov/23/understanding-bgp-ttl-security/)

By default, IOS sends BGP messages to EBGP neighbors with an IP time-to-live (TTL) of 1. (This can be adjusted with ***ebgp-multihop***attached to the desired neighbor or peer group under BGP configuration.) Sending BGP messages with a TTL of one requires that the peer be directly connected, or the packets will expire in transit. Likewise, a BGP router will only accept incoming BGP messages with a TTL of 1 (or whatever value is specified by ***ebgp-multihop***), which can help mitigate spoofing attacks.

However, there is an inherent vulnerability to this approach: it is trivial for a remote attacker to adjust the TTL of sent packets so that they appear to originating from a directly-connected peer.

![ttl-security1.png](http://packetlife.net/media/blog/attachments/277/ttl-security1.png)

By spoofing legitimate-looking packets toward a BGP router at high volume, a denial of service (DoS) attack may be accomplished.

A very simple solution to this, as discussed in [RFC 3682](http://tools.ietf.org/html/rfc3682), is to invert the direction in which the TTL is counted. The maximum value of the 8-bit TTL field in an IP packet is 255; instead of accepting only packets with a TTL set to 1, we can accept only packets with a TTL of 255 to ensure the originator really is exactly one hop away. This is accomplished on IOS with the TTL security feature, by appending ***ttl-security hops*** to the BGP peer statement.

![ttl-security2.png](http://packetlife.net/media/blog/attachments/278/ttl-security2.png)

Only BGP messages with an IP TTL greater than or equal to 255 minus the specified hop count will be accepted. [TTL security](http://www.cisco.com/en/US/docs/ios/12_3t/12_3t7/feature/guide/gt_btsh.html) and EBGP multihop are mutually exclusive; ***ebgp-multihop*** is no longer needed when TTL security is in use.

Examples

The following example sets the expected incoming TTL value for a directly connected eBGP peer. The hop-count argument is set to 2 configuring BGP to only accept IP packets with a TTL count in the header that is equal to or greater than 253. If the 10.1.1.1 neighbor is more than 2 hops away, the peering session will not be accepted.

```
neighbor 10.1.1.1 ttl-security hops 2
```

CCIE#11440 (R&S, SP)
CCSI#31346
