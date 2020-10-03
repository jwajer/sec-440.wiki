Problem 1: Currently, the MySQL connection is unencrypted, meaning that if a bad actor had access to the network, they could sniff sensitive information traveling between the web servers and database servers.

Solution 1: The solution for this problem would be to set the require_secure_transport variable to on in the mysqld.cnf file.  In addition, SSL keys and certs would need to be generated.  Potentially, it would result in the MySQL setup needing to be rebuilt from the ground up.

Problem 2: VyOS firewall zones aren't currently implemented, meaning that most traffic is able to flow freely, decreasing overall security of the environment.

Solution 2: Implement firewall zones and rules on the VyOS routers, making sure only permitted traffic is allowed by firewall rules.

Problem 3: Web server content (i.e. WordPress) is accessed using HTTP instead of HTTPS, meaning that traffic isn't secure.

Solution 3: Research and implement the best method to enforce HTTPS with a certificate for web server content, as well as disallow or re-route HTTP content to HTTPS.