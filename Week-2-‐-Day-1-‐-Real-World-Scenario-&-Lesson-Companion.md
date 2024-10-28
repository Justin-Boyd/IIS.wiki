# Scenario:

## Empowering CloudTech Through Linux

After successfully introducing Linux into CloudTech's technology stack, you turn your focus to fortifying the system's security and optimizing resource management. Recognizing the risks of a one-size-fits-all approach to user access, you plan an audit to refine user roles and permissions. Alongside this, you aim to implement advanced file and directory access controls. On the network front, you decide to optimize configurations and introduce robust monitoring measures to detect malicious activities. This comprehensive approach aims to make CloudTech's Linux environment secure, efficient, and ready for scalable growth. As a system administrator, your goals will be:

* To define the user roles and permissions policy for CloudTech.
* To implement sophisticated file and directory access controls.
* To optimize network configurations and set up strong monitoring tools for malicious activity detection.

## Task 1: Define the Dependencies

* What are the key factors that influence the scenario?
* What are the prerequisites required to understand the scenario?
* Who are the stakeholders that may be impacted by the scenario and how?

## Task 2: Assess the Needs

* What is the purpose of the scenario and what needs does it aim to address?
* What skills or knowledge are needed to successfully address the needs of the scenario?
* What resources are required to address the needs of the scenario and how can they be acquired?
* What are the potential challenges or barriers that may be faced when attempting to address the needs of the scenario?

## Task 3: Create an Implementation Plan

* What are the main steps required to implement the solution to the scenario?
* What resources (e.g., materials, personnel, time, budget) are needed to implement the solution?
* How can the implementation plan be evaluated to determine whether the solution was effective in addressing the scenario?

# Lesson Companion

## Linux Administration and Security

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## User and Group Management

1. What are the three main user types in Linux mentioned in the text?
2. What is the primary characteristic of a regular user in Linux?
3. How do sudo users gain elevated privileges in Linux?
4. Describe the level of access and control that the root user has in Linux.
5. Where is user information, including usernames, stored in Linux?
6. Explain how the command awk -F':' '{print }' /etc/passwd is used to list usernames.
7. What is the purpose of the /etc/skel folder in user creation?
8. What are the two main ways to add new users to a Linux system?
9. How does the adduser command differ from the useradd command in terms of user creation?
10. What is the basic syntax for deleting a user in Linux using the deluser command?
11. When might you want to use the --remove-home option with the deluser command?
12. Why are strong passwords important in Linux and cybersecurity?
13. List at least two tips for creating strong passwords mentioned in the text.
14. What is the role of the /etc/shadow file in Linux?
15. What is the purpose of the UID (user identifier) in Linux?
16. How are groups used in Linux to manage permissions?
17. What is a primary group and how is it related to a user in Linux?
18. How can you view the groups a specific user belongs to in Linux?
19. Name two commands for creating groups in Linux.
20. How can you add a user to a specific group using the usermod command in Linux?

## File Permissions, Access Controls, and Environment Variables

1. What are the three main types of permissions in Linux?
2. Describe what the "read" permission allows a user to do.
3. Explain the purpose of the "write" permission.
4. How does the "execute" permission impact a file or directory?
5. What information is displayed in the 2nd, 3rd, and 4th positions when viewing file permissions using the 'ls -la' command?
6. What does the number of hard links represent in the file permissions breakdown?
7. In the UGO (symbolic) representation of permissions, what do "U," "G," and "O" stand for?
8. How are permissions represented using the numeric method?
9. What does a permission value of "7" (rwx) mean in numeric representation?
10. Give an example of numeric representation for read-only permission.
11. What is the purpose of the ‘chmod' command in Linux?
12. Provide an example of how to use 'chmod' with numeric representation.
13. How does the ‘chown' command help manage file ownership in Linux?
14. What is the syntax to change both the owner and group owner of a file using 'chown'?
15. What does SUID stand for and how does it work in Linux?
16. Give an example of a situation where SUID might be used.
17. What does GUID (Set Group ID) mean and how is it different from SUID?
18. How is the PATH environment variable related to executable files in Linux?

## Network Configuration

1. What does the ifconfig command in Linux display?
2. Explain the alternative command to ifconfig and what information it provides.
3. How does Linux demonstrate flexibility in terms of network protocols (IPv4 and IPv6)?
4. What is the primary purpose of the ping command in networking?
5. Describe what the traceroute command helps users observe.
6. How does traceroute assist in troubleshooting and network analysis?
7. What is the purpose of the dhclient command in Linux?
8. How can the -r option of dhclient be used?
9. What methods can be used to configure a static IP address and when might each method be preferred?
10. What is the primary function of the netstat command in network monitoring?
11. Explain how flags like -t, -u, -l, and -n can be used with netstat to filter and investigate network connections.
12. What is the primary advantage of using the ss command over netstat for investigating sockets?
13. How can the lsof command be used to detect unauthorized or malicious network activity?