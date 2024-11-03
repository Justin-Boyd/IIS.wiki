# Linux Overview

Linux is a family of operating systems (OSs) based on UNIX. It is open-source, which allows anyone to use, modify, and share the code under a licensing agreement. Linux was created in the early 1990s by Finnish student Linus Torvalds. Today, the influence of Linux extends beyond traditional computers. Linux-based operating systems are now integrated into a vast array of devices, encompassing smartphones, cameras, cars, and many more, showcasing its flexibility and adaptability across different technological landscapes.

## Linux Interfaces

Linux has two main interfaces:
* The command-line interface (CLI) for text-based commands.
* The graphical user interface (GUI) for visual interactions, making the environment more user-friendly.

Note that not all Linux distributions come with a GUI option.

![GUI](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Linux%20Interface%20GUI.png)

![CLI](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Linux%20Interfaces%20%20CLI.png)

## Linux Distributions

The different versions of Linux are called distributions. Today, there are various distributions that combine the kernel with software and interfaces to create unique systems tailored to various needs. Most Linux distributions are free.

## The Linux Kernel

The kernel is the core component of the Linux operating system, acting as the bridge between the computer's hardware and the OS. It's responsible for establishing communication between devices, managing system resources, and translating the operating system's needs into instructions the hardware can understand.

![The Linux Kernel](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/The%20Linux%20Kernel.png)

## Kernel Responsibilities

The kernel's primary responsibilities include:
* Device Management: Ensuring effective communication between hardware components.
* Memory Management: Allocating and tracking system memory.
* Process Management: Controlling and prioritizing the execution of programs.
* Handling System Calls: Facilitating requests between the operating system and hardware.

## Consider the Real World Scenario

* What advantages did CloudTech system administrators recognize in the use of Linux for cloud solutions?
* Why do you think open-source solutions like Linux are popular for cloud environments?

## Knowledge Check

What is unique about most Linux distributions with respect to cost?

A. They require a monthly subscription.

B. They are generally free.

C. They come pre-installed on all computers.

D. They require a one-time purchase fee.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is the primary responsibility of the Linux kernel when it comes to hardware components like CPUs, memory devices, and graphics cards?

A. Internet connectivity

B. Device management

C. GUI development

D. Software installation

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Linux is only used in computers and smartphones.

<details><summary>Answer</summary>
  <pre>
  False - Due to its scalability, Linux-based operating systems are versatile and can be found in a wide range of devices, including cameras and cars.
  </pre>
</details>

## Summary

* Linux, developed by Linus Torvalds in the early 1990s, aims to emulate the UNIX experience, but under the GNU General Public License, distinguishing it from UNIX's proprietary nature.
* Beyond being just a kernel, Linux has evolved into various distributions, each offering unique features, yet all rooted in the same core.
* The adaptability of Linux is showcased by its widespread use in diverse devices, from everyday gadgets like smartphones to advanced systems like supercomputers.
* The Linux kernel, the system's backbone, efficiently manages device interactions, memory, processes, and system calls, ensuring optimal performance and security.

# Linux Distributions

## Open-Source Philosophy

Open-source refers to source code published by developers and organizations that enables anyone to see, modify, and enhance the program. This philosophy, particularly in the context of Linux, allows for the development of diverse distributions tailored to specific needs and use cases. Modified GNU-licensed code can be used privately or shared publicly for the community's benefit.

## Linux Distribution Differences

All Linux distributions share the same basic core, which is the Linux kernel. The features, which are added to the kernel, vary among the distributions. Each distribution may use a different file system, desktop environment, or package manager. Several core Linux installations only contain a command prompt. 
For instance, Ubuntu uses GNOME 3 as a DE, Nautilus as a file explorer, Apt as a package manager, and GNOME Terminal as a terminal emulator.

## Popular Linux Distributions

