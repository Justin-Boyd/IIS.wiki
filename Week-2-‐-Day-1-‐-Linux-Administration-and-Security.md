# User and Group Management

## User Types

In Linux, user types define the level of access and control a user has over the system. Understanding these user types is essential for managing permissions and ensuring security. The three main user types in Linux are regular users, sudo users, and the root user.

## Regular Users

A regular user has standard permissions to access and modify their own files and directories, but cannot alter system-wide settings or other users' files. This is the most common user type, providing a secure environment for everyday tasks.

## Sudo Users

A sudo (superuser do) user is a regular user that is granted special permissions to execute specific administrative commands. By using the sudo command, they can temporarily elevate privileges to perform tasks typically reserved for the root user, such as installing software or modifying system configurations.

## Root Users

The root user, also known as the "superuser," has unrestricted access to the entire system. With complete control over files, directories, and system settings, the root user can perform any action without limitation.

## Listing Users

All user information, including usernames, is stored in a file named /etc/passwd. This file contains various details about each user, such as their home directory, shell, and more. However, there is no direct command that only lists usernames. To just extract the usernames, we can use the following command:
```
awk -F':' '{print $1}' /etc/passwd
```
This command reads the /etc/passwd file and prints the first field (the usernames) from each line, using the colon : as a field separator.

![Listing Users](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Listing%20Users.png)

## Creating Users

There are two main ways to add new users to the system: useradd and adduser.
* useradd - useradd is a low-level utility that allows for adding a user account to the system. However, useradd does not create a user profile, a group, or any other configuration that may be relevant to the management of users.
* adduser - adduser is an advanced wrapper utility introduced in Debian. Besides creating a user, adduser also generates a profile, a home directory, and an appropriate default policy for that user.

## Creating Users: adduser example

The default use is:
```
adduser [username] 
```
The adduser command automatically assigns the UID and creates a corresponding user group. In addition, the command also copies the content of the /etc/skel folder and uses it for the user's home directory.

![Creating Users: adduser example](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Creating%20Users%20adduser.png)

## Deleting Users

The deluser command removes a user from the system. It can also remove their home directory and mail spool, if specified. It's important to note that this action should be performed with caution as it can't be easily undone. Here's the basic syntax for deleting a user:
```
deluser (OPTIONS] USERNAME
```
Note: This command requires elevated privileges to execute.

Suppose we want to delete a user named 'john':

![Deleting Users](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Deleting%20Users.png)

This command will remove the user 'john' from the system. If you also want to remove the user's home directory and mail spool, you can use the --remove-home option:
```
sudo deluser --remove-home john
```

## User and Password Management

In the realm of cybersecurity and user management, creating strong passwords is paramount. Strong passwords act as the first line of defense against unauthorized access, protecting sensitive data and system integrity. Weak passwords can be easily cracked, leading to potential breaches and loss of information. Therefore, understanding and implementing strong password practices is essential for both individual users and organizations.

## Why Are Strong Passwords Important?

* Security - Protects against unauthorized access.
* Privacy - Safeguards personal and confidential information.
* Compliance - Meets regulatory requirements for data protection.
* Trust - Builds confidence in the system by safeguarding user confidentiality.

## Tips for Creating Strong Passwords

1. Password Length: Aim for at least 12 characters. Longer passwords are generally more secure.
2. Complexity: Use a mix of uppercase, lowercase, numbers, and special characters to make the password harder to guess.
3. Avoid Common Words: Refrain from using easily guessable words like "password" or your name.
4. Password History: Don't reuse old passwords; keep a history to ensure that new passwords are unique.
5. Keep the Password to Yourself: Never share your password with others, even trusted individuals.
6. Use a Password Manager: Consider using a password manager to generate and store complex passwords securely.
7. Regularly Update Passwords: Change passwords periodically, especially for critical accounts.
8. Enable Multi-Factor Authentication (MFA): Where possible, use MFA for an additional layer of security.
9. Avoid Writing Down Passwords: If you must write them down, keep them in a secure location.
10. Avoid Personal Information: Steer clear of using readily available information such as your name, date of birth, or family members' names.

## Users and Passwords

User management and authentication are handled through specific files and identifiers. Understanding these components is essential for system administration, security, and access control. /etc/shadow is a file that stores encrypted or hashed passwords for local users. It's accessible only by the root user, ensuring that sensitive password information is kept secure.

