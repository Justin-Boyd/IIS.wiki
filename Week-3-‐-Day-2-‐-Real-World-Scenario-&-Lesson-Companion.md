# Scenario:

Weeks had passed since the inception of the AWS migration project, and you'd been neck-deep in AWS documentation, forums, and seminars. The deeper you delved, the clearer the picture became: AWS was not just a traditional infrastructure platform. It was a universe of its own, offering a breadth of services and architectures that catered to both classic and modern IT needs. One morning, during a brainstorming session with your team, an interesting idea sprang up. "What if," began one of your colleagues, "instead of merely transitioning to another cloud infrastructure like we initially did with Linux, we leap to the latest in cloud architecture? What if we go serverless?" Serverless computing will allow CloudTech to run its applications without provisioning or the need to manage servers. It would automatically scale with the number of users, resulting in reduced operational complexity and costs. Considering CloudTech's business model and its rapid scaling, serverless seemed like a golden opportunity. The idea was pitched to the upper management and after a few deliberations and a cost-benefit analysis, the management was on board. They asked you to provide a proof of concept by setting both their portfolio websites and one of their web servers using this technology. As a system administrator, you need to:
* Research and understand fundamental principles behind serverless computing, focusing on how CSPs implement them.
* Understand the advantages of serverless computing for hosting static websites and SPAs.
* Demonstrate the complete process of hosting a static website using S3.
* Recognize how different tasks can be automated within the cloud environment.
* Understand the fundamental concept of containers as well as the differences and use cases between containers and virtual machines.
* Learn the step-by-step process to set up containers using serverless infrastructure.

## Task 1: Define the Dependencies

* What are the prerequisites required to understand the scenario?
* What are the main assumptions underlying the scenario?
* What external factors can affect the outcome of the scenario?
* What are the potential risks and challenges associated with the scenario?

## Task 2: Assess the Needs

* What is the purpose of the scenario and what needs does it aim to address?
* What skills or knowledge are needed to successfully address the needs of the scenario?
* What resources are required to address the needs of the scenario and how can they be acquired?

## Task 3: Create an Implementation Plan

* What are the main steps required to implement the solution to the scenario?
* What resources (e.g., materials, personnel, time, budget) are needed to implement the solution?
* How can the solution be broken down into smaller, manageable tasks?

# Lesson Companion

## Serverless Computing and Containerization

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Serverless Computing​

1. What is the main idea behind serverless computing and how does it differ from traditional server management?
2. Why is serverless computing designed to improve efficiency and what is one way it achieves this efficiency?
3. How does serverless computing affect the cost of using cloud resources and why is this advantageous for users?
4. In terms of scalability, what role does the cloud provider play in serverless computing?
5. What is one benefit of serverless computing for developers, particularly in terms of application deployment and updates?
6. Why do developers find serverless computing simpler and what are some specific things they don't need to worry about?
7. What is a potential challenge related to monitoring and debugging in serverless architectures?
8. Describe one of the built-in limitations of serverless computing.
9. What difficulty can users face regarding state management when using serverless computing?
10. Name three use cases in which serverless functions are a good fit and briefly explain why they are suitable for serverless computing.
11. How can serverless computing be applied in the context of Internet of things (IoT) devices?
12. Provide examples of events that can be processed using serverless functions.
13. How can serverless computing be utilized for static websites and single-page applications (SPAs), and why is it beneficial for these purposes?
14. What are the three ways in which AWS enables the implementation of serverless computing?
15. Briefly explain the use case for S3 buckets in AWS's serverless computing offerings.
16. How does Fargate contribute to scalable deployment and what does it eliminate the need for?
17. What is AWS Lambda and what types of tasks is it commonly used for in serverless computing?
18. Describe the objective of the "Estimate the Cost" exercise mentioned in the content.
19. List the specific instructions provided for the exercise.
20. Why is it important to compare the estimated cost with the average hosting cost, and what factors might influence the cost estimation in serverless computing?

## Use Case: Serverless Site Hosting

