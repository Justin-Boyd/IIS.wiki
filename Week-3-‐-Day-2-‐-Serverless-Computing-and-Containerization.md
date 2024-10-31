# Serverless Computing

Serverless computing is a computational model in which hardware resources are allocated on demand by a cloud service provider (CSP). While there are servers used in the underlying infrastructure, the cloud users are not involved in their management. One of the main goals of serverless computing is to enhance efficiency by only using resources when the applications are active.

## Serverless Computing Benefits

* Cost: Users are only billed for the actual resources consumed during execution, rather than preallocated or reserved resources.
* Scalability: The cloud provider handles scaling, ensuring that the required resources are provisioned based on the demand.
* Efficiency: Developers can quickly deploy and update applications without much overhead, allowing for rapid iteration and development.
* Simplicity: Developers don't need to worry about the operating system, patching, or server maintenance.

## Serverless Computing Drawbacks

* Complex Monitoring: Traditional monitoring and debugging tools may not work seamlessly with serverless architectures.
* Built-in Limitations: Serverless computing can impose a maximum execution time for a single function or limits on resources a function can use.
* No State Management: Maintaining application state between invocations can be challenging and require additional systems.

## Use Cases

* APls and Microservices: Serverless functions can be triggered by HTTP requests, making them a good fit for building scalable and cost-effective APls or microservices.
* Internet of Things (loT): Many loT devices, such as smart speakers and robotic vacuum cleaners, that rely on triggered events can use serverless computing to process, analyze, and act upon this data without the need for provisioning dedicated servers.
* Data Processing on Demand: Events like uploading a file to a storage service or inserting a record into a database can be done by serverless functions.
* Static Websites and Single-Page Applications (SPAs): Serverless computing can be used to directly serve static websites or to manage single-page applications, while also scaling based of incoming traffic."

## Serverless Computing with AWS

AWS provide several ways to implement serverless computing:
* S3 Buckets: The S3 service can be used to deploy single-page websites, which do not rely on complex backend operations.
* Fargate: This service allows for scalable deployment of containers, without the need to set up a dedicated server or a container management system.
* Lambda: Lambda is AWS' Faas (Function-as-a-Service) implementation that is used for event-driven execution of code or Linux executables.

## Estimate the Cost - Exercise

Use Al to estimate the cost of using serverless computing.
1. Navigate to https://chat.openai.com/ and log in to start a conversation.
2. Ask ChatGPT to estimate the cost of using S3 to host a static website.
3. Provide it with details that might be relevant:
> 1. Specify the size of the website: 10Mb.
> 2. Specify the region you will be using: US East (N. Virginia).
> 3. Specify the estimate for daily visitors: 1,000.
> 4. Specify that you'll be using the standard S3 tier.
> 5. Compare it to average hosting costs, which start between5-50 a month.

Note: The Al might make different assumptions during the calculation. You can instruct it to adjust those or start a new conversation to see how the price changes

## Consider the Real World Scenario

* How does the serverless architecture align with CloudTech's current and projected future needs?
* Given the AWS services provided, are there any specific serverless solutions or combinations that would best fit CloudTech's needs?

## Knowledge Check

What is a potential benefit of serverless computing?

A. Increased need for server management.

B. Limited flexibility in scaling.

C. Automatic scaling with user demands.

D. Higher server provisioning costs.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

AWS only offers traditional infrastructure platforms.

<details><summary>Answer</summary>
  <pre>
  False - AWS provides a comprehensive suite of services, catering to both traditional infrastructure needs and modern, cutting-edge IT demands.
  </pre>
</details>

## Summary

* AWS provides a wide range of services, addressing both classic and contemporary IT requirements. 
* Serverless computing enables organizations to run applications without the need to manage or provision servers. 
* One of the key benefits of serverless computing is its capability to automatically scale based on user demands, potentially reducing operational costs and complexities.

# Use Case: Serverless Site Hosting

## Serverless Hosting

Serverless computing is especially useful for hosting static websites or single-page applications (SPAs). An SPA refers to a website with only one page, in which all user interactions are performed without loading other pages, and as such, might not require a backend server. Single-page applications are not necessarily static and can contain dynamic functionality using JavaScript.

## S3 Buckets

Amazon Simple Storage Service (S3) is one of the most popular storage services offered by AWS. It provides object storage through a web service interface and is designed for scalability, high availability, and low latency. S3 stores data as objects within "buckets." Each object consists of the data itself, metadata, and a unique identifier.

## Advantages of Using S3 for Hosting

There are several reasons why S3 makes a great choice compared to traditional web hosting:
1. It does not involve renting or managing servers; you only pay for the storage and data transfer you use.
2. S3 can easily handle large amounts of traffic, whether it's a few visitors or millions.
3. S3 is designed for availability and durability, which means that your website content is safe, resilient, and accessible.

