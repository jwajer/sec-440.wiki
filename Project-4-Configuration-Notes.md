# AWS Initial Setup
Amazon Web Services, or AWS for short, is Amazon's cloud service solution that allows users to create virtual servers hosted on Amazon's infrastructure called an instance.  For the purposes of this lab, we will be creating an Ubuntu 18.04 instance in order to leverage federated identity login on a web application hosted on the Ubuntu instance and accessed via HTTPS.  Before creating an instance, we will need to create a Security Group and a Key Pair on AWS to access our instance.

## Creating a Security Group
* Once you are logged into AWS, open up the AWS console
* Under All Services, select **EC2**
* Under the Resources header, select the option called **Security groups**
* In the upper right hand corner of the Security groups window, click the orange button that says **Create Security Group**
* Type in a Security Group Name and description, make the name something easy to type, mine is jwajer440
* Create inbound rules to allow for SSH on port 22 from 0.0.0.0/0 and ::/0
* Create inbound rules to allow for HTTPS on port 443 from 0.0.0.0/0 and ::/0
* Once the above has been completed, click **Create Security Group** on the bottom right

## Creating a Key Pair
* Once you are logged into AWS, open up the AWS console
* Under All Services, select **EC2**
* Under the Resources header, select the option called **Key pairs**
* In the upper right hand corner of the Key pair window, click the orange button that says **Create Key pair**
* Type in a Key pair name and description, make the name something easy to type, mine is jwajer440
* For file format, select **pem**
* Once the above has been completed, select **Create Key pair** on the bottom right
* Creating the key pair should download a file called key-name.pem.  Don't lose it, you'll need it to connect to your instance later

## Creating an Instance
* Once in the EC2 dashboard, look for **Instances** on the left hand side and click on it
* In the upper right hand corner of the Instances window, click the orange button that says **Launch instances**
* You will be presented with multiple different options for instance types, including Ubuntu, RedHat, and Amazon Linux.  I chose the instance called **Ubuntu Server 18.04 LTS (HVM), SSD Volume Type**, which is Free Tier eligible.  On the right hand side of the instance information, click **Select**
* Select **Next: Configure Instance Details**  and change the value for Auto-assign Public IP to **Enable**
* Select **Next: Add Storage** and then **Next: Add Tags**, the defaults present on those pages are fine
* When prompted to select a security group, select the group that you recently created
* Assuming everything is all set, select **Review and launch** and then **Launch**
* You will be prompted to select a key pair.  Select an existing key pair, the one that you made earlier, and then check the box saying that you have the pem file.  Once that's all set, select **Launch**

## Connect to Instance
In order to connect to your instance, you'll need its public DNS name.  This can be found by going under the Instances menu in AWS and then clicking on the instance that you just made.  Once your instance is up and running, you should see the public DNS name in the middle column of the Instance details page.  Open a command prompt and ssh into your machine with the following format: _ssh ubuntu@public-dns-name-goes-here -i key-file-here_

# Setting up the LAMP Stack
Once you are SSHed into the AWS Ubuntu machine, the first step that needs to be done is to install the LAMP Stack.  The LAMP Stack consists of Linux, Apache, MySQL, and PHP.  Linux is already taken care of since it's the OS, so we'll need to install Apache, MySQL, and PHP.

## Installing Apache
First, we need to install Apache and configure Apache, which is fairly simple to do.
* _sudo apt update_
* _sudo apt install apache2_

If you setup your security group in AWS to allow HTTP traffic, then you should be able to go to http://public-server-ip to see the default Apache webpage.  If your security group doesn't allow HTTP, you'll have to wait until a bit later to access it.

## Installing and Configuring MySQL
After Apache is installed, then we'll need to install MySQL to serve as the database portion for the web application that we are using for this particular project, WordPress.  WordPress was used in the last project, but this is overall a simpler implementation of WordPress that came with far fewer errors needing to be solved.
* _sudo apt install mysql-server_
* _sudo mysql_secure_installation_

Go through the prompts for mysql_secure_installation and select Y when asked, including for the password validation plugin.

Once MySQL is installed, login to mysql as root by doing _sudo mysql -u root -p_ and then run the query _SELECT user,authentication_string,plugin,host FROM mysql.user;_.  The table shows that the MySQL root user isn't authenticated using the traditional auth_socket plugin, which needs to be changed.  To do that, run the below queries.
* _ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password-here';_
* _FLUSH PRIVILEGES;_

If you run the SELECT user query again, you'll see that root is now authenticated with a password.  Once that's all set, feel free to exit out of the MySQL shell.

