# Linux Advanced Operators and Output Filtering

## Linux Operators

Linux operators are used to efficiently customize and filter commands, allowing the user to combine and execute commands based on specific conditions. Linux operators can affect the way a process is implemented.
* Chain ; - The Semi-Colon operator enables the execution of several commands simultaneously. The commands run in the order they are written and are not dependent on one another.
* Or || - The Or operator only executes the following command if the previous command fails.
* And && - The And operator only executes commands in the order they are written if the previous command is successful. The commands are interdependent.
* Background & - The Ampersand operator in Linux runs commands in the background, allowing you to use the terminal for other tasks . This enables multitasking and doesn't halt the chain if a command fails.

## Combining Commands

Operators enable the execution of a combination of several commands. Alternatively, it is possible to execute a command only if the previous one was performed. These operations are even more useful when combined with bash conditionals.

![Combining Commands](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Combining%20Commands.png)

* Background Operator (&): firefox https://google.com & opens the Firefox browser to Google's homepage and runs it in the background, allowing further terminal interaction.
* Sequential Execution(;): whoami; hostname; pwd runs three commands sequentially, displaying the current user, hostname, and working directory.
* Conditional Execution (&&): mkdir folder_01 && cd folder_01 creates a directory named "folder_01" and then moves to that directory only if the creation is successful.

These examples demonstrate the use of various Linux command operators to combine and control the execution of commands.

## Output and Output Filters

In Linux, output and output filtering control what's displayed in the terminal. Commands like cat, head, and tail serve this purpose, allowing users to view whole files or specific portions of them. This enhances the ability to navigate and manage text data efficiently within the Linux environment.

![Output and Output Filters](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Output%20%26%20Output%20Filters.png)

* Cat - Short for "concatenate," this command reads files sequentially and displays their contents within the terminal. It's primarily used to view entire files, but can also be combined with other commands for more complex operations.
* Head - The head command is similar to the cat command, but it differs in that it only prints the first 10 lines of a file by default. The ability to only print a limited number of lines can help trace information more quickly.
* Tail - The tail command complements the head command, printing the last lines of a file. This is especially common when viewing log files as it enables users to only view the recently added logs rather than the entire file.

## Advanced Filtering

Both the head and tail commands provide the ability to use the -n filter to indicate the exact number of lines you wish to print. This advanced filtering technique offers precise control over the data you view:
* For head: Using the -n filter, you can specify the number of lines to print from the beginning of the file. For example, head -n 5 file.txt will print the first five lines.
* For tail: Similarly, you can use the -n filter with tail to specify the number of lines to print from the end of the file, like tail -n 10 file.txt, which will print the last 10 lines.

Combining these commands with others and utilizing the -n filter enables better and more efficient usage of the system, providing flexibility in how you view and manage data.

![Advanced Filtering](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Advanced%20Filtering.png)

## Less and More Commands

The more command is a basic text pager that allows you to view files page by page. You can scroll forward, but cannot scroll backward (see note below). The main commands you can use with more are:
* Space: Move to the next page.
* Enter: Move to the next line.
* q: Quit the more command.

Note: Newer versions of the more command such as with v2.36.1 allows scrolling forward and backward.

![More Command](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/More%20Commands.png)

The less command provides additional functionalities compared to the more command. It enables forward and backward navigation through a file, offering enhanced flexibility in viewing content. Some key commands you can use with less include:
* Space: Move to the next page.
* b: Move to the previous page.
* Arrow keys: Navigate line by line.
* q: Quit the less command.

![Less command](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Less%20Commands.png)

## Consider the Real World Scenario

* How can combining commands and using advanced filtering techniques contribute to improved resource monitoring and file management within the organization?
* How could Linux operators like "Chain", "Or", "And", and "Background" be strategically applied at CloudTech Innovations to execute various commands under different conditions and enhance the efficiency of system operations during migration to Linux?

## Knowledge Check

What does the "Or II" operator in Linux do?

A. Executes the following command if the previous one is successful.

B. Executes the following command if the previous one fails.

C. Executes the previous command if the next one fails.

D. Executes all commands simultaneously.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which Linux operator executes several commands sequentially, but the commands do not depend on each other?

A. Or ||

B. And &&

C. Background &

D. Chain ;

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

In Linux, the less command enables both forward and backward navigation within a file, a feature not fully supported by all versions of the more command.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Linux operators are your go-to tools for customizing commands and making your tasks run more efficiently.
* You can combine multiple commands in clever ways, either to run them all at once or to make one command depend on the success of another.
* Commands like "cat", "head", and "tail" are essential for manipulating and filtering data right from the terminal.
* When it comes to viewing files, "less" offers more flexibility than "more", making it easier to navigate through content.