To host an SPA, an S3 bucket must be created and the website file must be uploaded to it. All of this can be done through the AWS console. Let's dive deeper into the process.

## Part 1: S3 Bucket Creation

* Start by searching for S3 In the AWS console search bar and create an S3 bucket to store the site.
* Basic S3 buckets must be set with unique names that only include lowercase characters. In addition, a region must be selected for the files in the bucket to be stored.
* The Block Public Access option at the bottom of the page must not be selected in order for the page to be accessible to the public.

![Part 1: S3 Bucket Creation](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/S3%20Bucket%20Creation.png)

## Part 2: SPA Page Upload

* Once the bucket is created, it can be accessed by clicking its name in the main S3 menu. In the bucket's menu, you can click the Upload button and select the files to upload.
* Add a file to the bucket. This is done by clicking the Add Files button. Once the file is uploaded, its name will appear in the Files and Folders table.
* To save changes to the bucket, click the Upload button.

![Part 2: SPA Page Upload](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/SPA%20Page%20Upload.png)

## Part 3: Accessing the SPA

* To access the SPA, select the bucket via the main S3 page.
* Select the file you uploaded and click Open, which will open the file in a new tab.

![Accessing the SPA](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Accessing%20the%20SPA.png)

## Part 4: Providing Public Access

* To allow public access to the SPA, you need to generate a presigned URL. To do so, click the file name in the S3 bucket and select "Object actions" and "Share with a presigned URL."
* A presigned URL allows public access for a limited time, so a time interval must be set. After setting the time, click Create presigned URL.
* The URL should be automatically copied to your clipboard and can be pasted into a new tab.

![Part 4: Providing Public Access](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Providing%20Public%20Access.png)

## Consider the Real World Scenario

* Considering CloudTech's rapid scaling, how might serverless architecture support their growth in comparison to traditional cloud infrastructures?
* What are some potential challenges or concerns you might face when transitioning websites and web servers to a serverless model?

## Knowledge Check

What are files that are uploaded to S3 buckets known as?

A. Links

B. Objects

C. Databases

D. Blocks

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Why can S3 be chosen for hosting over traditional web hosting?

A. It involves renting or managing servers.

B. It can only handle a few visitors.

C. You pay extra, irrespective of the storage and data transfer you use.

D. It is designed for availability and durability.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

By default, files uploaded to S3 buckets are accessible to the public.

<details><summary>Answer</summary>
  <pre>
  False - By default, public access is blocked and permissions must be modified to allow public access.
  </pre>
</details>

## Summary

* Serverless computing offers the flexibility to run applications without managing or provisioning servers, and it can automatically scale based on user demand.
* Hosting on S3 does not require server management and offers a pay-as-you-go model, reducing costs and operational complexity.
* To host an SPA on S3, one must create an S3 bucket, upload the website files, and provide public access to it.

# Automation and Orchestration

## Automation in the Cloud

Automation in the cloud refers to the process of automatically creating and managing cloud resources, processes, and tasks, without manual intervention. This can include launching a server, backing up customer data, or adding records to a database.

## Automated Tasks Examples

* Auto-Provisioning VMs - Automation in the cloud can be used to provision VMs using code. This means infrastructure can be version-controlled and repeatedly deployed.
* Backup - In the cloud, it is possible to set up automatic backup of data, VMs, and restore procedures to ensure durability and availability.
* Auto Configuration - Automation can be used for configuring and maintaining cloud instances according to desired states and policies.
* Clean Up Retired Infrastructure - Automation can be configured to alert or automatically remove idle resources, such as unused VMs, to limit resource usage.

## Benefits of Automation

* Lower Operating Costs: Automating tasks and processes usually means fewer staff-hours dedicated to repetitive or mundane tasks, but also manual interventions and oversight, which can lead to optimized resource usage.
* Simplified Operations: Automation abstracts the complexities associated with many operational tasks, which can be streamlined into more straightforward workflows.
* Faster Deployment: Automated processes are typically faster than manual ones because they're executed by machines that can process tasks rapidly and consecutively without interruptions.
* Resilience: Automation can be implemented to allow systems to automatically recover and repair from failures by taking corrective actions when errors occur.
* Lower Risk of Errors: Manual tasks are prone to errors due to oversight, fatigue, or a lack of knowledge, whereas automated tasks, when set up correctly, perform the same operations consistently without deviations, reducing the likelihood of mistakes.

## Cloud Orchestration

In large-scale environments, managing multiple automated tasks, as well as coordinating complex cloud services, resources, and workflows, is often referred to as cloud orchestration. Cloud orchestration facilitates rapid adaptation of the cloud environment, allowing it to dynamically adjust based on the required workload.

