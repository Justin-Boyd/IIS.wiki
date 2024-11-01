# Cloud Fundamentals

## What is the Cloud?

The cloud is a generic term that represents the internet from a primarily networking perspective. The term cloud originates fro1m the early network diagrams in which the internet was often represented by a cloud icon to signify the vast and complex infrastructure that users don't need to see or interact with directly.

## What is Cloud Computing?

While cloud often refers to the general concept of internet-based services such as storing data and running applications on remote computers, cloud computing deals with the specifics of how these services are delivered. To date, the National Institute of Standards and Technology (NIST) provides one of the most widely accepted definitions of cloud computing:

"Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction."

## The History of Cloud Computing

The concept of global interconnectivity, in which individuals across the world could access programs and data from any location, was initially proposed in the 1960s. This vision became achievable with the emergence of virtualization technologies in the 1970s through the development of the ARPANET project. During the 2000s, Amazon pioneered some of the initial advancements of the modern development of cloud computing. Since developing a sophisticated infrastructure to handle its massive online retail operations, Amazon became one of the first cloud service providers (CSPs).

## The Rise of Amazon Web Services (AWS)

As Amazon was expanding its product lines and its global presence, the complexity of its technology infrastructure became a significant challenge. Different teams needed varied infrastructure resources and there were inefficiencies in the way resources were allocated. At that time, Amazon's leaders started to discuss the idea of creating a shared layer of infrastructure services that all its teams could rely on, without them having to spend time 0111 general capabilities like storage, computing, or databases.

## Cloud Progress over the Years

* In 2004, Amazon Simple Queue Service (SQS) was the first service launched by AWS, but it wasn't a complete cloud service like some that would follow.
* In 2006, AWS introduced game-changing services: Its Elastic Compute Cloud (EC2) and Simple Storage Service (S3). EC2 allowed developers to run virtual servers in the cloud on-demand, while S3 provided scalable storage solutions.
* In 2008, Google released a beta version of the Google App Engine, allowing developers to host web apps on Google-managed data centers, introducing the first PaaS. 
* In 2010, Microsoft released their own cloud platform, Microsoft Azure (previously Windows Azure). Initially, it focused on .NET programming, but it later expanded its offerings.

In the years that followed, other providers, such as IBM, introduced their own cloud solutions, while Amazon, Google, and Microsoft kept adding new services and tools to their offerings.

## Why Use Cloud Computing?

Cloud computing is built on the idea that you can outsource the maintenance and procurement of computational resources. It offers scalability, elasticity, and efficiency because you don't need to invest heavily in local infrastructure.

Example: A real world analogy of this concept could be storing equipment in our own garage vs. buying a remote storage unit, each having their advantages and disadvantages.

## Benefits of Cloud Computing

* Scalability - Easily scale resources up or down based on demand without the need to purchase and deploy new hardware.
* Cost-effective - Allows for a pay-as-you-go model, eliminating the need for hefty upfront capital investments in hardware.
* Flexibility - Rapid deployment of applications and services without waiting for hardware provisioning.
* Accessibility - Access data and applications from anywhere with an internet connection, facilitating remote work and global collaboration.
* Backup & Recovery - Most cloud service providers offer automated backup and disaster recovery solutions.
* Security - Service models, such as Saas, provide automatic updates, ensuring users always have access to the latest features and security patches.

## Drawbacks of Cloud Computing

* Hidden Costs - While it is mostly cost-effective, unexpected charges can arise from data transfer, additional services, or when scaling beyond certain limits.
* Limited Control - Using third-party services might mean limited customization options and potential challenges integrating with existing systems.
* Internet Dependency - If your internet connection goes down or is slow, access to cloud resources can be impacted.
* Exposure to Attacks - Cloud services are accessible from anywhere on the internet and are more attractive targets for attackers compared to traditional on-premises systems.
* Information Security - Storing sensitive data off-premises can pose risks, especially if the cloud provider lacks adequate security measures.
* Platform Vulnerabilities - Zero-day and other vulnerabilities associated with the cloud provider may result in compromises affecting both the cloud provider and the cloud users.

## Differences Between Clouds

The two main aspects used to differentiate between clouds are their deployment and service models.
* Deployment refers to the distinct ways in which cloud resources, like servers, storage, and applications, are deployed for user or organizational access.
* Service models, on the other, hand define the type and level of control, flexibility, and management provided by cloud services.

## Cloud Service Providers (CSPs)

CSPs are organizations that offer cloud computing resources, such as servers, storage, and networking, in an organized manner for businesses and individuals to access and use without the need for owning and managing physical hardware. While there are quite a few CSPs, the most common ones are:
* Amazon Web Services (AWS): A subsidiary of Amazon that provides cloud services. AWS pioneered cloud migration.
* Microsoft Azure: Microsoft's cloud platform that includes the ability to migrate Active Directories and domains to the cloud.
* Google Cloud Platform (GCP): The newest but (so far) least used cloud platform that features built-in integration with Google services.

