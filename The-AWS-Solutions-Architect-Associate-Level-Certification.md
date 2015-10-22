# Cloud Academy AWS Solutions Architect Associate Training
## AWS Solutions Architect Associate Level Certification Course - Part 1 of 3

# Introduction to the Certification
* The videos themselves along with the related practice quizzes CloudAcademy has made available aren't enough. You'll also need your own practical experience building and destroying real world AWS deployments.
* Overview of the entire Amazon Web Services, AWS
* In 2006 Amazon decided to reallocate some of the excess compute and storage resources left temporarily unused by their retail operation, and make them available for anyone wanting to remotely run their own web applications

# Overview about AWS
* Review of services
* Dynamo DB is a nosql database
* Elastic Cache is a intelligent cache 
* VPC Virtual Private Cloud a critically important service from an exam perspective which allows you to create private networks completely shut off from the internet or other VPCs in which to carry out sensitive communications are developed in.
* The application services cluster includes SQS Simple Queue Service for controlling messages sent between application components. SWF Simple Work Flow for programmatic control of application activity and SES Simple Email Service Amazon's industrial strength outgoing email application. 
* Deployment and management includes elastic beanstalk which provides instances with pre-built software stack environments to simplify application deployments and the templates of CloudFormation which create prefabricated instances for common task like LAMP or WordPress server. 
* SNS Simple Notification Service under mobile services makes pushing messages to mobile subscribe as straight forward integrated task.
* WorkSpaces and Zocalo from Enterprise Applications are unlikely to show up on this exam. 
* Besides this you must also be familiar with Import/Export allowing the physical movement of data between AWS and your local site, Multi-AZ Deployment for airproof failovers, the Elastic IP to associate instances and other resources with static IP addresses and in general the elements of good Disaster Recovery Preparation. 

* AMIs and EBS snapshots are regional and all snapshots can be copied between regions and volumes and instances are tied to specific availability zones. 

* S3 buckets are global
* For some purposes like configuring EC2 instances, availability zones within your current region can be specified. You might in fact want to spread your instances across multiple AZ to protect against failures.
* if one availability zone goes down your servers perhaps running behind the shared load balancer and another zone can pick up at least some of the load. 
* Amazon only bills for the actual resources use.
* You can keep close track to your cost through CloudWatch
*