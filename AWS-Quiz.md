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