## Orchestration Example

1. A spike overloads the current servers
2. Allocation of resources for new VMs
3. Configuration of the VMs
4. Deployment of the VMs to the cloud
5. The servers are no longer overloaded

## Automation and Orchestration Tools

Most CSPs offer built-in tools for automation and orchestration, but there are also third-party systems that allow orchestration which is independent of your cloud environment. Some of these are:
* AWS CloudFormation - AWS CloudFormation is a service that facilitates the orchestration of AWS provisioning and third party resources.
* Azure Automation - Azure Automation is used for cloud-based automation and orchestration in both Azure and non-Azure environments.
* Google Cloud Composer - Google Cloud Composer is used to manage and automate software development workflows in off-premises and 
on-premises clouds.
* Terraform - Terraform is an open-source software used to define infrastructure as code. It defines off-premises and on-premises cloud resources using a dedicated configuration language.
* Kubernetes - Kubernetes is an open-source tool used for automated deployment, scaling, and management of containers.

## Consider the Real World Scenario

* How can the benefits of automation be leveraged to enhance the transition to a serverless architecture?
* Are there any tasks that might be more effectively accomplished through manual execution rather than automation?

## Knowledge Check

Which of the following tools is open-source and used for defining infrastructure as code?

A. AWS CloudFormation

B. Azure Automation

C. Google Cloud Composer

D. Terraform

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

What is cloud orchestration primarily concerned with?

A. Simplifying operations only.

B. Coordination and management of complex cloud resources and workflows.

C. Manual tasks only.

D. Keeping the servers overloaded.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Automated processes typically require more staff-hours than manual ones.

<details><summary>Answer</summary>
  <pre>
  False - Automated processes are executed by machines that can carry out several tasks rapidly and consistently.
  </pre>
</details>

## Summary

* Automation in the cloud enables tasks like provisioning VMs, data backup, configuration, and cleanup of retired infrastructure without manual intervention.
* Benefits of automation include lower operating costs, simplified operations, rapid deployment, resilience, and reduced risk of error.
* Tools like AWS CloudFormation, Azure Automation, Google Cloud Composer, Terraform, and Kubernetes assist in both automation and orchestration.

# Containerization

Containers are packages that contain operating system kernels, software, and code required to run applications. Containers can be used to deploy an application with all its dependencies, avoiding the need to set up the application in a new environment. Containers are virtualization solutions that are more efficient than VMs, since they make use of the host's kernel and there is no need to install a complete OS.

## Containers vs Virtual Machines

Containers
* Runs on the host operating system.
* Based on virtualization technologies.
* Fast initialization of instances.
* Cannot be fully isolated from the host OS.
* Low storage and resource requirements.

Virtual Machines
* Runs as a separate guest operating system.
* Based on virtualization technologies.
* Slow initialization of instances.
* Can be fully isolated from the host OS.
* High storage and resource requirements.

## Containerization History

* 2006 - Google announced a new container technology called cgroups (control groups) that can be used to isolate processes.
* 2008 - cgroups was used to create isolated Linux environments in the Linux Containers (LXC) project.
* 2013 - Docker was created as an open-source project used to create and manage application containers.

To date, Docker is one of the most popular tools that leverage container technology. The terms "Docker" and "container" are often used interchangeably.

## Container Management

Containers are typically managed by a container engine which is a software that runs on the main OS. Each container is isolated from the others and is packed with the services and libraries it requires. Unlike virtual machines, containers do not run as a completely separate OS, but instead use the host's OS kernel.

## Container Limitations

Containers use the host's OS kernel to run the application, which limits some containers to the host's capabilities i.e., (Windows containers cannot run on Linux). Also, by default, containers do not save changes, meaning that if they are not implemented correctly, all actions on the container will be lost once it shuts down.

## Containers in the Cloud

Containers are available in all popular cloud service providers (CSPs) and are mostly scalable, allowing companies to quickly and easily deploy additional containers. Each CSP provides its own container service which might be slightly more optimized for its infrastructure, but in terms of configuration, most of the solutions are the same.

## ECS

AWS' container management service is called Elastic Container Service (ECS). ECS can deploy and manage containers that are described using a "task definition". Each task definition specified the configuration of one or more Docker containers. When running container instances in the cloud, users must set up a virtual environment for the containers called a cluster.

## Fargate

To make container management easier, AWS removed the client's responsibility to set up the virtual environment by enabling users to define the required resources and work with the AWS Fargate service. Without Fargate's management, users would have to set up a virtual machine using EC2 and then run containers on it.

## Container Setup Using Fargate

