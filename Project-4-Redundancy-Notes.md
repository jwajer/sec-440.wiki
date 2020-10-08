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
* Creating the key pair should download a file called key-name.ppk.  Don't lose it, you'll need it to connect to your instance later

## Creating an Instance
* Once in the EC2 dashboard, look for **Instances** on the left hand side and click on it
* In the upper right hand corner of the Instances window, click the orange button that says **Launch instances**
* You will be presented with multiple different options for instance types, including Ubuntu, RedHat, and Amazon Linux.  I chose the instance called **Ubuntu Server 18.04 LTS (HVM), SSD Volume Type**, which is Free Tier eligible.