* Debian -  Debian is one of the oldest Linux distributions. It is very popular and influential. Debian can be used as the operating system for servers and PCs.
* Ubuntu - Ubuntu is based on Debian. It was developed to match the needs of home users. One of Ubuntu's goals is to make Linux easier to use.
* RHEL - RHEL (Red Hat Enterprise Linux) is a distribution developed by Red Hat. It is mainly used by commercial companies. RHEL provides many solutions for servers and cloud-based infrastructures.
* Rocky Linux - Rocky Linux is a community-supported distribution designed to be a downstream, compatible alternative to RHEL. It is gaining popularity as a choice for web server hosting, providing robust performance and scalability.
* Kali Linux - Kali Linux is a Linux distribution that is intended for cybersecurity professionals and ethical hackers.
* Fedora - Fedora is a Linux distribution that is intended for general users and developers. It emphasizes cutting-edge software and innovations, often introducing new technologies ahead of other distributions.

## Dedicated Environments

The Linux OS is well known for its high degree of customization. Beyond just dedicated graphical environments and file explorers, users can modify almost every aspect of the system. This includes changing the kernel behavior, installing various software packages, and even creating a completely personalized operating system from scratch. Such flexibility allows businesses and individuals to tailor Linux precisely to their needs, optimizing performance, security, and user experience.

## Consider the Real World Scenario

* How does the open-source philosophy of Linux align with the innovation goals of "CloudTech Innovations"?
* Considering the differences in Linux distributions, which one would you recommend for CloudTech Innovations and why?
* How can the customization features of Linux, especially dedicated environments, benefit a modern tech startup like CloudTech Innovations?

## Knowledge Check

What is the primary goal of Ubuntu?

A. To be used only for servers.

B. To make Linux easier to use for home users.

C. To reproduce RHEL without the Red Hat brand name.

D. To be used primarily by cybersecurity professionals.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which Linux distribution is most widely used for web server hosting?

A. Debian

B. Ubuntu

C. RHEL

D. Rocky Linux

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

All Linux distributions use the same file system, desktop environment, and package manager.

<details><summary>Answer</summary>
  <pre>
  False - These components can significantly vary between distributions.
  </pre>
</details>

## Summary

* Linux's open-source philosophy fosters collaboration and innovation, leading to diverse distributions.
* Though sharing the same core kernel, Linux distributions vary in features, environments, and package managers.
* Popular distributions like Debian, Ubuntu, RHEL, and Kali Linux cater to different user needs and purposes.
* The high degree of customization in Linux allows for tailored solutions, optimizing various aspects, such as performance and security.

# File System Structure

The file system structure is almost identical in all Linux systems. Linux systems are based on a hierarchical file structure. Every operation has one or a few files that describe it. They are located in specific folders. The topmost folder is called the root folder, which contains the main directories used by the system.

Note: Folders may have different names in each distribution, but they can still be used for identical processes.

## OS Root Directories

File and directory organization in Linux follows a single-root inverted tree strU1cture. The file system starts at the root directory, which is indicated by a forward slash (/). Paths are delimited by a forward slash.

![OS Root Directories](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/OS%20Root%20Directories.png)

Every directory has a dedicated purpose:
* /root - super user home directory
* /home - non root home folder(s)
* /etc - System config files
* /tmp - Temporary files
* /boot - Kernel and bootloader
* /var and /srv - Server data
* /proc and /sys - System information
* /lib - Library directories
* /media and /mnt - External file system and mount points
* /dev - Device files, representing hardware components

## File and Directory Naming Conventions

In Linux, you can use almost any character for naming your files and folders, but don't use the forward slash (/). If you want to use special symbols in file names, you might need to put them in quotes at a later stage when working with them. Remember, Linux treats uppercase and lowercase letters as different characters. So, names like 'PROJECT', 'Project', and 'project' are all treated as distinct names. Exercise caution to prevent mix-ups.

## Consider the Real World Scenario

* How might the hierarchical structure of the Linux file system benefit a tech startup like "CloudTech Innovations" in organizing their data and operations?
* Given its case-sensitive nature, what challenges might a team face when naming files in Linux?