Running a container has three prerequisites: Creating a task definition, a Fargate cluster that will hold the container, and creating a service to initialize the container. The process should be as follows:
1. Create and configure a task definition.
2. Create and configure a new Fargate cluster.
3. Create and configure a new service.
4. Create and configure a security group.
5. Review the deployed container.

## Accessing ECS

* Start by navigating to the ECS management panel.
* Open the search bar, type ECS, and choose the "Elastic Container Service" option.

![Accessing ECS](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Accessing%20ECS.png)

## Step 1: Creating the Container

AWS provides a variety of containers with pre-defined resources and Docker images.
* To create a new container, select the "Create new task definition" option to access the configuration wizard.
* In our case, we will continue with the default configuration and use an Nginx container.

![Step 1: Creating the Container](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Creating%20the%20Container.png)

## Editing the Container

When setting up the task definition, you can adjust the container configuration, including:
* Name: Defines the name of the container.
* Image: Defines the Docker image to be used.
* Memory Limits: Defines the maximum RAM consumption.
* CPU: Defines the virtual CPUs to allocate.
* Port Mapping: Defines the ports to expose.

![Editing the Container]( https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Editing%20the%20Container.png)

## Step 2: Creating the Cluster

After defining the container, you can configure the virtual environment by switching to the "Clusters" menu and selecting the "Create cluster" option.

Note: AWS supports creating clusters of managed infrastructure; for serverless commuting, you should proceed with Fargate.

![Step 2: Creating the Cluster](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Creating%20the%20Cluster.png)

## Editing the Cluster

* Since Fargate takes care of most of the configuration, only a cluster name is required.
* If you wish to monitor how Fargate manages the resources, you can turn on monitoring at an additional cost.

![Editing the Cluster](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Editing%20the%20Cluster.png)

## Step 3: Creating the Service

* Once a cluster is created, you can configure the service to manage the container's number of simultaneous instances.
* A single instance is used by default, but this number can be changed if needed.
* The service configuration also defines the networking setup, load balancing, and scaling.

![Step 3: Creating the Service](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Creating%20the%20Service.png)

## Editing the Service

For the service setup, you need to configure the following:
* Service family: Determines task definition family to use.
* Service name: Defines the name of the service.
* Number of desired tasks: Determines the number of simultaneous instances.

![Editing the Service](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Editing%20the%20Service.png)

## Step 4: Configuring the Security Group

The last step is to set up the security group that defines the networking rules.
* The VPC and subnets relevant will be automatically associated.
* To create a rule, specify the protocol, ports, and relevant traffic source.

After reviewing and confirming the configuration, click "Create" at the bottom of the page to launch the new service.

![Step 4: Configuring the Security Group](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Configuring%20the%20Security%20Group.png)

## Container Initialization

* After the creation of the service, it will be initialized automatically. Fargate allocates the infrastructure and deploys the container.
* During the initialization, you can click "View in Cloud Formation" to see the deployment process.

Note: To review the service, return to ECS > Clusters and look under Services.

![Container Initialization](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Container%20Initialization.png)

## Accessing the Container

* After reaching the service page, switch to the tasks tab and ensure the last status is set to "Running" before moving on.
* While containers take much less time to boot than virtual machines, they still require some time to load.

![Accessing the Container](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Accessing%20the%20Container.png)

## Identifying the Network Interface

* Once the container starts, a network and a public IP address will be allocated.
* To access this information, click the task ID to enter its settings and go to "Networking."
* On the right, you should note the public 1Pv4 address of the interface.

Accessing the container by opening a new tab in the browser and navigating to the public 1Pv4 address will show the Nginx home page.

![Identifying the Network Interface](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Identifying%20the%20Network%20Interface.png)

## Consider the Real World Scenario

* How might containerization complement rapid growth and adaptability as opposed to virtual machines?
* What are the differences between the serverless offerings of S3 and Fargate?

## Knowledge Check

What is the main difference between containers and virtual machines in terms of operating systems?

A. Containers run as a separate guest operating system.

B. Containers run on the host's OS kernel.

C. Virtual machines use the host OS kernel.

D. Virtual machines do not require an OS.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

AWS' container management service is known as ______.

A. Fargate

B. Docker

C. Elastic Container Service

D. LXC

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

By default, containers do not save changes, meaning that actions on the container will be lost once it shuts down.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Containers are efficient packages containing OS kernels, software, and application code, enabling seamless deployment in diverse environments.
* Containers and VMs differ fundamentally; containers run on the host's OS and are more resource-efficient, while VMs run as distinct guest Oss.
* Cloud service providers, including AWS, offer container services. AWS's Elastic Container Service (ECS) is a popular option.
* The serverless container setup involves a sequence: Creating and configuring a container, setting up a cluster, and defining a service to initiate the container task.