![Users and Passwords](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Users%20%26%20Passwords.png)

## UID (User Identifier)

User identifier (UID) is a unique numerical identifier assigned to each user in a Linux system. The UID is used for resource access, managing permissions, and determining ownership of files and processes. In the following example, the id -u kali command displays the UID of the "kali" user, which is "1000".

![UID (User Identifier)](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/UID.png)

## Groups Overview

In Linux, groups are utilized to gather multiple users together and collectively assign permissions, rather than granting them individually to each user. A user can be a member of several groups, inheriting the permissions associated with those groups. By default, each user is assigned a primary group, which shares the same name as the username, serving as their home group.

## Listing Groups

Linux maintains a record of all users' primary groups in a file named /etc/group. To view all the groups a user belongs to, the groups command can be utilized. By default, when a new user is created, a corresponding group with the same name is also generated. The command groups [name] allows you to see the groups in which a specific user is present.

![Listing Groups](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Listing%20Groups.png)

## Creating and Deleting Groups

* You can add groups using either the addgroup or groupadd commands.
* To create a new group with a specific name, use the command groupadd <name>.
* If you need to delete a group, the command groupdel <group_name> can be utilized.
* When a new group is created, it can be assigned to a user using the usermod command.
* To add a user to a specific group, the syntax usermod -a -G [group] [user] is used.

![Creating and Deleting Groups](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Creating%20%26%20Deleting%20Groups.png)

## Consider the Real World Scenario

* In the context of CloudTech's migration to Linux, why would strong password practices be paramount and how could they contribute to the overall security of the system?
* How could the effective use of groups in Linux streamline CloudTech's operations and enhance resource monitoring?

## Knowledge Check

Which user type has unrestricted access to the entire system?

A. Regular User

B. Sudo User

C. Root User

D. Group User

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Where are the encrypted or hashed passwords for local users stored in Linux?

A. /etc/passwd

B. /etc/group

C. /etc/shadow

D. etc/users

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

A sudo user can temporarily elevate privileges to perform tasks typically reserved for the root user.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Linux user types include regular, sudo, and root users, each with different levels of permissions and roles.
* By using specific commands, it's possible to list, create, and delete users.
* It's crucial to implement strong password practices, including creating secure passwords and properly managing them.
* In Linux, groups help assign permissions to multiple users, minimizing individual assignments.
* By using specific commands, it's possible to list, create, and delete groups.
* The /etc/passwd and /etc/shadow files are essential in Linux for user and password management.
* UIDs are unique numerical identifiers assigned to each user for resource access, permission management, and file and process ownership.

# File Permissions, Access Controls, and Environment Variables

## Linux Permissions

Linux permissions control the access level that users and groups have to files and folders. These permissions are essential for maintaining security and proper functioning within the system. Permissions are categorized into three main types:
* Read (r): Allows a user to view the contents of a file or list the contents of a directory. Without this permission, the user cannot read the content.
* Write (w): Enables a user to modify the contents of a file or add/remove files in a directory. Lack of write permission prevents any alterations to the content.
* Execute (x): Allows a user to run a file as a program or access a directory. Without execute permission, the file cannot be run and the directory cannot be accessed.

![Linux Permissions](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Linux%20Permissions.png)

## File Permissions Breakdown

Linux permissions can be assigned to a file owner, a specific group, or all other users, allowing for granular control over who can read, write, or execute a given file or directory. The ls -la command allows users to review a file's full description.

![File Permissions Breakdown](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/File%20Permissions%20Breakdown.png)

1. File type (d = directory, - = regular file)
2. Owner permissions
3. Group owner permissions
4. Other users' permissions
5. Number of hard links
6. Owner of the file or directory
7. Group associated with the file or directory
8. File size in bytes
9. Last modification date and time
10. Name of the file or directory

## UGO vs Numeric

In Linux, permissions for files and directories can be represented in two main ways: Symbolic (UGO) and numeric.
* Symbolic (UGO) - This method uses letters to represent permissions. "U" stands for User (owner), "G" for Group, and "O" for Others. Permissions are denoted by "r" for read, "w" for write, and "x" for execute.
* Numeric - This method uses numbers to represent perm1ss1ons. Each permission is assigned a value: Read= 4, Write= 2, Execute= 1. The sum of these values determines the overall permissions for a user, group, or others.

