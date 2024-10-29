# Task 1

Navigate to services in the AWS Management Console, and Select EC2 in the compute section.

![Task 1](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%201.png)

# Task 2

Locate the Launch Instance section and start the creation process of the EC2 instance.

![Task 2](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%202.png)

# Task 3

Under the section Name and tags, fill in the name of the instance as "first-ec2-instance".

![Task 3](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%203.png)

# Task 4

In the Application and OS images section, click Windows and choose Microsoft Windows Server 2016 Base AMI.

![Task 4](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%204.png)

# Task 5

Select the t2.micro type in the Instance Type section, with one CPU and one GB of RAM.

![Task 5](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%205.png)

# Task 6

In the Key pair (login) action, click Create a new key pair, and name it win2016_keypair_1. Keep the Private Key format for .pem and create the key pair.

![Task 6](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%206.png)

# Task 7

In the panel on the right, view the Instance Summary while keeping the rest of the default settings, and launch the EC2 instance.

![Task 7](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%207.png)

# Task 8

Return to the EC2 menu, navigate to the running instances, find the newly created instance, and wait for the instance state to change from Pending to Running.

![Task 8](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%208.png)

# Task 9

To establish the remote connection, right-click the instance and select Connect. Choose the RDP client section and download the RDP file. After you download the file, click Get Password.

Note: The password should be available after at least four minutes after launching the instance.

![Task 9](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%209.png)

# Task 10

When the Get Windows Password window appears, load the private key that you downloaded in the previous step, and get the password of the instance.

![Task 10](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%2010.png)

# Task 11

The password for the administrator account in the Windows 2016 AWS host that you established will now be visible after it was decrypted. Save the password to your computer as a text file.

![Task 11](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%2011.png)

# Task 12

Execute the RDP file you downloaded previously. In the pop-up message, fill in the password of the Administrator user that you obtained previously, and log in to the machine.

![Task 12](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%2012.png)

# Task 13

Disconnect from the RDP session and connect to the AWS EC2 instance management. Identify and terminate the instance you created.

![Task 13](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/EC2%20Instance%20Creation/Task%2013.png)