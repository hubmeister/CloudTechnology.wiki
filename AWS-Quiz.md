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


