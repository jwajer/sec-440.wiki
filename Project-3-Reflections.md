# Weeks 4 & 5 - Project 3

## Day 1
The first day was spent doing networking for the u1, u2, and u3-jackson boxes
* [[Project 3 Redundancy Notes]]
* Assigned u1, u2, and u3-jackson IP addresses of 10.0.5.151, .152, and .153 respectively
* Created user called jackson on each of the new machines

## Day 2
Day 2 was spent installing pre-requisites for WordPress on the web servers and the new database servers
* Installed and configured nginx (which was later removed), PHP, and MySQL client on web servers
* Installed MySQL on database servers

## Day 3
Day 3 was spent configuring MySQL on the database servers, as well as being frustrated with nginx.  I was using documentation that used the LEMP stack, and Apache was already installed on the web servers from previous labs.  I eventually uninstalled nginx and just used Apache, which significantly decreases the amount of headaches I was experiencing with the setup process.
* Created MySQL databases on u1, u2, and u3 to use for WordPress
* Created WordPress instance on web01-jackson and logged into it
* I wasn't able to access the wp-admin page at first, but then I setenforce 0 for SELinux, and I was able to access WordPress
* Began documentation on Github

## Day 4
Day 4 was spent researching and implementing replication for the MySQL databases.  At first, I implemented a Primary - Secondary - Secondary replication scheme, which was then changed to a Multi-Primary replication scheme.
* Researched and implemented Primary - Secondary - Secondary replication between u1, u2, and u3-jackson, with u1 being the primary
* After further research, implemented Multi-Primary replication, the scheme for which is detailed below
  * u1-jackson is the primary of u3-jackson, and is secondary to u2-jackson
  * u2-jackson is the primary of u1-jackson, and is secondary to u3-jackson
  * u3-jackson is the primary of u2-jackson, and is secondary to u1-jackson
* Continued with documentation on Github
* Began writing reflections on Github
* Configured keepalived for VRRP on u1, u2, and u3-jackson

## Day 5
The final day was spent troubleshooting a couple of annoying issues involving WordPress across the two web servers.  I was only able to access wp-admin from 10.0.5.100 (web01-jackson).  When attempting to navigate to 10.0.5.101/wp-admin, it redirected me to web01.  When web01 was brought down at first, content was not accessible on web02-jackson or via VRRP.  Eventually, content was able to be viewed on web02 with web01 shut off, but it took a very long time to load.  I was still able to curl the VRRP address with web01 disconnected as to be expected.

In the middle of the second recording attempt for this project, my replication completely broke for MySQL.  I was able to make replication work again between u1-jackson and u3-jackson, but u2-jackson appears to be not replicating the data from those two servers when it was for Primary - Secondary - Secondary replication the other day.  It's likely that I misconfigured something when setting up the Multi-Parimary replication scheme.

Adding 10.0.5.150 (the VRRP address for the u1-u3 array) as the DB_HOST caused WordPress not to load on either web01-jackson or web02-jackson as it said that a database didn't exist on that IP address.  I will be the first to admit that this project didn't go over nearly as well as I could have hoped, but I tried my best to make it work.  This project was certainly a learning experience for me, and I can apply what I learned here in future projects, as well as hopefully not repeat the mistakes that I made with this project.