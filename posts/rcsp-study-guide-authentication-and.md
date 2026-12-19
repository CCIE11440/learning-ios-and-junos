---
title: "RCSP Study Guide - Authentication and Authorization"
date: 2009-08-03
original_url: https://ccie11440.blogspot.com/2009/08/rcsp-study-guide-authentication-and.html
source: https://ccie11440.blogspot.com/
---

**Authentication**

The Steelhead appliance can use a RADIUS or TACACS+ authentication system for logging in administrative and monitor users. The following methods for user authentication are provided with the Steelhead appliance:

**• Local**

**• RADIUS**

**• TACACS+**

When configuring the authentication server, it is important to specify the service **rbt-exec** along with the appropriate custom attributes for authorization. Authorization can be based on either the admin account or the monitor user account by using **local-user-name=admin** or **local-username=monitor**, respectively.

CCIE#11440 (R&S, SP)
CCSI#31346