## Knowledge Check

Which directory is the super user's home directory in Linux?

A. /home

B. /etc

C. /root

D. /boot

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the primary purpose of the /etc directory in Linux?

A. Store temporary files

B. System configuration files

C. Kernel and bootloader

D. External file system

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

In Linux, the file names "System" and "system" are considered the same.

<details><summary>Answer</summary>
  <pre>
  False - In Linux, file and directory names are case-sensitive.
  </pre>
</details>

## Summary

* Linux systems utilize a consistent hierarchical file structure, with operations described by specific files in designated folders.
* The root directory, symbolized by a forward slash (/), serves as the starting point for the file system, branching into specialized directories like /etc for system configurations and /boot for the kernel.
* Naming conventions in Linux are case-sensitive and exclude the forward slash, necessitating caution when naming or referencing files and directories.

# Command Structure and Shell Types

## Commands Overview

In Linux, commands serve multiple functions such as system configuration and data manipulation. Comprising a blend of letters, numbers, and special characters, these commands allow for streamlined operations like directory navigation (cd, ls) and file management (cp, mv). Utilizing commands can greatly automate tasks, making the operating system more efficient to use.

## Command Line Interface

The command-line interface (CLI), also referred to as the terminal, is a text-based interface of a system. The terminal receives commands from the user in the form of text and provides feedback in a textual form as well. Although many Linux systems have a graphical interface, most of the system configurations are still performed via the CLI. The terminal can be compared to the command prompt or PowerShell in Windows, but its functionality is much more extensive.

## Linux Shells

A Linux shell is a command-line interface that enables communication with the operating system through text-based commands. It's a program that interprets user commands and communicates with the operating system to execute them. There are different types of shells available in Linux, with the most common ones being bash and sh.
* sh Shell - The sh shell (short for Bourne shell) is one of the earliest UNIX shells. It was introduced in UNIX v7 as the default shell. It can be found on any Linux system. While it's simple and straightforward, it lacks some of the more advanced features found in later shells, like auto-completion.
* bash Shell - The bash shell (short for Bourne Again SHell) is the default shell for most systems. It's an extended and more feature-rich version of the sh shell, including command-line editing, auto-completion, location indication, and other interactive features. Many Linux systems contain additional shells, such as zsh, dash, and tcsh. The available shells depend on the distribution.

## Terminal Prompts in Linux

In the Linux terminal, you may encounter two common prompts represented by the symbols $ and #. These symbols signify different levels of access and command privileges within the system.

Standard User Prompt ($)
* The dollar sign ($) represents a standard user prompt.
* Indicates that the user has regular, non-administrative access to the system.

![Terminal Prompts in Linux](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Terminal%20Prompts%20in%20Linux%20Standard%20User.png)

