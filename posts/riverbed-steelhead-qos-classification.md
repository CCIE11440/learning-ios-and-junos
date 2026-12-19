---
title: "Riverbed Steelhead QoS Classification for the FTP Data Channel"
date: 2009-12-15
original_url: https://ccie11440.blogspot.com/2009/12/riverbed-steelhead-qos-classification.html
source: https://ccie11440.blogspot.com/
---

**QoS Classification for the FTP Data Channel**

When configuring QoS classification for FTP, the QoS rules differ depending on whether the FTP data channel is using active or passive FTP. Active versus passive FTP determines whether the FTP client or the FTP server select the port connection for use with the data channel, which has implications for QoS classification.

[![](../assets/riverbed-steelhead-qos-classification/01.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhKsmrvsr295EF2SfPjpmr7hqxAd9jWGHfhpw0LkOEDmhJry3xhgBekxTwIi7p5Bka58MPnsmLF9zjFuvlTX10ic5HZDTbGEbYhEcb4VAztsjNU9Vzf3ErBdvoO05qWYPV6eLdDVg/s1600-h/ACTIVE_PASSIVE_FTP.jpg)

**Active FTP Classification**

With active FTP, the FTP client logs in and issues the PORT command, informing the server which port it must use to connect to the client for the FTP data channel. Next, the FTP server initiates the connection towards the client. From a TCP perspective, the server and the client swap roles: The FTP server becomes the client because it sends the SYN packet, and the FTP client becomes the server because it receives the SYN packet.  
Although not defined in the RFC, most FTP servers use source port 20 for the active FTP data channel. For active FTP, configure a QoS rule on the server-side Steelhead appliance to match source port 20. On the client-side Steelhead appliance, configure a QoS rule to match destination port 20.  
  
  
**Passive FTP Classification**  
With passive FTP, the FTP client initiates both connections to the server. First, it requests passive mode by issuing the PASV command after logging in. Next, it requests a port number for use with the data channel from the FTP server. The server agrees to this mode, selects a random port number, and returns it to the client. Once the client has this information, it initiates a new TCP connection for the data channel to the server-assigned port. Unlike active FTP, there is no role swapping and the FTP client initiates the SYN packet for the data channel.  
It is important to note that the FTP client receives a random port number from the FTP server. Because the FTP server cannot return a consistent port number to use with the FTP data channel, RiOS does not support QoS Classification for passive FTP in versions earlier than RiOS v4.1.8, v5.0.6, or v5.5.1. Newer RiOS releases support passive FTP and the QoS Classification configuration for passive FTP is the same as active FTP.  
When configuring QoS Classification for passive FTP, port 20 on both the server and client-side Steelhead appliances simply means the port number being used by the data channel for passive FTP, as opposed to the literal meaning of source or destination port 20.

CCIE#11440 (R&S, SP)
CCSI#31346
