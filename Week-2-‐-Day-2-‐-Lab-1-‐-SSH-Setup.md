# Task 1

In the "remote-station", using sudo, download and install OpenSSH server.

![Task 1](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SSH%20Setup/Task%201.png)

# Task 2

In the "client-station", using sudo, download and install the client of the SSH service.

![Task 2](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SSH%20Setup/Task%202.png)

# Task 3

In the "remote-station", navigate to the SSH server configuration directory.

![Task 3](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SSH%20Setup/Task%203.png)

# Task 4

In the "remote-station", open the SSH server configuration file /etc/ssh/sshd_config using sudo and nano.

![Task 4](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SSH%20Setup/Task%204.png)

# Task 5

In the "remote-station", in the configuration file, uncomment the line that indicates the server port number, and change the number from 22 to 8824. Please save the file after the changes by pressing CTRL+s to complete the task successfully.

![Task 5](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SSH%20Setup/Task%205.png)

# Task 6

To configure the SSH server to display a custom login banner, open the SSH server configuration file located at /etc/ssh/sshd_config. In this file, locate the line that reads #banner none, which is currently commented out.  Uncomment it by removing the # at the beginning of the line, and change the value from none to /etc/ssh/banner, which is the path for your banner file. After making these changes, save the file by using the CTRL+x key combinationto exit, and then following the prompts to save the changes.

Note: The banner should already exist in the specified location.

![Task 6](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SSH%20Setup/Task%206.png)

# Task 7

In the "remote-station", to apply the changes made in the SSH service configuration file, restart the SSH service using sudo.

![Task 7](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SSH%20Setup/Task%207.png)

# Task 8

Connect to the targeted "remote-station" from "client-station", using ssh student@remote-station -p 8824. When prompted for a password, enter Aa123456!.

![Task 8](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SSH%20Setup/Task%208.png)