Root User Prompt (#)
* The hash sign (#) represents a root user prompt.
* Indicates that the user has superuser or administrative privileges.

![Terminal Prompts in Linux](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Terminal%20Prompts%20in%20Linux%20Root%20User.png)

## Command Syntax

Commands use the following syntax: Command [options] [arguments]
* Commands: Can be used to display data, configure the system, create new files, and run programs.
* Options: Each command has several options that represent specific actions and control its output. Options are represented by one or more letters prefixed with a dash.
* Arguments: Provide specific input or context to a command.

![Command Syntax](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Command%20Syntax.png)

* Command: ping is used to test network connectivity by sending ICMP echo request messages to a specified host and then waiting for a reply. For example, the ping command tests network connectivity.
* Option: -c specifies the number of packets that the ping command will send. In this case, the value is set to 5, meaning that the command will send exactly 5 packets to the specified host. For example, -c 5 sets the number of ping requests to 5.
* Arguments/Target Host: 8. 8. 8. 8 is the IP address that the ping command will attempt to reach, serving as the argument to the command. This particular address is Google's primary public DNS server, often used to test whether internet connectivity is functioning properly. For example, 8.8.8.8 is Google's primary IP address.
* Together, the command ping - c 5 8.8.8.8 will send 5 ICMP echo request messages to Google's primary public DNS server (8.8.8.8), allowing you to test and diagnose the state of your network connection.

## Consider the Real World Scenario

* How might the extensive functionality of the Linux terminal benefit a tech startup like "CloudTech Innovations" in managing their cloud resources?
* Why would a system administrator choose bash over sh when interacting with a Linux system?

## Knowledge Check

What is the primary function of a Linux shell?

A. Web browsing.

B. File editing.

C. Interpreting and executing text-based commands.

D. Graphic design.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the primary purpose of options in Linux commands?

A. Provide feedback in textual form.

B. Control the output of the command.

C. Execute the command.

D. Display data.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

The command-line interface (CLI) in Linux is only used for system configurations.

<details><summary>Answer</summary>
  <pre>
  False - Commands are used for system configurations and for representing existing data, among other things.
  </pre>
</details>

## Summary

* The Linux command-line interface (CLI), or terminal, is a powerful text-based tool for interacting with the system that offers broader functionalities than its counterparts in other operating systems. 
* Linux shells, like sh and bash, provide user interfaces for command interpretation and execution, with bash being the more feature-rich default for many systems.
* Commands in Linux follow a structured syntax, utilizing options and arguments to fine-tune actions and outputs, enabling precise system interactions and configurations.

# Introduction to the CLI and Basic Linux Commands

## System Commands

In Linux, a system command is a built-in instruction that can be executed in the terminal to perform a specific task or function within the operating system.
* whoami - This command displays the username of the currently logged-in user, helping you confirm your identity in the system.
* uname - The uname command provides system information, such as the operating system name, kernel version, and hardware details offering insights into the system's configuration.

## Essential Linux CLI Shortcuts

Before learning how to navigate the command-line interface (CLI), becoming familiar with keyboard shortcuts will save you time and make navigating the Linux CLI much easier. By learning these basic shortcuts, you can quickly cancel commands, clear your screen, move the cursor to specific parts of your command, and even reuse previous commands. These shortcuts allow you to work more efficiently as you explore and use the Linux CLI.
* Up Arrow - Scrolls through previous commands one by one, allowing the user to select and re-run them.
* Down Arrow - Scrolls forward through the command history (complementary to the Up Arrow).
* TAB - Auto-completes a command or filename.
* CTRL + L - Clears the terminal screen.
* CTRL + A - Moves the cursor to the beginning of the line.
* CTRL + E - Moves the cursor to the end of the line.
* CTRL + C - Cancels the current command or process.
* CTRL + SHIFT + C - Copies the selected text from the terminal.
* CTRL + SHIFT + V - Pastes the copied text into the terminal.

## Understanding Commands

There are two ways to learn about the operation of commands in Linux:
* --help can be used to display the function of most commands.
* Another option is man [binary], which provides the manual of commands.

The main difference is that man presents the full manual, while --help mainly shows usage examples.

![Understanding Commands](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Understanding%20Commands.png)

## Linux Navigation 101

Using the terminal resembles browsing the file explorer. The user can perform actions via a certain folder. Navigation in the file system is done through the command cd [destination]. To print the current directory, use the command pwd.

![Linux Navigation 101](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Linux%20navigation%20101.png)

## Change Directory

The cd command stands for "change directory." It's not unique to Linux and can also be used in Windows and MacOS.
* cd /[full path] - When the given path begins with "/" it indicates a full path starting with the root directory.
* cd /[relative path] - When "/" is not used, cd will treat the path as relative and look in the current directory.
* cd .. - The sign .. indicates a virtual path and instructs to move one folder back.
* cd ../../[path]/ - The virtual path can be used multiple times with real paths as well.
* cd ~/ - Navigates to the user's home directory.
* cd ~/[path] - Searches for the given path from the user's home directory.

## Listing Content

* Another essential command is ls, which lists the content of a directory.
* It is commonly used with various options, such as -lh, which lists files in human-readable format.
* ls -a shows hidden files, and ls -R lists recursively.
* In modern shells, ls is displayed with color encoding for folders and files.

![Listing Content](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Listing%20Content.png)

## ls Sections

The ls -l command in Linux is used to list files and directories in a long format, providing detailed information about each item. This command displays several attributes for each file or directory, including permissions, ownership, size, modification date, and name.

![ls Sections](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/ls%20Sections%201.png)

Here's an example line of output from the ls -l command:

![ls Sections](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/ls%20Sections%202.png)

1. -rwxr-xr-x: File permissions. This string represents the permissions for the owner, group, and others. In this case, the owner has read (r), write (w), and execute (x) permissions, the group has read and execute permissions, and others have read and execute permissions.
2. 1: Number of hard links. This number indicates how many hard links are pointing to the file or directory.
3. user: Owner of the file. This is the username of the person who owns the file or directory.
4. group: Group ownership. This is the name of the group associated with the file or directory.
5. 2048: File size in bytes. This number represents the size of the file.
6. Jan 10 14:30: Last modification date and time. This shows when the file or directory was last modified.
7. filename.txt: Name of the file or directory. This is the actual name of the file or directory listed.

## Creating Files & Folders

* You can create new files using the touch command and new folders using the mkdir command.
* To create multiple files in one go, you can list them all in a single touch command.
* Similarly, you can create multiple folders at once by listing them in a single mkdir command.
* If you need to create a nested folder structure, you can use the -p flag with mkdir. This will create parent folders as needed.
* mkdir -p [/path/to/folder] will create the parent folders if they don't already exist.

![Creating Files & Folders](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Creating%20Files%20%26%20Folders.png)

## Deleting Files & Folders

* The command rm is used with various options to delete files or folders.
* rm [file] deletes a file, while rm -d [folder] deletes a folder.
* rm -d only operates if the folder is empty, otherwise, rm -r [folder] is needed for recursive deletion.
* If the file or folder is in use, it can still be forcefully removed using rm -rf [folder], but this may require root permissions.

![Deleting Files & Folders](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Deleting%20Files%20%26%20Folders.png)

## Moving Files & Folders

* The command mv is used to move or rename files, while the cp command enables copying files or directories.
* The structure of both commands is the same: cp/mv [source] [destination].
* In both cases, the commands can use a relative or a full path for the file or folder.
* In case the destination file name is not specified, cp and mv keep the original name of the file. Otherwise, the new name is used.

![Moving Files & Folders](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Moving%20Files%20%26%20Folders.png)

## Consider the Real World Scenario

* In the context of migrating "CloudTech Innovations" to a Linux-based system, how could the uname command be useful in ensuring that the servers are running the correct versions of Linux?
* Imagine you're tasked with deleting old project files at "CloudTech Innovations" to free up space. What precautions would you take when using the rm -rf command?

## Knowledge Check

What does the whoami command display?

A. System information.

B. Username of the currently logged-in user.

C. List of files in a directory.

D. Change the directory.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What does the Is -a command do?

A. List files in human-readable format.

B. Shows hidden files.

C. Deletes a folder.

D. Moves a file.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

The rm -d command only deletes a folder if it is empty.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Linux commands are versatile tools for system administration, with commands like whoami and uname providing essential user and system information.
* Understanding Linux commands is facilitated by built-in help options, such as --help for quick usage examples and man for comprehensive manuals.
* Navigation and file management in Linux are performed through commands like cd for changing directories and Is for listing directory contents, each with their own set of options for specific tasks.
* Creating and deleting files and folders are straightforward tasks in Linux, executed through commands like touch, mkdir, and rm, each offering options for more complex operations.
* File and folder manipulation, including moving and copying, are handled by commands like mv and cp, which can operate using relative or full paths.