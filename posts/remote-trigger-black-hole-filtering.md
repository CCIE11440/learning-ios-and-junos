---
title: "Remote Trigger Black Hole Filtering"
date: 2013-03-10
original_url: https://ccie11440.blogspot.com/2013/03/remote-trigger-black-hole-filtering.html
source: https://ccie11440.blogspot.com/
---

## Remotely Triggered Blackhole Filtering

* We will use BGP to trigger a network wide response to an attack
* A simple static route and BGP will enable a network-wide destination address blackhole as fast as iBGP can update the network
* This provides a tool that can be used to respond to security related events and forms a foundation for other remote triggered uses
* Often referred to as RTBH

[![](http://4.bp.blogspot.com/-TeE_yR4Yq50/UTxfmxGBu_I/AAAAAAAEOrI/EyecwC4KAbU/s640/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.25.02.png)](http://4.bp.blogspot.com/-TeE_yR4Yq50/UTxfmxGBu_I/AAAAAAAEOrI/EyecwC4KAbU/s1600/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.25.02.png)

### Step 1: Prepare All the Routers with Trigger

* Select a small block that will not be used for anything other than blackhole filtering; test Net (192.0.2.0/24) is optimal since it should not be in use
* Put a static route with a /32 from Test-Net—192.0.2.0/24 to Null 0 on every edge router on the network

ip route 192.0.2.1 255.255.255.255 Null0   
  

[![](http://4.bp.blogspot.com/-xkuk7prOjWw/UTxgFWVgfTI/AAAAAAAEOrY/gsWelPbCCtA/s640/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.27.04.png)](http://4.bp.blogspot.com/-xkuk7prOjWw/UTxgFWVgfTI/AAAAAAAEOrY/gsWelPbCCtA/s1600/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.27.04.png)

### Step 2: Prepare the Trigger Router

  

* The Trigger Router Is the Device That Will Inject the iBGP Announcement into the ISP’s Network
* Should be part of the iBGP mesh—but does not have to accept routes
* Can be a separate router (recommended)
* Can be a production router
* Can be a workstation with Zebra/Quagga (interface with Perl scripts and other tools)

[![](http://2.bp.blogspot.com/-VEC3pasRl4Q/UTxg-_qFs9I/AAAAAAAEOrg/2G5fSc_50ww/s640/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.31.03.png)](http://2.bp.blogspot.com/-VEC3pasRl4Q/UTxg-_qFs9I/AAAAAAAEOrg/2G5fSc_50ww/s1600/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.31.03.png)

### Step 3: Activate the Blackhole

* Add a static route to the destination to be blackholed; the static is added with the “tag 66” to keep it separate from other statics on the router

ip route 172.19.61.1 255.255.255.255 Null0 Tag 66

* BGP advertisement goes out to all BGP speaking routers
* Routers received BGP update, and “glue” it to the existing static route; due to recursion, the next-hop is now Null0

[![](http://1.bp.blogspot.com/-eWVrgXWRoeo/UTxhs7cciyI/AAAAAAAEOro/CO7OSbpwPrY/s640/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.33.56.png)](http://1.bp.blogspot.com/-eWVrgXWRoeo/UTxhs7cciyI/AAAAAAAEOro/CO7OSbpwPrY/s1600/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.33.56.png)

### Customer Is DOSed (After) Packet Drops Pushed to the Edge

[![](http://1.bp.blogspot.com/-7q7tzxpNObE/UTxiWE5U40I/AAAAAAAEOrw/w-lFv5ZSTBc/s640/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.36.44.png)](http://1.bp.blogspot.com/-7q7tzxpNObE/UTxiWE5U40I/AAAAAAAEOrw/w-lFv5ZSTBc/s1600/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7+2013-03-10+%E4%B8%8B%E5%8D%886.36.44.png)

CCIE#11440 (R&S, SP)
CCSI#31346