## Cloud Deployment Models

The two most common deployment models are:
* Private Cloud: The cloud infrastructure is provisioned for exclusive use by a single organization comprising multiple consumers (e.g., business units). It may be owned, managed, and operated by the organization, a third party, or some combination of them, and it may exist on or off premises.
* Public Cloud: The cloud infrastructure is provisioned for open use by the general public. It may be owned, managed, and operated by a business, academy, or government organization, or some combination of them. It exists on the premises of the cloud provider.

There are two other models, community cloud and hybrid cloud, that vary by their deployment and access, but they are less common and are used for specific purposes.

## Service Models

Service models constitute a method of determining what clients need and what the cloud provider is responsible for managing:
* IaaS - "Infrastructure as a Service," involves the ability to create virtual operating systems. The cloud provider handles the physical host, its hardware, and the physical environment.
* PaaS - "Platform as a Service," involves the ability to provide a complete work environment. The cloud provider handles the infrastructure, OS, middleware, and dev tools.
* SaaS - "Software as a Service," is a model used to deliver access to a hosted software.
* FaaS - "Function as a Service," is a model used to execute code blocks. Faas is a subset of platform as a service (PaaS).

## Common IaaS Options

Compute, IaaS: This refers to creating and managing computing components, including virtual machines, physical servers, and containers.
* E.g., Amazon EC2, Azure Virtual Machines, Google Compute Engine.

Storage, IaaS: Storage services offer flexible solutions for unstructured data, like multimedia (object storage), databases and applications (block storage), and shared file systems (file storage).
* E.g., Amazon S3 (object storage), Amazon EBS (block storage), Azure Blob Storage.

Networking, IaaS: This includes services that enable cloud networking capabilities, such as virtual private clouds (VPCs) for creating isolated network environments, content distribution networks (CDNs) for content distribution to reduce latency, and load balancers for distributing incoming traffic to ensure application responsiveness and availability.
* E.g., Amazon VPC, Azure Vi1rtual Network.

## Common PaaS Options

Application Hosting, PaaS: Platforms under this service allow developers to seamlessly deploy and manage applications. They minimize underlying infrastructure complexities, letting developers focus on coding and application optimization while the platform handles infrastructure-related tasks.
* E.g., Google App Engine, Azure App Services, Heroku.

Databases, PaaS: These are fully managed database services covering traditional relational databases and modern NoSQL databases. The cloud provider handles tasks like backup, patching, and scaling, allowing users to focus on their application's data needs without deep database management expertise.
* E.g., Amazon RDS, Azure SQL Database, Google Cloud SQL.

Analytics and Big Data, PaaS: These platforms specialize in handling large amounts of data by providing tools and frameworks for processing, analyzing, and visualizing data. They eliminate the need to set up complicated data infrastructures, allowing users to quickly identify patterns, gain insights, and make informed decisions based on data.
* E.g., Amazon EMR, Google BigQuery, Azure HDInsight.

## Common SaaS Options

Applications, Saas: These refer to the delivery of complete software applications over the internet. Instead of purchasing and installing software on individual computers or servers, users can access the software and its features directly from a web browser, typically through a subscription model.
* E.g., Google Workspace, Microsoft Office 365, Dropbox, Salesforce.

## Consider the Real World Scenario

* Before engaging with the transition, what aspects should CloudTech take into account for each resource when deciding whether it should be migrated to a public cloud or stay in their private cloud?
* Which services will be most important for CloudTech to focus on in the initial stages of the migration?

## Knowledge Check

What is the primary purpose of cloud computing according to the NIST definition?

A. For social media connectivity.

B. For storing multimedia content like videos and photos.

C. Enabling on-demand network access to a shared pool of computing resources.

D. For gaming and entertainment purposes.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which of the following was one of the first game-changing services introduced by AWS that allowed developers to run virtual servers in the cloud?

A. AWS Lambda

B. Amazon SQS

C. Answer: AWS EC2

D. Amazon Route 53

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Private cloud is a cloud infrastructure provisioned for open use by the general public.

<details><summary>Answer</summary>
  <pre>
  False - Private cloud is provisioned for exclusive use by a single organization.
  </pre>
</details>

## Summary

* Cloud computing offers businesses and individuals the ability to access computing resources on-demand over the internet.
* Adopting cloud computing can offer scalability, cost-effectiveness, flexibility, accessibility, backup/recovery, and security benefits.
* Clouds can be differentiated based on deployment and service models. Common deployment models include private and public clouds.
* Cloud services can be broadly categorized into IaaS, PaaS, and SaaS, each offering different levels of control and management.

