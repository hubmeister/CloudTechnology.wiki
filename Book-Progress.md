Learning Chef (for some reason this book showed up in my account in Packtpub on 10/17/2015) - page 14

Working on Learning AWS OpsWorks. I have the stack created and added the PHP app to the layer with an ELB included. Now added a MySQL Layer. It talks about auto healing on p 46. For more detail on auto healing see:
http://docs.aws.amazon.com/opsworks/latest/userguide/workinginstances-autohealing.html



    ```no-highlight
    [See below](#Deep-Dive Details Section) for details.
    ...
    Deep-Dive Details Section
    =========================
    ...
    ```


Left off on page 38 examining the built-in Chef recipes for your layer.

Need to resize the volumes on my existing EBS because I will exceed 30G using the exercises in this book:

http://atodorov.org/blog/2014/02/07/aws-tip-shrinking-ebs-root-volume-size/

Write down details of volume you want to expand:

Name: AWS-Linux
Instance ID: i-6cba8ba9
Root device /dev/xvda
Block devices /dev/xvda
AZ: us-west-2a


/etc/grub file:

    ```no-highlight
    default=0
    fallback=1
    timeout=1
    hiddenmenu

    [See below](#Deep-Dive Details Section) for details.
    ...
    Deep-Dive Details Section
    =========================
    ...
    ```


/etc/grub file:
    default=0
    fallback=1
    timeout=1
    hiddenmenu

/etc/grub file:

default=0
fallback=1
timeout=1
hiddenmenu

title Amazon Linux 2015.03 (3.14.48-33.39.amzn1.x86_64)
root (hd0,0)
kernel /boot/vmlinuz-3.14.48-33.39.amzn1.x86_64 root=LABEL=/ console=ttyS0
initrd /boot/initramfs-3.14.48-33.39.amzn1.x86_64.img

df -h
[ec2-user@ip-172-31-23-121 ~]$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvda1      7.8G  1.2G  6.6G  15% /
devtmpfs        490M   56K  490M   1% /dev
tmpfs           499M     0  499M   0% /dev/shm

[ec2-user@ip-172-31-23-121 ~]$ cat /etc/fstab

LABEL=/     /           ext4    defaults,noatime  1   1
tmpfs       /dev/shm    tmpfs   defaults        0   0
devpts      /dev/pts    devpts  gid=5,mode=620  0   0
sysfs       /sys        sysfs   defaults        0   0
proc        /proc       proc    defaults        0   0

[ec2-user@ip-172-31-23-121 ~]$ cat /etc/mtab
rootfs / rootfs rw 0 0
proc /proc proc rw,relatime 0 0
sysfs /sys sysfs rw,relatime 0 0
devtmpfs /dev devtmpfs rw,relatime,size=500892k,nr_inodes=125223,mode=755 0 0
devpts /dev/pts devpts rw,relatime,gid=5,mode=620,ptmxmode=000 0 0
tmpfs /dev/shm tmpfs rw,relatime 0 0
/dev/xvda1 / ext4 rw,noatime,data=ordered 0 0
none /proc/sys/fs/binfmt_misc binfmt_misc rw,relatime 0 0