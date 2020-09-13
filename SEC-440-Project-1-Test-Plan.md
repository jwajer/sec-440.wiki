![IMG_20200913_141936](https://user-images.githubusercontent.com/47866734/93025532-b65e7a80-f5cc-11ea-8110-0227edf06abf.jpg)

# **Hosts**

|    Host     | Interface | IP Address | Notes |
| ----------- | --------- | ---------- | ----- |
| xubuntu-wan | eth0      | 10.0.17.37 |       |
| vyos1       | eth1      | 10.0.17.17 |       |
|             | eth1      | 10.0.5.2   |       |
| vyos2       | eth0      | 10.0.17.57 |       |
|             | eth1      | 10.0.5.3   |       |
| vyos vrrp   | eth0      | 10.0.17.77 |       |
|             | eth1      | 10.0.5.1   |       |
| web01       | eth1      | 10.0.5.100 |       |
| xubuntu-lan | eth1      | 10.0.5.6   |       |


# **Test Plan**

| Test |                Description              |         Command          |
| ---- | --------------------------------------- | ------------------------ |
| 1    | curl eth0 on vyos1 (should work if primary) from xubuntu-wan | curl http://10.0.17.17 |
| 2    | curl eth0 on vyos1 (should work only if primary) from xubuntu-wan | curl http://10.0.17.57 |
| 3    | curl eth0 on vrrp (should always work) from xubuntu-wan | curl http://10.0.17.77 |
| 4    | examine arp table on xubuntu-wan, the vrrp address should point to active vyos | arp -a |
| 5    | ssh using mfa port forward on vrrp address | ssh jwajer-ssh@10.0.17.77 |
| 6    | examine arp table on xubuntu-lan to determine gateway | arp -a |
| 7    | gateway redundancy check, bring down active vyos box | manual, disconnect network in vsphere |
| 8    | repeat tests 1-4 | see 1-4 |
| 9    | tracepath to champlain to show physical route | tracepath -m 3 champlain.edu |

