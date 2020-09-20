# vyos
* Added a new network interface to vyos1 and vyos2 called OPT on the 10.0.6.0/24 network
* Configured interface with an IP of .2 and .3 for vyos1 and vyos2 respectively, VRRP address will be .1
* Added a new NAT source rule to support OPT IP's
* Modified allow-from in DNS forwarding to account for OPT addresses
* Modify listen-address on DNS forwarder to account for 10.0.6.2 and 10.0.6.3
* Port forward to HTTP should point to 10.0.6.10 (virtual IP for ha1 and ha2)

# web02
* IP is 10.0.5.101
* Gateway is 10.0.5.1 and DNS is 10.0.5.1, 10.0.5.2, and 10.0.5.3
* Installed apache and created HTML content identifying the server as web02-jackson

# ha1 and ha2
* IP is 10.0.6.11 and 10.0.6.12 respectively
* Gateway is 10.0.6.1 and DNS is 10.0.6.1, 10.0.6.2, and 10.0.6.3
* VRRP shared between ha1 and ha2 with address of 10.0.6.10
* Ha1 is the master for haproxy/keepalived with a priority of 200
* Ha2 is the backup with a priority of 100
* At the end of /etc/sysctl.conf, insert "net.ipv4.ip_nonlocal_bind=1".  This allows a load balancer to bind to a non-local IP for failover, which is needed as we have two separate boxes