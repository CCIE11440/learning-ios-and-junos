---
title: "How to use SecureCRT to access your AWS EC2 instance ?"
date: 2014-03-14
original_url: https://ccie11440.blogspot.com/2014/03/how-to-use-securecrt-w-private-key-to.html
source: https://ccie11440.blogspot.com/
---

![](../assets/how-to-use-securecrt-w-private-key-to/01.jpg)

Cloud era is coming, so its time to learn those you are not familiar with.  
  
Amazon Web Services, aka AWS, nevertheless to say is the No.1 cloud service you should know immediately now.  
  
  
  
  
AWS is offering a free usage tier for new AWS customers. Per month. You can try it for free, just apply for the service and register an account then you can learn it by yourslef!  
  

[![http://aws.amazon.com/free/](http://4.bp.blogspot.com/-AOiCEldLBZE/UyLXFQme4xI/AAAAAAAFEKY/M8xUWPf1PDs/s1600/aws.PNG)](http://aws.amazon.com/free/)

﻿

However, not all things are so smoothly in my first time.

I encountered a problem when I connect to any instance by the Java SSH client provided by AWS.

As you see, I created three instance for practice as below:

[![](http://2.bp.blogspot.com/-c3iguz6Cfq4/UyLYckqsqeI/AAAAAAAFEKk/gY6dNGbzX0I/s1600/aws1.PNG)](http://2.bp.blogspot.com/-c3iguz6Cfq4/UyLYckqsqeI/AAAAAAAFEKk/gY6dNGbzX0I/s1600/aws1.PNG)

When you pressed the "Connect" button above the instance list, then it will pop a windows as blow:

[![](http://4.bp.blogspot.com/-qXmL0beCZA8/UyLZTDGpDzI/AAAAAAAFEK0/OyXZQIwqUKI/s1600/aws2.PNG)](http://4.bp.blogspot.com/-qXmL0beCZA8/UyLZTDGpDzI/AAAAAAAFEK0/OyXZQIwqUKI/s1600/aws2.PNG)

You will have two options to access your instance directly:

1. Standalone SSH client

2. Java SSH client - MindTerm

In order to start quickly, so I select the second option to see how it works:

[![](http://3.bp.blogspot.com/-GgOXw5TE2v4/UyLaLUT3qFI/AAAAAAAFELA/JJ4Ssenqevw/s1600/aws3.PNG)](http://3.bp.blogspot.com/-GgOXw5TE2v4/UyLaLUT3qFI/AAAAAAAFELA/JJ4Ssenqevw/s1600/aws3.PNG)

You should have a private key when you apply AWS EC2 service, you must fill the directory path of the private key you saved, then click the button "Launch SSH Client"

Then please wait at least 10 seconds or more...you will see the application called MindTerm as below, and you should click Yes for all the prompt to add hosts and create the directoy for you, after that, I got the error message pop-up windows...

I tried to connect other unix based instance and all instance have the same problem (including use my MBA the problem still exists). I am thinking that when I became too old to work, I should apply for QA job ... I always met issues when trying new technology :)

That's why I wrote this post to share with you, if you met the same problem with me, I would suggest to use the most popular SSH client - SecureCRT to access your AWS instance:

1. Please type the IP(in this case, my instance IP address is 54.255.134.96) in the field of "Hostname"   
  
2. Enter the username provided by AWS(in this case, ubuntu is my username, you can see that message prompt from the pop-up windows: [ubuntu@54.255.134.96](mailto:ubuntu@54.255.134.96))  
  
3. Choose "PublicKey" option then Click "Properties"  

[![](http://4.bp.blogspot.com/-3q3xdvkajEY/UyLeuzXWRbI/AAAAAAAFELk/riZIDJBdKqc/s1600/aws6.PNG)](http://4.bp.blogspot.com/-3q3xdvkajEY/UyLeuzXWRbI/AAAAAAAFELk/riZIDJBdKqc/s1600/aws6.PNG)

4. Select "Use session public key setting", and choose the private key in your machine then click "OK"

[![](http://3.bp.blogspot.com/-w3IKMWc782E/UyLfewsMqPI/AAAAAAAFELs/p8I0x1zKHaM/s1600/aws7.PNG)](http://3.bp.blogspot.com/-w3IKMWc782E/UyLfewsMqPI/AAAAAAAFELs/p8I0x1zKHaM/s1600/aws7.PNG)

Congratulation!  You can start to use this instance in AWS for free ~

[![](http://3.bp.blogspot.com/-DVd1G26AfIQ/UyLkR6FL_CI/AAAAAAAFEME/7Y9FwxtjYwI/s1600/aws9.PNG)](http://3.bp.blogspot.com/-DVd1G26AfIQ/UyLkR6FL_CI/AAAAAAAFEME/7Y9FwxtjYwI/s1600/aws9.PNG)

  

CCIE#11440 (R&S, SP)
CCSI#31346
