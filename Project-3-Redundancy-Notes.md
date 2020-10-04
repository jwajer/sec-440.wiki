# Initial Setup for Database Servers

The first step of this project was to setup the database servers, which I named u1-jackson, u2-jackson, and u3-jackson.  I assigned them IP addresses of 10.0.5.151, 10.0.5.152, and 10.0.5.153 with a gateway of 10.0.5.1 and DNS servers of 10.0.5.1, 10.0.5.2, and 10.0.5.3.  Below are the commands that I ran on each of the database servers to get them setup:

* _adduser jackson_
* _usermod -aG sudo jackson_

After basic operations for assigning IP addresses and creating a new sudo user were created, the next step was to install MySQL onto each of the database servers.  The process I used to do so is described below:

* _sudo apt install mysql-server_
* _sudo mysql_secure_installation_

I answered Y for all of the prompts when selected and 0 for password strength.

# Initial Setup for Web Servers

After MySQL was installed on the database servers, the next step would be to install some necessary packages on web01-jackson and web02-jackson.  Apache is already installed from previous labs, so I won't be covering that in this instruction set.  The next package that was installed on the web servers was PHP, the process to do so is described below:

**Installing and enabling the Remi repository for CentOS 7:**
* _sudo yum install https://rpms.remirepo.net/enterprise/remi-release-7.rpm_
* _yum --disablerepo="*' --enablerepo="remi-safe" list php[7-9][0-9].x86_64_

**Installing PHP 7.4, the most current stable version of PHP for CentOS 7 as of time of writing:**
* _sudo yum-config-manager --enable remi-php74_
* _sudo yum install php php-mysqlnd php-fpm_

Just to make sure everything is all set with installing php, run the command _php --version_, you should see PHP 7.4.11, which is the version that was installed for me.

Once PHP is installed, navigate to the /etc/php-fpm.d directory and edit the **www.conf** file with the editor of your choosing, I use nano.  Once inside the document, you will be looking for the directive called **listen**, which needs to be changed to /var/run/php-fpm/php-fpm.sock;  This changes php-fpm to listen on a local socket file to improve performance.

After saving and exiting www.conf, enable and start php-fpm by running the command _sudo systemctl start php-fpm_

# Configure MySQL on Database Servers
After doing initial configurations of both the web servers as well as the database servers, it's time to get to work in configuring MySQL, the backbone of what will become a multi-server spanning WordPress operation.  First things first, navigate to the /etc/mysql/mysql.conf.d directory and open the **mysqld.cnf** file with the editor of your choice.

Once inside the file, navigate to he section header labeled **[mysqld]**.  Once you've found that, find the parameter called **bind-address**, which should have the default value of 127.0.0.1.  Remove that default value and replace it with the IP address of your database server.  To make sure that change worked, run the command _sudo netstat -plunt | grep mysqld_ to make sure that it's listening on the external interface.  You may have to install netstat with _sudo apt-get install net-tools_.

# Setting up WordPress Database and Remote Credentials
First, connect to MySQL by running the command _sudo mysql -u root -p_.  This is needed instead of just running _sudo mysql_ because of requiring password authentication during the secure setup.  Once inside MySQL, you should see mysql> in that format to the left of your cursor.  Once you see that type the query **CREATE DATABASE wordpress;**.  The database has been created, and now you need to create users for both the local server and the web server.  The steps on how to do that are listed below: 
* CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'password';
* GRANT ALL PRIVILEGES ON wordpress.* to 'wpuser'@'localhost';
* CREATE USER 'remotewpuser'@'web_server_ip_here' IDENTIFED BY 'password';
* GRANT ALL PRIVILEGES ON wordpress.* to 'remotewpuser'@'web_server_ip_here';
* FLUSH PRIVILEGES;

You should make sure that you are able to login to the new MySQL user accounts that you just created.  The format to login to the local account is _sudo mysql -u wpuser -p_, and then enter in the password assigned to the account.  For the web server, it will be necessary to install MySQL on the web servers through the command _sudo yum install mysql_.  Once MySQL is installed, the format to login to a remote user is _sudo mysql -u remotewpuser -h db_server_ip -p_.

