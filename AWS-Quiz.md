Which one of the following AWS services has more than a single End-point?

    Amazon Kinesis
    Amazon Route 53
    AWS Elastic Beanstalk +
    Amazon CloudFront

Beanstalk supports 8 regions and 8 end-points - the others have one each

In Amazon AWS, which one of the following statements about Key Pairs is correct?

    Key pairs are used for all Amazon services
    Key pairs are used only for Elastic Load Balancing and AWS IAM
    Key pairs are used only for Amazon SDKs
    Key pairs are used only for Amazon EC2 and Amazon CloudFront +

Key pairs consist of a public and private key, where you use the private key to create a digital signature, and then AWS uses the corresponding public key to validate the signature. Key pairs are used only for Amazon EC2 and Amazon CloudFront.


Which one of the following AWS services let you specify an endpoint that does not include a specific region?

    Amazon Glacier
    Amazon SimpleDB
    Amazon EC2 +
    Amazon SQS

A few services, such as Amazon EC2, let you specify an endpoint that does not include a specific region, for example, https://ec2.amazonaws.com. In that case, AWS routes the endpoint to us-east-1.
LEARN MORE: http://docs.aws.amazon.com/general/latest/gr/rande.html

A user is planning to launch a scalable web application. Which of the below mentioned options will not affect the latency of the application?

    Availability Zone. +
    Provisioned IOPS.
    Instance size.
    Region.

In AWS, the instance size decides the I/O characteristics. The provisioned IOPS ensures higher throughput, and lower latency. The region does affect the latency; latency will always be less when the instance is near to the end user. Within a region the user uses any AZ and this does not affect the latency. The AZ is mainly for fault toleration or HA.

In regard to AWS EC2, the data stored on a local instance store will persist _______.

    only as long as that instance is not stopped
    only as long as that instance is not terminated.
    independently of the life of the instance.
    only as long as that instance is running +

The data stored on a local instance store will persist only as long as that instance is running. However, data that is stored on an Amazon EBS volume will persist independently of the life of the instance.

On Amazon EC2, file encryption depends on the operating system. Amazon EC2 instances running Windows can use the built-in Encrypting File System (EFS) feature. This feature will handle the encryption and decryption of files and folders automatically and make the process transparent to the users. 
What does EFS encryption encrypt?

    Individual files +
    The entire file system
    Individual folders
    Individual files and folders

On Amazon EC2, file encryption depends on the operating system. Amazon EC2 instances running Windows can use the built-in Encrypting File System (EFS) feature. This feature will handle the encryption and decryption of files and folders automatically and make the process transparent to the users .
However, despite its name, EFS doesn’t encrypt the entire file system; instead, it encrypts individual files.

When it comes to accessing (retrieving and storing) data, the cloud is designed to handle massively parallel operations. In order to achieve maximum performance and throughput, you should leverage __________________.

    multiple availability zones
    multiple regions and multiple availability zones
    multiple slave worker nodes
    request parallelization +

When it comes to accessing (retrieving and storing) data, the cloud is designed to handle massively parallel operations. In order to achieve maximum performance and throughput, you should leverage request parallelization. Multi-threading your requests by using multiple concurrent threads will store or fetch the data faster than requesting it sequentially. Hence, wherever possible, the processes of a cloud application should be made thread-safe through a share-nothing philosophy and leverage multi-threading.


A user has developed an application which is required to send the data to a NoSQL database. The user wants to decouple the data sending such that the application keeps processing and sending data but does not wait for an acknowledgement of DB. Which of the below mentioned applications helps in this scenario?

    AWS Simple Queue Service +
    AWS Simple Notification Service
    AWS Simple Query Service
    AWS Simple Workflow

Amazon Simple Queue Service (SQS) is a fast, reliable, scalable, and fully managed message queuing service. SQS provides a simple and cost-effective way to decouple the components of an application. In this case, the user can use AWS SQS to send messages which are received from an application and sent to DB. The application can continue processing data without waiting for any acknowledgement from DB. The user can use SQS to transmit any volume of data without losing messages or requiring other services to always be available.
