# Prerequisites
There are some prerequisites that need to be configured before beginning the below process to configure a secure LDAP connection between a domain controller and an Ubuntu Linux client.
* A working ADDS environment
* At least one user who's a member of the Enterprise Admins group
* Working Linux client that can connect to the DC

# Getting Certificate Authority Set Up
The first step in this process is to install a certificate authority on your domain controller as an Enterprise Admin user.  This can be done either through Powershell or the GUI, I chose to use the GUI myself.  In the Server Manager, select Manage and then Add Roles and Features.  Go through the dialog wizard until you get to the server roles section, where you'll select Active Directory Certificate Services.  Keep all options as default for the rest of the wizard, and make sure you install a Root Certificate authority.  I kept all options for the configuration wizard as default.

Once the certificate authority is set up, you'll need to make an actual certificate to be used by your Ubuntu Linux client.  The way I did this is to create a certificate based off an existing template.  

# Connecting to LDAP on Linux
Before connecting to LDAP, you'll need to install JXplorer, the client that will facilitate the LDAP connection.  It can be installed by following the below commands:
* sudo apt-get update
* sudo apt-get install jxplorer

# References
* https://www.miniorange.com/guide-to-setup-ldaps-on-windows-server
* https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/enable-ldap-over-ssl-3rd-certification-authority
* https://zoomadmin.com/HowToInstall/UbuntuPackage/jxplorer