1. What type of websites or applications is serverless computing particularly useful for hosting?
2. Explain what a single-page application (SPA) is and why it might not require a backend server.
3. Can SPAs contain dynamic functionality, and if so, what technology enables this?
4. What is Amazon Simple Storage Service (S3) and what is it designed for in terms of storage?
5. What components are stored within an S3 object?
6. What are the key features of S3 that make it suitable for hosting websites?
7. List three reasons why using S3 for hosting is advantageous compared to traditional web hosting.
8. What is the primary cost associated with using S3 for hosting?
9. What does it mean for S3 to be designed for availability and durability?
10. How can you access the AWS console and initiate the creation of an S3 bucket?
11. What are the naming requirements for basic S3 buckets and why is it important to choose unique names?
12. What should be done regarding the "Block Public Access" option when creating an S3 bucket?
13. After creating an S3 bucket, which steps are involved in uploading files for your SPA?
14. What term is used to refer to files uploaded to S3 buckets?
15. Describe the process of accessing the SPA once it's hosted in an S3 bucket.
16. How can you enable public access to your SPA hosted on S3 and what is a presigned URL used for?
17. What is the purpose of setting a time interval for the presigned URL and how do you generate and use it?

## Automation and Orchestration​

1. What is the definition of automation in the context of cloud computing?
2. Can you provide examples of tasks that can be automated in the cloud?
3. Explain how automation can be utilized for auto-provisioning virtual machines (VMs).
4. How does automation enhance data backup processes in the cloud?
5. In what way can automation be applied to configure and maintain cloud instances?
6. What role does automation play in cleaning up retired infrastructure in the cloud?
7. How does automation help lower operating costs in cloud environments?
8. What is the main advantage of automation when it comes to simplifying operations?
9. Why do automated processes generally lead to faster deployments in the cloud?
10. Describe how automation contributes to the resilience of cloud systems.
11. What is the primary reason for a lower risk of errors when using automation in the cloud?
12. What does the term "cloud orchestration" refer to, especially when managing multiple automated tasks and complex cloud services?
13. How does cloud orchestration facilitate the quick adaptation of the cloud environment?
14. Can you outline the steps in the provided orchestration example involving a spike in server load?
15. Name a few cloud service providers that offer built-in tools for automation and orchestration.
16. What is the significance of third-party orchestration tools that are independent of a specific cloud environment?
17. List some of the automation and orchestration tools mentioned for AWS, Azure, Google Cloud, and more.
18. Briefly describe the purpose or use case of each of the following tools: AWS CloudFormation, Azure Automation, Google Cloud Composer, Terraform, and Kubernetes.

## Containerization​

1. What does the term "containers" refer to in the context of cloud computing?
2. How do containers simplify the deployment of applications in comparison to traditional methods?
3. What is a key difference between containers and virtual machines when it comes to running on the host operating system?
4. Why do containers generally have lower storage and resource requirements compared to virtual machines?
5. What significant container technology was introduced by Google in 2006 and what was its purpose?
6. Describe the role of Docker in the history of containerization.
7. How are containers managed in terms of isolation from other containers and their interaction with the host's operating system?
8. Explain the difference in the level of isolation between containers and virtual machines.
9. What is one limitation of containers related to their use of the host OS kernel?
10. With respect to data retention, what happens if containers are not implemented correctly?
11. Where can containers be found in cloud environments and what advantage do they offer in terms of scalability?
12. How do cloud service providers optimize container services for their infrastructure while maintaining similar configurations?
13. What is AWS's Elastic Container Service (ECS) and what is its primary purpose?
14. What is the significance of setting up a virtual environment when running a container instance in the cloud?
15. How does AWS Fargate simplify container management for users compared to traditional methods?
16. How would users run containers in the AWS environment in the absence of Fargate?
17. What are the three prerequisites for running a container using Fargate?
18. Can you outline the steps involved in setting up a container using Fargate, from creating a task definition to reviewing the deployed container?
19. What happens automatically after the creation of a container using Fargate?
20. How can you access a container once it has been initialized in the AWS environment?