This is the progress and notes page for the classes in CBT Nuggets.

# Finished

## AWS Foundations What is Cloud? ... and what is Amazon doing there.
* Various ramblings about the AWS infrastructure and advantages of AWS vs. data center.
* General introduction to cloud computing and the advantages of moving a system to a cloud environment. 

## AWS Foundations: Understanding Elastic Computing and AWS Global Infrastructure.
AWS Global Infrastrcuture
https://aws.amazon.com/about-aws/global-infrastructure/

Regions and Availability Zones
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html

AWS Regions are geographically dispersed locations where Amazon has data centers.
Within the regions are availability zones. Each availability zones is a separate data center.
There are at least two availability zones.

You can ping each region to see the response time of each:
http://www.cloudping.info/

## AWS Foundations: Is AWS Secure? How?
Physical, network, and server are some aspects of security that need to be looked at.
Certifications and accreditation's are obtained as a non-disclosure  and include FIPS, ISO 27001, SOC3, etc.
A complete list can be found at:
http://aws.amazon.com/compliance/

* Securioty Groups
* VPC / ACL - a little more control than security groups - I/E (import/export) send hard drive to them
* VPN Access / Security Gateway to and from your site.
* Dedicated Server - Amazon will allow you dedicated hardware in their data center.
  (Note - I could not find any reference to this on Amazons web site)

### IAM
* Master account created at sign-up, all other added through IAM
* Multifactor authentication support
* API access through Access-ID / Secret Key
* Authentication to your applications handled internally 

 
## AWS Foundations: Sign up for an AWS Account and Get Free Stuff
* Amazons limits are noted at: https://aws.amazon.com/free
* Reserved pricing is cheaper but if it expires, it convert over to normal pricing.
* 

## EC2 Services: Elastic compute Cloud

* EC2 Instances are made up of AMI (Amazon Machine Images)
* Redhat Enterprise 6.4 is part of the free tier available
* Virtual server is a instance - whether it is running or not
* AMI is a machine disk template
* Can't connect a DVD to the cloud unless there is a third party way to do it.
* You can get a single server install of ESXi for free (side note)
* You can import an Virtual machine image from ESXi into AWS and later export it
* You can only export AMI's that have been previously imported.
* When running Windows in AWS, part of the cost of running the instance includes Microsoft licensing.
* Ephemeral storage is temporary storage used by instances and Elastic Block Store (EBS) is 
  permanent storage.
* You can create snapshots of ephemeral storage to preserve any changes to the system.
* S3 is highly reliable storage
* Elastic Compute Unit (ECU) is a basic unit of computing power.
* 1 ECU = 1.0 to 1.2 Ghz 2007 Intel Xeon Processor - combined with the number of cores
* EC2 instance types:
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html
https://aws.amazon.com/ec2/instance-types/
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/t2-instances.html
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Instances.html
* Amazon Horizontal Computing - A term Amazon has created.

# Up Next
## EC2 Services: EC2 Pricing 

* Pricing model
On demand - most expensive
Reserved -
Spot - 

price comparison
http://www.ec2instances.info/

## EC2 Services: Practical EC2 

## AWS Storage: Cloud Storage Options 

## AWS Storage: Practical AWS Storage 

## AWS Services: VPC, ELB, Route53, CloudWatch, and Auto Scaling 

## AWS Services: SES, SNS, SQS 

## AWS Services: Database Options and the AWS API 

## AWS Services: CloudFront, CloudFormation, and Elastic Beanstalk 