## Installing and Configuring PHP
PHP allows the display of dynamic content that will be used on WordPress, and is also able to run scripts and connect to MySQL databases to get information.  Installing PHP is pretty simple and can be done with just a single command:
* _sudo apt install php libapache2-mod-php php-mysql_

Once PHP is installed, we need to tell Apache to prefer PHP files over other types of files, such as HTML, which is what many are used to when configuring Apache.  To do this, we need to edit the file _/etc/apache2/mods-enabled/dir.conf_ file and move index.php in front of index.html in the list of files.  Once that's all set, save and exit the file, and then restart apache2.

## Setting up a Virtual Host
When using Apache, you can set up a virtual host to encapsulate configuration details.  **NOTE:** This didn't allow me to navigate to my chosen hostname of www.wordpress no matter what I did, but I still set this up regardless as I used the created directory for my WordPress server.  If you use a different domain name than I did, change all instances of WordPress below with your desired domain name.
* sudo mkdir /var/www/wordpress

Once the directory has been created, you need to change ownership and permissions to the directory to make it usable.
* sudo chown -R $USER:$USER /var/www/wordpress
* sudo chmod -R 755 /var/www/wordpress

To test to make sure things are working properly, make a file called index.html in the /var/www/wordpress directory.  My version of index.html can be seen [here](https://github.com/jwajer/sec-440/blob/master/index.html).

A virtual host file will need to be created so that Apache knows to serve the content on your website.  There's already a default file called 000-default.conf, but you'll need to make one called wordpress.conf in the /etc/apache2/sites-available directory.  My version of wordpress.conf can be viewed [here](https://github.com/jwajer/sec-440/blob/master/wordpress.conf).

Once the file has been created, you'll need to enable the new site and disable the old site, as by default, 000-default would take priority.  To do this, run the below commands.
* _sudo a2ensite wordpress.conf_
* _sudo a2dissite 000-default.conf_
* _sudo apache2ctl configtest_

Assuming everything is all good with your syntax, you should see the Syntax OK output from the last command you ran.  Once you see that, run the command _sudo systemctl restart apache2_.  In theory, you should be able to browse to your domain name.

## Make Sure PHP Works
The last thing to test before we can officially say that the LAMP Stack is all good to go is to make sure that PHP is properly configured on the system.  We can test this by making a very simple PHP script in an info.php file in the /var/www/wordpress directory.  The simple PHP script is detailed below:
<?
phpinfo();
?>

Once the file has been saved and closed, you should be able to navigate to http://ip-address-here/info.php where you should see information about PHP on your system.  If you see that, then your PHP configuration is all good to go and you are in the clear to delete the info.php file.

# Configuring HTTPS for Apache
## Creating a Self-Signed SSL Certificate
In order to access the AWS web server securely over HTTPS, we need to create a self-signed SSL certificate.  It is possible to create a separate CA and create a certificate on that, but for the purposes of this project, a self-signed certificate will do.  Generating the certificate itself only takes a single command, which I have put below:
* _sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt_

Once you run the above command, you'll be presented a number of prompts to fill out, which in order are Country Name, State or Province Name, Locality Name, Organization Name, Organizational Unit Name, Common Name, and Email Address.  The most important name is Common Name as you will need to enter the domain name asssociated with the server, I entered in www.wordpress for this field.

## Configuring Apache to use SSL
Now that the key and certificate have been made and are in the /etc/ssl directory, we need to configure Apache to make use of them so we can get to the web server over HTTPS.  The first step is to create a file called ssl-params in the _etc/apache2/conf-available_ directory.  My ssl-params.conf file can be found [here](https://github.com/jwajer/sec-440/blob/master/ssl-params.conf).

Next, the file _etc/apache2/sites-available/default-ssl.conf_ file needs to be modified and the fields ServerAdmin, DocumentRoot, SSLCertificateFile, and SSLCertificateKeyFile need to have their values changed to the correct values for your server and the field ServerName needs to be added.

After the appropriate edits have been made to files, you need to enable the changes.
* _sudo a2enmod ssl_
* _sudo a2enmod headers_
* _sudo a2ensite default-ssl_
* _sudo a2enconf ssl-params_
* _sudo apache2ctl configtest_

After the config test said your syntax was OK and you restarted apache2, navigate to your server via HTTPS.  You should get a certificate authority invalid warning, but feel free to ignore that, your site has a certificate, it's just self-signed.

# Installing WordPress and Prerequisites
After the LAMP Stack and HTTPS have been properly configured, now it's time to install WordPress onto the server.  Because of the steps that we did earlier in naming our domain WordPress, the process is made a little bit easier as directories have already been made for WordPress information.

## Preparing MySQL for WordPress
Before actually installing WordPress, you need to create the MySQL database for WordPress to use.  The process for doing this is laid out below.
* _sudo mysql -u root -p_
* _CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;_
* _GRANT ALL ON wordpress.* TO 'wordpressuser'@'localhost' IDENTIFIED BY 'password-here';_
* _FLUSH PRIVILEGES;_
* _EXIT;_

## Making Changes to Apache and PHP
The last things to do before installing WordPress itself is to install some more PHP extensions and allow .htaccess overrides and rewrites in Apache.
* _sudo apt install php-curl php-gd php-mbstring php-xml php-smlrpc php-soap php-intl php-zip_
* _sudo systemctl restart apache2_
* Edit _/etc/apache2/sites-available/wordpress.conf_ to add AllowOverride All for the _/var/www/wordpress_ directory.  I have the setup for it in my wordpress.conf file linked earlier in this documentation.
* _sudo a2enmod rewrite_
* _sudo apache2ctl configtest_
* _sudo systemctl restart apache2_

## Installing WordPress
Now that the prerequisites have been taken care of, we can now install WordPress.  It only takes a small handful of commands to install WordPress, which I've detailed below.
* Move to the _/tmp_ directory
* _curl -O https://wordpress.org/latest.tar/gz
* tar xzvf latest.tar.gz

Those above commands install and extract the compressed file to create the WordPress directory structure.  Now we need to create an empty .htaccess file to be used by WordPress later and move the WordPress content to its new home.
* _touch /tmp/wordpress/.htaccess_
* _cp /tmp/wordpress/wp-config-sample.php /tmp/wordpress/wp-config.php_
* _mkdir /tmp/wordpress/wp-content/upgrade_
* _sudo cp -a /tmp/wordpress/. /var/www/wordpress_

## Configuring WordPress
After WordPress has moved to its new home, permission changes need to be made to make sure everything works as intended.
* _sudo chown -R www-data:www-data /var/www/wordpress_
* _sudo find /var/www/wordpress/ -type d -exec chmod 750 {} \;_
* _sudo find /var/www/wordpress/ -type f -exec chmod 640 {} \;_

After permissions have been setup, the final step before setting up WordPress on the web end is to make sure WordPress knows where to find its corresponding database.  To do this edit the _/var/www/wordpress/wp-config.php_ file and add in the correct values for the DB_NAME, DB_USER, and DB_PASSWORD fields.  In addition, add in the line _define('FS_METHOD', 'direct');_ to set the method that WordPress should use to write to the file system.

Finally, navigate to your web server over HTTPS, and if everything is configured right, you should be presented with the WordPress setup screen asking what language you want to use.

# Setting up OAuth Authentication on WordPress with Spotify
After you set up WordPress and are logged in, the final part of this project is to setup OAuth Authentication with a Federated Identity.  The Identity that I chose for this project was Spotify, although that wasn't the first one that I attempted.  I first tried to setup OAuth Authentication using Reddit, but it didn't show attribute mapping items that were required to setup the authentication.  After Reddit didn't end up working out, I decided to try Spotify as my identity provider, and I was able to set that up fairly easily and tested it to make sure it worked, and it did.  I have outlined the process that I used to setup this authentication method below.

* In WordPress, install and activate the plugin called OAuth Single Sign On - SSO (OAuth Client) by miniOrange.
* In the miniOrange menu, select Spotify from the list of pre-configured apps
* Go to https://developer.spotify.com/dashboard/applications and login to Spotify
* Select **Create an App** and follow the prompts to create the app
* Once the app has been created, select **Edit Settings** and copy and paste the Redirect/Callback URL from the miniOrange menu into the Redirect URIs field in the Spotify menu and click **Save**
* Copy and paste the Client ID and Client Secret from Spotify into the respective fields in the miniOrange menu
* Click **Save Settings** and **Test Configuration** and then go to the Attribute Mapping tab
* Select the correct field for the Username variable, for me it was id, and save
* Go under the Widgets section under Appearance and drag miniOrange OAuth to Footer #1
* To make sure everything works, log out and click the Login with Spotify button

# References
* https://plugins.miniorange.com/guide-to-configure-spotify-as-oauth-server
* https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-18-04
* https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-lamp-on-ubuntu-18-04
* https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-ubuntu-18-04