# Cloud Security and Account Setup

## Security in the Cloud

When a company migrates to the cloud, some security responsibilities shift to the cloud provider. The cloud provider will suggest security solutions to defend services in the platform and the client's responsibility is to choose which solution to use and configure it. Most cloud providers also supply built-in solutions and documentation to help configure those security measures.

## Shared Responsibility Model

The shared responsibility model is a framework often associated with cloud computing, which delineates the responsibilities of cloud service providers (CSPs) and cloud users in terms of security, compliance, and management. The goal of the framework is to ensure that both parties understand and agree upon who is responsible for what, eliminating gaps that might result in security vulnerabiliHes or compliance failures.

## Provider Responsibility Example: DDoS Protection

A distributed denial-of-service (DDoS) is an attack type categorized by several devices performing a series of actions that prohibit access to a service, typically due to an overloaded service. Web applications and cloud hosted services are prime targets for DDoS attacks. Cloud providers implement DDoS protection that inspects traffic and limits overloads.

## User Responsibility Example: Identity and Access Management

Identity and access management (IAM) refers to services used to control user identity. IAM defines users that can access the cloud and the actions the users can perform. IAM is commonly used to create and manage users, groups, roles, and can also create security policies. It is the responsibility of the cloud user to configure proper access and to limit the ability of low-level users to perform management-related actions.

## Cloud Regulations and Standards

Regulations and standards are not unique to the cloud and differ from one field to another. The goal of these regulations is to set certain requirements for an organization in their respective fields. The regulations may refer to the companies using the cloud, as well as the cloud service providers hosting the platform.

## Regulations and Standards for Cloud Users

* General Data Protection Regulation (GDPR): This EU-based regulation sets rules regarding the protection of personal user information.
* Payment Card Industry Data Security Standard (PCI-DSS): This standard defines how payment information is transferred, stored, and accessed.
* Health Insurance Portability & Accountability Act (HIPAA): A US-based regulation that provides guidelines for medical data storage, access, security, and privacy.

## Regulations and Standards for Providers

* EU Cloud Code of Conduct (CoC): The CoC defines requirements for cloud providers to implement GDPR regulations and protect client data in the cloud.
* ISO 27017 & 27018: Both 27017 and 27018 are standards that focus on cloud providers and set the requirements for a secure cloud environment.

## AWS Accounts

During the course, the process of AWS account creation will be explained to ensure fundamental knowledge on the subject; however, creating a dedicated account will not be required. Preconfigured AWS accounts will be managed on-demand within the course labs as part of the provided training.

## AWS Free Tier

While not part of the training, you have the option to set up a personal AWS account and utilize AWS Free Tier. The free tier accounts are provided by AWS to help users familiarize themselves with its services. Some of the services are always free, while others last 12 months from the initial sign-up date.

## AWS Registration

Register here through the "Create an AWS Account" button located at the top right-hand side, as shown in the example.

![AWS Registration](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/AWS%20Registeration.png)

## User Creation

Creating an AWS account is done by registering a primary account (root). This is done by providing an email address and an account name and selecting "Verify email address". A verification email will be sent to the email account with a confirmation code that needs to be entered to proceed to the next steps.

![User Creation](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/User%20Creation.png)

## Password Setup

The next step requires setting up an account password. A strong password or passphrase should be provided to secure the account. Remember that this will be the root user of the account that will have access to· the most crucial information.

![Password Setup](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Password%20Setup.png)

## Account Setup

The following step requires you to fill in contact information. Select the "Personal" option and provide the information. Select "Continue" to proceed to the next step.

![Account Setup](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Account%20Setup.png)

## Payment Information

This step requires you to enter valid credit card details. To verify the card, it will be charged $1, which will be returned immediately. Select "Continue" to move to the next step.

![Payment Information](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Payment%20Information.png)

## Identity Verification

The next step requires verification via SMS or audio call as a second factor for authentication. Input a personal phone number to receive an SMS, including the country code and the security information. Select "Send SMS" to move to the next part. The verification code can take up to 10 minutes to be received.

![Identity Verification](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Identity%20Verification.png)

## Support Plan

The final step requires the selection of a support plan. Select "Basic support - Free". Select "Complete sign up" to finish the process. When the registration process is completed, you can sign in to the new account. To do so, select "Go to the AWS Management Console".

![Support Plan](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Support%20Plan.png)

![Support Plan](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Support%20Plan%202.png)

## Consider the Real World Scenario

* If CloudTech chooses to go with IaaS, what will your responsibilities include from a security standpoint?
* Why is it important to properly manage identities and access management, especially in a cloud environment?

## Knowledge Check

