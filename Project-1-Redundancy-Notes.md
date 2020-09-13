# **Network Diagram**
![IMG_20200913_141936](https://user-images.githubusercontent.com/47866734/93025532-b65e7a80-f5cc-11ea-8110-0227edf06abf.jpg)

# **VRRP Configuration of Vyos1 and Vyos2 providing VIP services on LAN and WAN**
* [[vyos project 1]]

# **Web01**
* Firewall
    * add 80/tcp permanently
    * add 22/tcp permanently
* Mods for SSH 2FA through Google Authenticator
    * [etc/pam.d/sshd](https://github.com/jwajer/sys-440/blob/master/sshd)
    * [etc/ssh/sshd_config](https://github.com/jwajer/sys-440/blob/master/sshd_config)
* Testing
    * [[SEC 440 Project 1 Test Plan]]