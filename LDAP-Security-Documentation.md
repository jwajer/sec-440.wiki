# Prerequisites
There are some prerequisites that need to be configured before beginning the below process to configure a secure LDAP connection between a domain controller and an Ubuntu Linux client.
* A working ADDS environment
* At least one user who's a member of the Enterprise Admins group
* Working Linux client that can connect to the DC

# Getting Certificate Authority Set Up
The first step in this process is to install a certificate authority on your domain controller as an Enterprise Admin user.  This can be done either through Powershell or the GUI, I chose to use the GUI myself.  In the Server Manager, select Manage and then Add Roles and Features.  Go through the dialog wizard until you get to the server roles section, where you'll select Active Directory Certificate Services.  Keep all options as default for the rest of the wizard, and make sure you install a Root Certificate authority.  I kept all options for the configuration wizard as default.

Once the certificate authority is set up, you'll need to make an actual certificate to be used by your Ubuntu Linux client.  The way I did this is to create a certificate based off an existing template.  Open up the Certificate Manager and open up the Certificate Template manager.  Right-click on the Kerberos Authentication template and select Duplicate Template.  Once in the Properties of New Template window, make the following changes:
* Under General, check Publish certificate in AD
* Under Request Handling, check Allow private key to be exported
* Under Subject name, ensure DNS name is checked
* When you're all set, click OK

After the new template has been made, right-click on Certificate Templates and select New > Certificate Template to Issue.  Select the newly created Certificate Template and click OK.  Open up the Master Console, under File > Add/Remove snap-in, select Certificates and add it.  When asked, select Computer account and Local computer.  Once added, you should see Certificates (Local Computer) under Console Root.  Right click on Personal > Certificates and click Request for new Certificate.  Follow the wizard and select the certificate template that you just created.  Once the certificate has been made, right-click on the new cert and select export, and export it as a Base-64 encoded X.509 .CER file.  Once the certificate has been exported, move it over to your Linux client via SCP.

The above process can also be done via a second method, which is to create a request file in the inf format.  This inf file is then converted into a .req file, which is uploaded to the CA to request a certificate based on the criteria in the request.  My request file in the inf format can be found [here](https://github.com/jwajer/sec-440/blob/master/ldapconnect.txt).  You can convert the .inf file to a .req file by running the command _certreq -new request.inf request.req_ in the directory with the .inf file (with request being replaced with the actual file name.  Once done, open up the Certificate Authority menu, right-click, and create a new certificate.  The CA will allow you to upload the request file, and if everything works as intended, you will be presented a window to name and save your new certificate.

Once the certificate has been moved to the Linux machine, execute the below commands to ensure it's in the certificate store.
* _sudo mv CERT-HERE.crt /usr/local/share/ca-certificates_
* _sudo update-ca-certificates_

# Connecting to LDAP on Linux
Before connecting to LDAP, you'll need to install JXplorer, the client that will facilitate the LDAP connection.  It can be installed by following the below commands:
* _sudo apt-get update_
* _sudo apt-get install jxplorer_

Navigate to the Networking settings, then to the IPv4 Settings tab.  I added the IP address for my AD server as a DNS server and I added the domain name as the Search domain.

After installing JXplorer, open up the command prompt and run _sudo xhost +_, which will allow for you to run _sudo jxplorer_, which is the next step.  Once inside JXplorer, navigate over to Security and select Trusted Servers and CAs.  Once the window has popped up, select Add Certificate and navigate to the certificate that you moved over earlier.  Once the certificate is added, you should be able to connect to your AD server via LDAP more securely.

Once JXplorer has been installed and the above configurations have been completed, open up the application and select File > Connect.  This will bring up the connection window, where you will need to put in a variety of information, including Host (needs Fully Qualified Domain Name), Base DN, Level (SSL + User + Password), User DN, and Password.  Other options can be left as default.  Once the information has been put in, you should be all set to connect.

# References
* https://www.miniorange.com/guide-to-setup-ldaps-on-windows-server
* https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/enable-ldap-over-ssl-3rd-certification-authority
* https://zoomadmin.com/HowToInstall/UbuntuPackage/jxplorer
* https://docs.oracle.com/cd/E19957-01/817-3331/6miuccqo3/index.html