# Input, Output, and Redirection

## Data Streams

In Linux, all data in the terminal can be classified into three categories:
* STDIN - STDIN stands for standard input. It includes everything that is inserted into the program. For example, a command is an input in the terminal. However, the command arguments are not an input for the binary.
 *STDOUT - STDOUT stands for standard output. It includes everything that is printed to the user and that is not an error. For instance, the result of the ls command is the output of that specific command.
* STDERR - STDERR is a special type of output that indicates an error, such as denied permission or unavailable files.Errors can be treated differently and filtered.

## Writing & Reading Files

The echo command in Linux is commonly used to display text in the terminal interface. However, it can also be used to write text to a file by utilizing output redirection with the > and >> symbols.
* Using > with echo: This will overwrite the existing content in the file and insert the new content. If the file doesn't exist, it will be created.
* Using >> with echo: This will append the text to the end of the file, preserving the existing content. If the file doesn't exist, it will be created.

![Writing & Reading Files](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Writing%20%26%20Reading%20Files.png)

## Piping

Piping, represented by the | symbol in Linux, is a powerful concept used to connect the output of one command directly to the input of another command. This allows you to chain multiple commands together, using the output of one as the input for the next, without the need for temporary files.

The combination of cat with more is a common use of piping in Linux and allows you to view the content of a file page by page. If you run the command cat file.txt | more in a terminal window, you might see the following output (depending on the size of your terminal window):

![Piping](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Piping.png)

Here, the more command displays the content of the file one page at a time. You can press the spacebar to view the next page, which would reveal the remaining lines (assuming the file contains 9 lines):

![Piping](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Piping%202.png)

## grep Basics

grep is probably one of the most used commands, since it is able to filter the output of a command and display only parts of it. This command is used as a line filter for output. Although stream editors can be employed independently, e.g. grep [file] -e [expression], they are commonly used with pipes. For instance, the output of Is can be piped into grep to filter only certain outputs: ls -1 | grep [file/folder name].

![grep Basics](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/grep%20Basics.png)

## Advanced grep

For a more advanced search, grep can be used with additional flags, such as:
* -i - Ignores case sensitivity.
* -n - Shows the number of the line in which the word was found.
* -r - Recursive, searches for the specified object in all files in the directory and sub-directories.

There are more flags available for advanced usage with grep and you can access the manual page to learn about them by using the command man grep.

## Search Options

Finding files in Linux can be done with the locate or find command. The find command searches the Linux filesystem in real time, providing accurate results. However, it can be slower. It allows for detailed filtering with flags like filetype and filename. On the other hand, the locate command relies on a pre-built database, making it faster but requiring the database to be updated with updatedb for accuracy. While find offers precision, locate emphasizes speed, each catering to different needs.

![Search Options](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Search%20Options.png)

## find

The find command searches for files and directories in a directory hierarchy based on different attributes like name, size, type, etc. Command:
```
find /home/kali/ -name "file_*"
```
* /home/kali/: Specifies the directory in which the search is to be performed.
* -name "file*": Searches for files whose names start with "file_".

Result: Lists the full paths of files in the /home/kali/ directory matching the specified pattern.

## locate

The locate command quickly finds files by name by searching a pre-built database of files. Before using locate, you may need to update the database to ensure it has the latest information about the files on the system. Updating the database: sudo updatedb
* This command updates the database used by locate. It needs root privileges, hence the use of sudo.

Command:
```
locate "file_" | grep "/home/kali/" 
```
* "file_": Specifies the pattern to search for. 
* grep "/home/kali/": Filters the results to include only those in the /home/kali/ directory.

Result: Lists the full paths of files located in the /home/kali/ directory matching the specified pattern.

## awk

awk is a data extraction tool commonly used in Linux systems. It can extract specific data from texts and output the results to the screen. The awk command can also be used to print columns from a given file. In the command, print is directed to the column to be printed by the value of the $x parameter. For example: In the files listed in a directory, filter those that are text files (ending with • txt) and then use awk to print the file permissions and filenames.

![awk](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/awk.png)

* ls -la: This command lists all the files in the current directory, including hidden ones, along with detailed information, such as permissions, owner, group, size, and filename. 
* grep '. txt' : By piping the output of Is -la into grep, we filter the list to only include lines containing the .txt extension (i.e., text files). 
* awk '{print $1, $9}': The awk command processes the filtered list further.

