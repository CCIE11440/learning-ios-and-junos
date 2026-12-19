---
title: "Nagle's algorithm"
date: 2009-07-29
original_url: https://ccie11440.blogspot.com/2009/07/nagles-algorithm.html
source: https://ccie11440.blogspot.com/
---

# Nagle's algorithm

### From Wikipedia, the free encyclopedia

**Nagle's algorithm**, named after [John Nagle](http://en.wikipedia.org/w/index.php?title=John_Nagle&action=edit&redlink=1 "John Nagle (page does not exist)"), is a means of improving the efficiency of [TCP/IP](http://en.wikipedia.org/wiki/TCP/IP "TCP/IP") networks by reducing the number of packets that need to be sent over the network.

Nagle's document, *Congestion Control in IP/TCP Internetworks* ([RFC896](http://rfc.net/rfc896.html "http://rfc.net/rfc896.html")) describes what he called the 'small packet problem', where an application repeatedly emits data in small chunks, frequently only 1 [byte](http://en.wikipedia.org/wiki/Byte "Byte") in size. Since [TCP](http://en.wikipedia.org/wiki/Transmission_Control_Protocol "Transmission Control Protocol") packets have a 40 byte header (20 bytes for TCP, 20 bytes for [IPv4](http://en.wikipedia.org/wiki/IPv4 "IPv4")), this results in a 41 byte packet for 1 byte of useful information, a huge overhead. This situation often occurs in [Telnet](http://en.wikipedia.org/wiki/Telnet "Telnet")sessions, where most keypresses generate a single byte of data which is transmitted immediately. Worse, over slow links, many such packets can be in transit at the same time, potentially leading to [congestion collapse](http://en.wikipedia.org/wiki/Congestion_collapse "Congestion collapse").

Nagle's algorithm works by [coalescing](http://en.wiktionary.org/wiki/coalesce "wikt:coalesce") a number of small outgoing messages, and sending them all at once. Specifically, as long as there is a sent packet for which the sender has received no acknowledgment, the sender should keep buffering its output until it has a full packet's worth of output, so that output can be sent all at once.

CCIE#11440 (R&S, SP)
CCSI#31346