## UGO vs Numeric Comparison

* Numeric Value | Symbolic Representation | Meaning
* 0 | --- | No permissions
* 1 | --x | Execute Only
* 2 | -w- | Write Only
* 3 | -wx | Write and Execute
* 4 | r-- | Read Only
* 5 | r-x | Read and Execute
* 6 | rw- | Read and Write
* 7 | rwx | Read, Write, and Execute

For example, a permission value of "7" (rwx) means full permissions, while a value of "4" (r--) means read-only  perm1ss1on.

## chmod and chown

Both 'chmod' and 'chown' are essential commands for managing file and directory ownership and permissions in Linux, allowing for precise control over access and security within the system. Let's explore each command in depth.

## chmod Command

The 'chmod' command is used to change the permissions of a file or directory. It can be used with both symbolic (UGO) and numeric representations.

Numeric Syntax 
```
chmod 755 filename 
```
UGO Syntax 
```
chmod u=rwx,g=rx,o=rx filename
```

![chmod Command](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/chmod%20Command.png)

## chown Command

The 'chown' command is used to change the owner and/or group owner of a file or directory. It allows administrators to reassign ownership to different users or groups.

Change Owner Syntax
```
chown newowner filename
```
Change Owner and Group Syntax
```
chown newowner:newgroup filename
```

![chown Command](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/chown%20Command.png)

## SUID (Set User ID)

SUID is a special permission in Linux that allows a file to be executed with the permissions of the file's owner, rather than the user who is running the file. This can be useful for allowing users to perform specific administrative tasks without giving them full root access.

For Example: A common use of SUID is on the passwd command, allowing users to change their passwords, which requires write access to the /etc/shadow file.

## SGID (Set Group ID)

SGID, or Set Group ID, is similar to SUID but applies to the file's group owner. When a file with the SGID bit set is executed, the file's group permissions are applied, rather than the group of the executing user.

For Example: SGID is often used on directories to ensure that files created within the directory inherit the group ownership of the directory itself.

## PATH Environment Variable

The PATH environment variable defines the directories where the system looks for executable files. When you run a command, the system searches the directories listed in PATH to find the executable file for that command.

![PATH Environment Variable](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/PATH%20Environment%20Variable.png)

## Consider the Real World Scenario

* How do Linux permissions, such as Read, Write, and Execute, align with CloudTech's need for granular control over file and directory access?
* What significance do SUID and SGID hold in allowing specific administrative tasks within CloudTech without granting full root access?

## Knowledge Check

What does the numeric value "6" represent in Linux permissions?

A. Execute Only

B. Write and Execute

C. Read and Write

D. Read and Execute

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which command is used to change the owner of a file or diirectory?

A. chmod

B. chown

C. chgroup

D. chuser

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

The chmod command can only be used with numeric representations.

<details><summary>Answer</summary>
  <pre>
  False - The chmod command can be used with both symbolic (UGO) and numeric representations.
  </pre>
</details>

## Summary

* Linux permission types include Read, Write, and Execute, each granting different access levels to files and directories.
* Permissions can be represented as symbolic (UGO) and numeric.
* The chmod and chown commands are essential for managing file and directory ownership and permissions.
* SUID and GUID are special permissions in Linux that allow the performance of specific administrative tasks without granting full root access.
* The PATH environment variable defines where the system looks for executable files.

# Network Configuration

## Network Interfaces

The ifconfig command, once widely used in Linux for displaying network interface settings such as IP addresses and subnet masks, is now considered deprecated in many modern Linux distributions. It has been largely replaced by the ip command suite, specifically ip addr, which offers more comprehensive details about network interfaces. Although ifconfig is still available in some systems for backward compatibility, it's advisable to use ip addr for network configurations on newer distributions. Linux's versatility is highlighted by its support for 1Pv4 and 1Pv6 protocols.

## Network Interfaces Example

1. ethO Interface:
* IP Address: 192.168.1.100
* Netmask: 255.255.255.0
* Broadcast Address: 192.168.1.255
* MAC Address: 00:0c:29:17:fc:4f
* IPv6 Address: fe80::20c:29ff:fe17:fc4f
2. lo Interface (Local Loopback):
* IP Address: 127.0.0.1
* Netmask: 255.0.0.0
* 1Pv6 Address: ::1
* Loopback Interface: Used to test network applications on the local machine without network access.

