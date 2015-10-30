Learning Chef (for some reason this book showed up in my account in Packtbub on 10/17/2015) - page 14

Working on Learning AWS OpsWorks. I have the stack created and added the PHP app to the layer with an ELB included. Now added a MySQL Layer. It talks about auto healing on p 46. For more detail on auto healing see:
http://docs.aws.amazon.com/opsworks/latest/userguide/workinginstances-autohealing.html


Left off on page 38 examining the built-in Chef recipes for your layer.

Need to resize the volumes on my existing EBS because I will exceed 30G using the exercises in this book:

http://atodorov.org/blog/2014/02/07/aws-tip-shrinking-ebs-root-volume-size/