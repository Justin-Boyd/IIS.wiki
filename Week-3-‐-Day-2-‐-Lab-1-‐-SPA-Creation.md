# Task 1

The first step in using Amazon S3 to host a Single Page Application is to create a new bucket. To create a new bucket, navigate via AWS console to Services, scroll down to Storage, and click S3.

![Task 1](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SPA%20Creation/Task%201.png)

# Task 2

Click Create bucket in the buckets tab to create a new S3 bucket to host the Single Page Application. In the create bucket tab, set the name of the Bucket in lowercase characters to your full name, hyphen"web-page" (for example, john-dow-web-page), and verify that the AWS region is US East (N. Virginia) us-east-1. Create a new bucket after configuring all the settings mentioned above.

![Task 2](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SPA%20Creation/Task%202.png)

# Task 3

Download the attached index.html file to you host machine. Click the name of the newly created bucket and upload the file index.html, by clicking on upload, in the new window click add files, browse to the file index.html, and click Upload.

![Task 3](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SPA%20Creation/Task%203.png)

# Task 4

After the index.html file is successfully uploaded, go to the index.html page by clicking the file's name. Create a pre-signed URL to provide public access to your Single Page Application. Set the webpage to be available for 40 minutes, and generate the URL in the pre-signed URL pop-up.

![Task 4](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SPA%20Creation/Task%204.png)

# Task 5

Copy the signed URL link, open a new incognito tab in your browser, and try to access the index.html object without signing in.

![Task 5](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SPA%20Creation/Task%205.png)

# Task 6

All objects in a bucket must be deleted before the bucket can be deleted. Return to the bucket for the webpage, look for the index.html object, and delete it. Confirm the approval by deleting the object and typing permanently delete in the area below.

![Task 6](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SPA%20Creation/Task%206.png)

# Task 7

To delete the webpage bucket, go to the Buckets page and delete the "web-page" bucket that you created previously.

![Task 7](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/SPA%20Creation/Task%207.png)