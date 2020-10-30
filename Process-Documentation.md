# Shadowsocks
Shadowsocks is a secure socks5 proxy to protect internet traffic that's an open source protocol project that was and still is being used to bypass internet censorship in mainland China.

# Basic Configurations
We have two separate VMs to use for this project, one is an Ubuntu 20.04 Server AWS instance and the other is a Ubuntu 20.04 local VM with a GUI.  For the AWS security group, we allowed SSH on port 22, HTTP on port 80, and port 8388, which is the port used by Shadowsocks.

## Setting up AWS Instance
Once the AWS instance has been initialized and you have SSHed into it, run the following commands to get the basics all squared away:
* _sudo apt-get update_
* _sudo apt install shadowsocks-libev_

# Configuring Shadowshocks
In order to configure Shadowsocks, you'll need to edit a JSON file.  The file is _/etc/shadowsocks-libev/config.json_.  Once in the file, make the config file similar to the one [[here]].

You'll need to allow port 8388 traffic on the AWS VM by running the command _ufw allow 8388_.  Once the port is allowed, restart the shadowsocks service by _systemctl restart shadowsocks-libev_

## Configuring Shadowsocks on Ubuntu Client
In order to set up Shadowsocks on our Ubuntu Desktop client, run the following command in :
* _sudo apt-get install shadowsocks-libev_

Once Shadowsocks is installed, you'll need to install a GUI application to be able to connect to our Shadowsocks server hosted in AWS EC2.  The commands to do so are shown below:
* _sudo add-apt-repository ppa:hzwhuang/ss-qt5_
* _sudo apt-get update_
* _sudo apt-get install shadowsocks-qt5_