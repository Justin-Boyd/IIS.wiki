# Task 1

As the student user, attempt to read the contents of the confidential.txt file located in the /home/admin/Documents directory using the cat command. Following this, utilize the ls -l command specifically on the confidential.txt file to check the current file permissions.

Note: At this point, you are not supposed to be able to read the file.

![Task 1](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/Permission%20Leveraging/Task%201.png)

# Task 2

Switch to the admin user, who is the owner of the file, using the su command and the password Pa$$w0rd to modify the file permissions and ownership.

![Task 2](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/Permission%20Leveraging/Task%202.png)

# Task 3

As the admin user, who retains ownership of the file, change the group ownership of the confidential.txt file to the student group using sudo. Afterward, grant the student group read permissions on the file.

![Task 3](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/Permission%20Leveraging/Task%203.png)

# Task 4

To verify that the new permissions and group ownership have been correctly applied to the confidential.txt file, use the ls -l command.

![Task 4](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/Permission%20Leveraging/Task%204.png)

# Task 5

Switch back to the student user and attempt to read the confidential.txt file again to verify if the recent changes have been granted the necessary permissions. Use the exit or su command to switch back to the student user.

![Task 5](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/Permission%20Leveraging/Task%205.png)