# Installing WordPress on Web Server
Now we get onto the main part of this documentation, installing WordPress on the web servers.  Navigate to the home directory by doing _cd ~_ and then downloading the latest release of WordPress by running _curl -O https://wordpress.org/latest.tar.gz_.  Once downloaded, the files need to be extracted by running _tar xzvf latest.tar.gz_.  WordPress comes with sample configurations to use as a base, which can be copied over to be detected by WordPress by running _cp ~/wordpress/wp-config-sample.php ~/wordpress/wp-config.php_.

Once this has been done, you will need to open the wp-config.php file and make some changes to it in order to associate your WordPress instance with the remote database that was setup earlier.  You should see four lines one after another in the format define('DB_NAME', 'wordpress');.  Replace the values in the second half of the parentheses with the accurate values for your environment.  The four values that you will be filling in are DB_NAME, DB_USER, DB_PASSWORD, and DB_HOST.
* ('DB_NAME', 'wordpress');
* ('DB_USER', 'remotewpuser');
* ('DB_PASSWORD', 'password-here');
* ('DB_HOST', '10.0.5.151');

After account information has been added to wp-config.php, copy the files and directories in ~/wordpress to the document root of Apache, which is at /var/www/html.  Perform this operation by running the command _sudo cp -a ~/wordpress/* /var/www/html_.  Once moved over, change the file ownership so that it belongs to the user apache, which can be done by running _sudo chown -R apache:apache /var/www/html_.  Once WordPress is all configured, navigate to http://web-server-ip/wp-admin and setup a WordPress account and site title.

**NOTE:** I wasn't able to view the wp-admin page without disabling selinux on the web server, which can be done by running _sudo setenforce 0_.

# Configure Multi-Master Replication for MySQL Servers
After your WordPress works on one server, I began the replication process across multiple servers.  The first step is to make a couple of edits in the configuration file for MySQL on the primary database server.
* Edit the mysqld.cnf file in the /ect/mysql/mysql.conf.d directory
* Once in that file, go to the lines starting with server-id and log_bin and uncomment them
* Find the line that starts with binlog_do_do and replace the default value with wordpress

After necessary edits have been made, restart MySQL and login as MySQL root through _sudo mysql -u root -p_.  Once logged in, you'll need to a couple of things in MySQL to ensure replication works.  Those steps are listed below:
* CREATE USER 'replica'@'10.0.5.152' IDENTIFIED BY 'password'; (10.0.5.152 is the IP for u2-jackson)
* GRANT REPLICATION SLAVE ON * . * TO 'replica'@'10.0.5.152'; (**NOTE:** There should not be a space between the * and the . after SLAVE ON, that was needed for formatting on Github)
* SHOW MASTER STATUS;

Write down the values that are listed in the File and Position columns after running the show master status query, you'll need them soon.  Exit the MySQL window and run a MySQL Dump, which can be done by running the command _sudo mysqldump -u root -p --opt wordpress > wordpress.sql_.  Next, copy over the dumped SQL database to your second web server using scp, I copied the file over to the home directory for my jackson user.

After the SQL database has been copied over, login as root to MySQL on the slave server and create a database called wordpress.  After creating the new database, log back into MySQL, but we'll do it in a slightly different way this time.  This time, log in using the syntax _sudo mysql -u root -p wordpress < /path/to/wordpress.sql_.  Then, open the mysqld.cnf file and find the lines titled **server-id** and **log_bin**.  Uncomment both the lines, but change the **server-id** value to 2.  For the third server, every change you make to the config for the second server would be the same, but set the **server-id** value to 3.  Next, navigate to the **binlog_do_db** line and replace the default value with wordpress, exit and save the file, then restart the service.  

Once that's done, login to MySQL as root on the subservient server and run the query _stop slave;_.  After stopping the slave function, you'll need to configure the information for the master database, which has to be typed in very carefully, as instead of putting semicolons at the end of each line, you put a comma, with the exception of the last line, where you still use a semicolon. The last two variables, **MASTER_LOG_FILE** and **MASTER_LOG_POS**, use the information gained from the primary server when running the _show master status;_ query. Copy the format below, but replace the variable values with your own.

* CHANGE MASTER TO
* MASTER_HOST='10.0.5.151',
* MASTER_USER='replica',
* MASTER_PASSWORD='password',
* MASTER_LOG_FILE='mysql-bin.xxxxxx'.
* MASTER_LOG_POS=XXX;

After carefully inputting the above information, run _start slave;_ and check the slave status by running _show slave status\g_.  At this point in time, you should be all set to go for replication between two database servers.

In order to ensure that if two of the servers go down, WordPress is still able to properly function on the backend, I implemented a Multi-Master Replication scheme.  In my environment u1-jackson (10.0.5.151) is the master of u3-jackson (10.0.5.153), u2-jackson is the master of u1-jackson (10.0.5.151), and u3-jackson is the master of u2-jackson.  With this setup, each of the servers is a master to one server, and subservient to the other server.  To create this replication scheme, I followed the same syntax and method described above, but changed out variable values when necessary.

To ensure that replication is working as expected, create a blog post on your WordPress site and then save it, then run the following queries on your database servers:
* _use wordpress;_
* _SELECT * FROM wp_posts;_

That query will show quite a lot of content, but if you scroll up enough in an SSH window, you will see the content that you just made on your WordPress site.

# Configure Keepalived for VRRP on Database VMs
Assuming that you've followed the documentation thus far, then you should have just finished setting up Multi-Master replication for SQL databases.  The first step in setting up keepalived on the database servers is to make a quick config edit on each of the database boxes, which is detailed below.
* Open and edit the /etc/sysctl.conf file
* At the end of the file, add the line **net.ipv4.ip_nonlocal_bind=1**
* Exit and save the file
* Run the command _sudo sysctl -p_ to accept the changes

On each of the database boxes, it's necessary to install keepalived, which can be done by running the command _sudo apt-get install keepalived_.  After it's installed, create the keepalived.conf file by running the command _sudo nano /etc/keepalived/keepalived.conf_.  The config file should be blank since you just created it, but you can follow the template that I have below to create yours.  Apologies for the weird Github formatting, my config file for keepalived is linked [here](https://github.com/jwajer/sec-440/blob/master/u1-keepalived.conf).

vrrp_script check_mysql {
     script "killall -0 mysql"
     interval 2 #Checks every 2 seconds
     weight 2 # Adds 2 to weight
}

vrrp_instance SQL_1 {
     interface ens160
     state MASTER
     virtual_router_id 20
     priority 150
    
     unicast_src_ip 10.0.5.151

     unicast_peer {
         10.0.5.152
         10.0.5.153
     }

     track_script {
          check_mysql
     }

     virtual_ipaddress {
          10.0.5.150/24
     }
}
Once you inputted in the config file information, run the following commands to make sure that everything is working properly.
* sudo systemctl start keepalived
* sudo systemctl status keepalived
* ip addr # On the primary device, you should see two IP addresses listed for the ens160 interface, the regular IP address and the VRRP one

# References
Krystal Blog MySQL Replication for Redundancy: https://blog.k.io/atech/mysql-mariadb-replication-redundancy

VRRP in Four Simple Steps: https://medium.com/@abhilashkulkarni340/vrrp-and-4-simple-steps-to-set-it-up-on-ubuntu-454c46abb3b4

How to Optimize WordPress Performance with MySQL Replication: https://www.digitalocean.com/community/tutorials/how-to-optimize-wordpress-performance-with-mysql-replication-on-ubuntu-14-04

Install Wordpress on CentOS: https://www.liquidweb.com/kb/how-to-install-wordpress-on-centos-7/

Setup Master-Slave Replication: https://www.codeproject.com/Articles/1216709/How-to-Setup-Master-Slave-Replication-in-MySQL-usi

MySQL Replication Video: https://www.youtube.com/watch?v=HPJYY6FlUGU

DigitalOcean Master Slave Replication: https://www.digitalocean.com/community/tutorials/how-to-set-up-master-slave-replication-in-mysql

VPS Server Master to Master Replication: https://www.vpsserver.com/community/tutorials/9/setup-a-master-to-master-replication-between-two-mariadb-servers/

MySQL Auto Failover using Keepalived: https://www.codeproject.com/Articles/1272428/MySQL-Auto-Failover-using-Keepalived-on-CentOS