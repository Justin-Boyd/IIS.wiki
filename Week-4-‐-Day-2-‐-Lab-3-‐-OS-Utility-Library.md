# Task 1

Create a Python file named main.py under /home/student/workspace.

![Task 1](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/OS%20Utility%20Library/Task%201.png)

# Task 2

Utilize the import keyword to include the os library in your code.

![Task 2](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/OS%20Utility%20Library/Task%202.png)

# Task 3

Leverage the system() function from the os library to execute a bash script that runs the "ifconfig" command. Ensure the output is stored in a file named "/home/student/workspace/ifconfig.txt" by employing the > operator.

![Task 3](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/OS%20Utility%20Library/Task%203.png)

# Task 4

In this task, your objective is to read through the file named "ifconfig.txt" line by line and process each line individually. Here are the steps you should follow:
1. Initiate a with statement and use the open() function to load the content of "/home/student/workspace/ifconfig.txt" into a variable named "if_file". make sure to specify "read" mode.
2. Set up a for loop, where each iteration corresponds to a line in the file. Do this by using the readlines() method, which treats each line as a seperate list item. Use "line" as the iterator variable.
3. To avoid an empty loop error, add the pass directive in the first line of the loop. This is just a placeholder and can be replaced later when we add actual code to process each line.

![Task 4](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/OS%20Utility%20Library/Task%204.png)

# Task 5

In this task, our objective is to isolate the IP address from a file containing network information. We'll be specifically searching for the line containing our desired information and then breaking down that line into separate words. Follow these straightforward steps:
1. Begin by creating a conditional statement that checks if a certain line contains the word "broadcast". The in keyword in Python is just the tool for this job.
2. Upon finding a line that includes "broadcast", apply the split() function to it. This function will divide the line into a list of individual words.
3. Store the resulting list of words in a variable called "split_line".

![Task 5](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/OS%20Utility%20Library/Task%205.png)

# Task 6

Locate and extract the IP address from the previously created list "split_line". Here are the steps to accomplish this:
1. Utilize list indexing to extract this IP address from the "split_line" list.
2. Once you have extracted the IP address, print it to the console, accompanied by the prefix "Your IP is:". Use print() with f-string formatting method to achieve that.
3. After successfully printing the IP address, terminate the  iteration over the file lines by using the break statement to exit the loop immediately.

![Task 6](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/OS%20Utility%20Library/Task%206.png)

# Task 7

Execute the code by selecting the green play button located at the top right corner of the Integrated Development Environment (IDE) window, and observe the output displayed at the bottom of the screen. If the code runs successfully, click the Next button above. If an error occurs, please return to the previous steps to fix the code.

![Task 7](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/OS%20Utility%20Library/Task%207.png)