According to the shared responsibility model, who is responsible for implementing DDoS protection?

A. Cloud user

B. Cloud Service Provider

C. Both

D. Neither

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which standard focuses on cloud providers and sets the requirements for a secure cloud environment?

A. HIPAA

B. PCI-DSS

C. GDPR

D. ISO 27017

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Identity and Access Management (IAM) is mainly the responsibility of the cloud provider.

<details><summary>Answer</summary>
  <pre>
  False - It is the responsibility of the cloud user.
  </pre>
</details>

## Summary

* In cloud migrations, security responsibilities often shift between the company and the cloud provider.
* The shared responsibility model outlines security, compliance, and management duties between cloud service providers and users.
* AWS offers free tier accounts with certain limitations; registration involves several steps, including identity verification and payment information.

# Managing EC2 Instances

## Amazon Elastic Compute Cloud (EC2)

Amazon Elastic Compute Cloud, also known as Amazon EC2, is Amazon's computing service which allows users to rent hardware to run virtual machines (VMs). EC2 uses Amazon Machine Images (AMIs) to configure virtual machines. VMs that run via EC2 are known as EC2 instances.

## Access EC2

The EC2 service can be accessed via the AWS Management Console. Access is granted via the "Launch a virtual machine" button, which should be one of the first options under "Build a Solution".

![Access EC2](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Access%20EC2.png)

## AMI Selection

An Amazon Machine Image (AMI) is a preconfigured OS image that runs the EC2 instance. AWS provides a wide range of AMIs for Windows, Linux, and preconfigured applications.

![AMI Selection](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/AMI%20Selection.png)

## EC2 Advanced Options

Amazon EC2 offers extensive customization, allowing you to define custom memory, storage, and enhanced performance features like EBS-optimized placement groups. Amazon also allows its users to set up robust security and access management tools when creating an instance if those are already known.

![EC2 Advanced Options](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/EC2%20Advanced%20Options.png)

## Launching EC2 Instances

If advanced options are not configured manually, they will be configured automatically in accordance with AWS' predefined default values. All that is left is to launch the instance by selecting "Launch Instance." Some of the advanced options can be seen in the following slides.

![Launching EC2 Instances](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Launching%20EC2%20Instances.png)

## EC2 Instance Types

An instance type defines the virtualized hardware that will be assigned to the instance. Some types are available for free as part of the free tier, while others require payment per use. Many advanced options can be used. By selecting "Review and Launch," the default options will be launched (if advanced options are not selected).

![EC2 Instance Types](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/EC2%20Instance%20Types.png)

## Remote Access: SSH

To remotely access an EC2 instance, two different options can be used: Secure Shell (SSH) and Remote Desktop (RDP). The preferable option is SSH (Secure Shell), which is a command-line interface that requires the creation of a key pair for authentication and can work with slower internet connections.

![Remote Access: SSH](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Remote%20Access%20SSH.png)

## Remote Access: RDP

The second option is to use the Remote Desktop Protocol (RDP), which is a remote access protocol that provides a graphical user interface. This is preferable for Windows instances, but requires a better network connection.

![Remote Access: RDP](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/Remote%20Access%20RDP.png)

## RDP Remote Access

Once the password is provided, it takes a short while to connect. Once a connection is established, the remote VM can be used normally via the RDP window. Note that not all AMls support RDP.

![RDP Remote Access](https://github.com/Justin-Boyd/IIS/blob/main/Images/Weeks/Week3/RDP%20Remote%20Access.png)

## Consider the Real World Scenario

* Considering the diverse AM ls provided by AWS, which might be most suitable for a company like CloudTech Innovations that recently shifted its infrastructure to Linux?
* Which connection method do you foresee CloudTech Innovations most likely adopting for their remote access needs?

## Knowledge Check

What is the primary purpose of an Amazon Machine Image (AMI)?

A. To define the virtualized hardware for the instance.

B. To provide a command-line interface for remote access.

C. To preconfigure an OS image that runs the EC2 instance.

D. To enable EBS-optimized placement groups.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which remote access method is preferable for Windows instances on EC2?

A. SSH

B. RDP

C. EBS

D. AMI

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

All Amazon Machine Images (AMIs) support RDP.

<details><summary>Answer</summary>
  <pre>
  False - Not all AMIs support RDP.
  </pre>
</details>

## Summary

* AWS offers AMIs, essentially ready-made OS templates suitable for various systems, including Linux and Windows, to quickly launch EC2 instances.
* Amazon provides a wide array of personalization choices, from specifying hardware attributes to enhancing performance measures and setting up stringent security protocols.
* There are two primary methods to connect remotely to an EC2: SSH, a command-line tool for inconsistent internet conditions, and RDP, a visual approach best suited for Windows systems, requiring a stable connection.