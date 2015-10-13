# AWS  Certified SysOps Administrator (Associate)
https://cloudacademy.com/learning-paths/aws-sysops/


### Recommendations by CloudAcademy

Before attempting the "AWS  Certified SysOps Administrator (Associate) " exam, you will need at least most of the skills required for the Solutions Architect Associate level certification. 
For that reason, we recommend you take all three of our Solutions Architect Associate level courses, in addition to the SysOps certification course.


## Finished


## Left Off Here

### AWS120 AWS Lambda:

https://cloudacademy.com/amazon-web-services/aws-compute-fundamentals-course/aws-lambda.html#collapse-1


AWS Lambda allows you to run custom functions without having to provision EC2 instances.

Before you can add your Lambda function, you need to create two roles in IAM. 

* Invocation Role granting permission for 
** events to invoke the function or 
** for Lambda to pull from streams depending on the model used. Lambda models include push and pull. The former is invoked by the service triggering the event. The latter is invoked by Lambda to pull events from various streams. The second role is the 

* Execution Role, which grants access to resources needed by the Lambda Function when it is running. Once both roles have been created, you can have the function.


