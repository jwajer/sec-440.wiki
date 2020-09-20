# **Hosts**

|    Host     | Interface | IP Address | Notes |
| ----------- | --------- | ---------- | ----- |
| xubuntu-wan | eth0      | 10.0.17.37 |       |
| vyos1       | eth1      | 10.0.17.17 |       |
|             | eth1      | 10.0.5.2   |       |
|             | eth2      | 10.0.6.2   |       |
| vyos2       | eth0      | 10.0.17.57 |       |
|             | eth1      | 10.0.5.3   |       |
|             | eth2      | 10.0.6.3   |       |
| vyos vrrp   | eth0      | 10.0.17.77 |       |
|             | eth1      | 10.0.5.1   |       |
|             | eth2      | 10.0.6.1   |       |
| web01       | eth1      | 10.0.5.100 |       |
| xubuntu-lan | eth1      | 10.0.5.6   |       |
| ha1-jackson | eth2      | 10.0.6.11  |       |
| ha2-jackson | eth2      | 10.0.6.12  |       |
| redundant ha| eth2      | 10.0.6.10  |       |

# **Test Plan**

| Test |                Description              |         Command          |
| ---- | --------------------------------------- | ------------------------ |
| 1    | curl web servers on vrrp from xubuntu-wan, roundrobin should be in effect | curl http://10.0.17.77 |
| 2    | Bring down the active router (should be vyos1) | Bring it down |
| 3    | Repeat the curl request | curl http://10.0.17.77 |
| 4    | Bring down the active web server (should be web01) | Bring it down |
| 5    | Repeat the curl request, only web01 should report hostname | curl http://10.0.17.77 |
| 6    | Bring down the primary proxy server (should be ha1) | Bring it down |
| 7    | Repeat the curl request | curl http://10.0.17.77 |