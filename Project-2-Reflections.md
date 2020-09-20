# Week 3 - Project 2 

## 9/14/20
Day one of the project was focused on getting the environment networking done and ensure connectivity to each of the boxes
* [[Project 2 Redundancy Notes]]
* Added OPT interface to vyos1 and vyos2
* Added NAT source rules to support OPT IP's
* Modified existing DNS settings to account for OPT IP's
* Setup networking and apache for web02-jackson

## 9/19/20
* Setup and configured haproxy for ha1 and ha2
* Setup and configured keepalived for ha1 and ha2
* Changed port-forwarding rule for HTTP to point to the redundant address for ha1 and ha2 (10.0.6.10)

## 9/20/20
* Troubleshooted port-forwarding for HTTP as it wasn't working for me at first.  I realized that I listed the IP for web01 twice in one of the config files for haproxy (specifically on ha2).  Once I fixed that and restarted the service, port-forwarding worked as intended
* Github documentation, including the page you are reading now
* [[Project 2 Test Plan]]