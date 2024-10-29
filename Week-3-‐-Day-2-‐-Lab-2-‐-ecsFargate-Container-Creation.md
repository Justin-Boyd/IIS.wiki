# Task 1

Log in to the AWS account, click Services, and navigate to the Elastic Container Service page.

![Task 1](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/ecsFargate%20Container%20Creation/Task%201.png)

# Task 2

* Select Task definitions in the left panel.
* Create a task definition and name it nginx-container-service as the Family name.
* In the Container section, enter nginx-container-service in the Name field and use the nginx:latest image.

![Task 2](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/ecsFargate%20Container%20Creation/Task%202.png)

# Task 3

In the panel to the left, select Clusters, to create a cluster named <your-personal-name>-nginx-cluster and wait for 15 seconds for the cluster to be created.

Note: Ensure Fargate is selected and keep in mind Serverless resources may take some time to allocate, please wait for the notification indicating that the resources were created.

![Task 3](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/ecsFargate%20Container%20Creation/Task%203.png)

# Task 4

In the created cluster, establish a service using the nginx-container-service task definition and set it to run two tasks, and move to the next task (don't click on Create yet).

![Task 4](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/ecsFargate%20Container%20Creation/Task%204.png)

# Task 5

Scroll down to the Networking section to create a security group for the container that allows all inbound HTTP traffic, and name the container <your-personal-name>-nginx-sg.

![Task 5](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/ecsFargate%20Container%20Creation/Task%205.png)

# Task 6

Wait for 20 seconds to access the newly created task Nginx server homepage using its public IP address and a web browser.

![Task 6](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/ecsFargate%20Container%20Creation/Task%206.png)

# Task 7

Delete the nginx-container-service by using the Delete service button and selecting force delete option when the service deletion confirmation dialog appears.

![Task 7](https://github.com/Justin-Boyd/IIS/blob/main/Images/Labs/ecsFargate%20Container%20Creation/Task%207.png)