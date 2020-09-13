# Weeks 1 & 2 - Project 1
## 8/31/20
The first day back to classes was mainly focused on getting back up to speed and re-familiarizing myself with vyos.
* [[https://github.com/jwajer/sec-440/wiki/Project-1-Redundancy-Notes]]
* Got vyos1 up and running with port forwarding and NAT source and destination rules
* Many commands are different in the new version of vyos, which took a little bit of time to get adjusted to
* Repeated the same process with vyos2
* Set SSH to listen on 10.0.5.2 and .3 for vyos1 and vyos2 respectively
* Configured xubuntu-wan and xubuntu-lan networking
* Configured networking for web01, as well as setup and configured HTTPD for web01
* Configured ha and vrrp for LAN and WAN, which wasn't as difficult as I expected
    * run show vrrp is useful to determine which device is primary
* VRRP address for LAN was set to 10.0.5.1 and 10.0.17.77 for WAN

## 9/11/20
Took some time off from this project to focus on other classes.
* Configured google-authenticator on web01
* Installed net-tools and curl on xubuntu-lan and xubuntu-wan

## 9/12/20
SSH was being troublesome, so a few hours of my day on Saturday was dedicated to get port forwarding SSH to work.
* Re-did configuration for SSH by creating the key on xubuntu-wan instead of xubuntu-lan which I did at first
* Added IPv4 route for the 10.0.5.0 network on xubuntu-wan
* Re-did Google Authenticator setup for SSH

## 9/13/20
The final day was spent setting up the [[SEC 440 Project 1 Test Plan]] and preparing the project for submission.
* Create Github repo for SEC 440
* Created testing plan and test video
* Wrote project reflections
