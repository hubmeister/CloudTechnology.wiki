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