In this example, it prints the 1st and 9th fields of each line, which correspond to the file permissions and the filename, respectively. This example demonstrates how to use Is, grep, and awk with multiple pipes to filter and process information about files in a directory. It provides a flexible way to analyze and manipulate file information without needing specialized knowledge about processes or other system-level details.

## Consider the Real World Scenario

* How can Linux's concept of STDIN, STDOUT, and STDERR be applied to effectively manage data streams and why are these classifications important?
* In what scenarios might the use of piping in Linux prove beneficial and can you think of any real world applications where chaining commands through piping would optimize a task?

## Knowledge Check

What is the purpose of using the>> symbol with the echo command in Linux?

A. Overwrites existing content in a file.

B. Appends text to the end of a file.

C. Searches for a file.

D. Deletes a file.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which command in Linux allows you to connect the output of one command directly to the input of another command?

A. Redirect

B. Append

C. Piping

D. Concatenate

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

The locate command in Linux searches the filesystem in real time, whereas the find command relies on a pre-built database.

<details><summary>Answer</summary>
  <pre>
  False - The locate command in Linux relies on a pre-built database, whereas the find command searches the filesystem in real time.
  </pre>
</details>

## Summary

* Data streams in Linux are categorized into STDIN for input, STDOUT for output, and STDERR for error messages, each serving a specific role in command execution.
* The echo command is a versatile tool that displays text on the screen and writes it to files, especially when used with redirection symbols like > and >>.
* Piping, denoted by the I symbol, allows you to link commands together, enhancing functionality and often used in conjunction with commands like cat, more, and grep.
* The grep command is your go-to for filtering output and it's frequently used in pipes to sift through data.
* When you need to find files, find and locate are your allies, each with its own set of features and use-cases.
* For more advanced data manipulation, grep offers various flags and awk can be used for tasks like data extraction and column-based printing.

# System Monitoring Commands

## Top

The top command in Linux is a powerful tool used to display dynamic, real time information about the system's performance. It provides an ongoing view of the system's active processes, CPU usage, memory utilization, and other vital statistics.

![Top](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/Top.png)

Here are some key features displayed by top:
* Processes: List of running processes, sorted by CPU usage by default.
* CPU Usage: Breakdown of CPU utilization, including user processes, system processes, and idle time.
* Memory Usage: Information about used and free memory, including physical RAM and swap space.
* Uptime: System uptime, load averages, and the number of active tasks.

You can interact with top using various keyboard shortcuts to change the display, sort processes, or perform other tasks. For example, pressing 'P' will sort the processes by CPU usage, while pressing 'M' will sort them by memory usage.

## ps

The ps command in Linux is used to display information about the current processes running on the system. When run without any options, it shows the processes running in the current terminal session for the user. By default, ps reports running processes and their process IDs (PIDs).

![ps](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/ps.png)

The ps -aux command provides a more detailed view of all processes running on the system, regardless of the user or terminal session.
* -a: Show processes for all users.
* -u: Display user-oriented format.
* -x: Show processes not attached to any terminal (e.g., system daemons).

![ps](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/ps%202.png)

## history

The history command in Linux displays the command-line history, listing previously executed commands. This can be very useful for recalling commands that you have recently used. You can use the "!" symbol followed by a command number from the history to re-execute that specific command. This is a quick way to run a command without having to type it out again.

![history](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week1/history.png)

## Consider the Real World Scenario

* How does the top command assist administrators in monitoring and managing system resources and why might this command be preferred over other system monitoring tools?
* Explain the key differences between the basic ps command and the ps -aux command in Linux. How would you use each to achieve specific tasks?

## Knowledge Check

What is the primary function of the top command in Linux?

A. Deleting files.

B. Installing software.

C. Displaying real time system performance.

D. Connecting to remote servers.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which option with the ps command will show processes not attached to any terminal, such as system daemons?

A. -a

B. -u

C. -x

D. -d

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

The history command in Linux is used to delete previously executed commands from the system.

<details><summary>Answer</summary>
  <pre>
  False - The history command displays the command-line history, listing previously executed commands.
  </pre>
</details>

## Summary

* The top command provides a real time view of the system, displaying details about active processes, CPU consumption, memory usage, and system uptime. Users can interact with it using various keyboard shortcuts.
* With the ps command, users can inspect current running processes. Options like -aux enable detailed views that include all user processes, customized formats, and even detached processes.
* The history command acts as a log of previously executed commands. It enables quick recall and execution of past commands through the use of the ! symbol, followed by the specific command number.