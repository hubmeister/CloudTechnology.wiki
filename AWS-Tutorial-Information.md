# AWS Various Tutorial
## Deploying a Development Environment in Amazon EC2 Using the AWS Command Line Interface
*
http://docs.aws.amazon.com/cli/latest/userguide/tutorial-ec2-ubuntu.html

## Configure the CLI and Launch an EC2 Instance
http://docs.aws.amazon.com/cli/latest/userguide/tutorial-ec2-ubuntu.html#configure-cli-launch-ec2

## To get information about all instances in the region us-west-2 in AWS:
aws ec2 describe-instances --region us-west-2 > ec2-instances-use-west-2

## To get information about a specific instance in the region us-west-2 in AWS:
aws ec2 describe-instances --instance-ids i-6a9425af --region us-west-2 

## To list the security groups for the us-west-2 region
aws ec2 describe-security-groups --region us-west-2 > security-groups.txt