![Network Interfaces Example](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Network%20Interfaces.png)

## Network Commands: ping

The ping command is a vital network diagnostic tool that checks the connection between two nodes by sending and receiving packets indefinitely until manually stopped or configured to send a specific number of pings. It measures the round-trip time for messages sent from the originating host to a destination computer, providing insights into the quality and responsiveness of the connection.

![Network Commands: ping](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Network%20Commands%20ping.png)

## Network Commands: traceroute

The traceroute command allows the user to observe the path or "hops" that packets take as they traverse the network to reach their destination. By displaying the sequence of routers and devices the packets pass through, traceroute helps in identifying network bottlenecks and understanding the structure of the network, making it a valuable tool for troubleshooting and network analysis.

![Network Commands: traceroute](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Network%20Commands%20traceroute.png)

## Networking Files and Configuration

* dhclient - dhclient is a command used to obtain, renew, or release an IP lease from a DHCP server. It's commonly used to request a new IP address from the DHCP server.
* Using the -r Option - The -r option is used to release the current IP lease, effectively telling the DHCP server that the IP address can be reassigned.

## Static IP Configuration

Configuring a static IP address can be done via a command or a change in the configuration file. Both ways require root permissions. ifconfig and ip command can be used to configure a static IP address for a network interface. It is a good solution for temporary changes.

![Static IP Configuration](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Static%20IP%20Configuration.png)

For a more permanent solution to setting a static IP address on Debian-based distributions, consider editing the /etc/network/interfaces file. This approach is generally recommended for long-term changes.

![Static IP Configuration](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Static%20IP%20Configuration%202.png)

![Static IP Configuration](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/Static%20IP%20Configuration%203.png)

## Network Monitoring

The netstat command is used to display network connections, routing tables, interface statistics, and more. It's a powerful tool for monitoring network connections and can be used with various flags to filter and investigate open connections to a system. By using flags like -t for TCP, -u for UDP, -l for listening sockets, and -n for numerical addresses, you can narrow down the connections you want to inspect.

## netstat Example

In the following example, a malicious TCP connection is shown as ESTABLISHED, connecting from the local system to 88.88.88.88:5555.

![netstat Example](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/netstat.png)

## ss

The ss command is a utility to investigate sockets and is considered a replacement for netstat. It's faster and provides more detailed information about TCP, UDP, and other protocol connections. By using flags like -t for TCP, -u for UDP, -l for listing active connections, and -n for numerical addresses, you can get specific details about the connections.

In the following demonstration, a malicious connection is shown as ESTAB, indicating an established TCP connection to 88.88.88.88:5555.

![ss](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/ss.png)

## lsof

The lsof command lists open files and can also be used to display network connections. The -i flag allows you to view both incoming and outgoing network connections. By combining it with other options, you can filter the results to investigate specific connections or files, making it a valuable tool for detecting unauthorized or malicious activity.

In the following example, the flags -i and -n are used to display network connections and numerical IP addresses, respectively. The malicious process named "malware" is shown to have an established TCP connection to 88.88.88.88:5555.

![lsof](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week2/lsof.png)

## Consider the Real World Scenario

* How can the ping and traceroute commands be utilized in CloudTech's IP routing strategy to manage network configurations effectively?
* How can CloudTech utilize network monitoring tools like netstat, ss, and lsof to detect unauthorized or malicious activity, and what are the key flags and options to be aware of?

## Knowledge Check

Which command is used to obtain, renew, or release an IP lease from a DHCP server?

A. ifconfig

B. lsof

C. dhclient

D. netstat

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What does the ifconfig command display in Linux?

A. CPU usage

B. Network interface settings

C. Disk space

D. Installed software

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

The lsof command can only list open files and cannot display network connections.

<details><summary>Answer</summary>
  <pre>
  False - The lsof command can list open files and can also be used to display network connections using the -i flag.
  </pre>
</details>

## Summary

* Linux network interface commands include ifconfig and ip addr, which both play a role in displaying detailed network settings.
* Ping and traceroute are diagnostic tools essential for network troubleshooting and for understanding packets' paths.
* For static and dynamic IP configuration, it's possible to use the dhclient and ifconfig commands or to edit the /etc/network/interfaces file. Each method has different use cases and implications.
* For network monitoring, commands like netstat, ss, and lsof play a critical role in detecting unauthorized or malicious activity.