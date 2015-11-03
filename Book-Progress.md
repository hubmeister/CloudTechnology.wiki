Learning Chef (for some reason this book showed up in my account in Packtpub on 10/17/2015) - page 14

Working on Learning AWS OpsWorks. I have the stack created and added the PHP app to the layer with an ELB included. Now added a MySQL Layer. It talks about auto healing on p 46. For more detail on auto healing see:
http://docs.aws.amazon.com/opsworks/latest/userguide/workinginstances-autohealing.html



Left off on page 38 examining the built-in Chef recipes for your layer.

Need to resize the volumes on my existing EBS because I will exceed 30G using the exercises in this book:

http://atodorov.org/blog/2014/02/07/aws-tip-shrinking-ebs-root-volume-size/

Write down details of volume you want to shrink:

    Name: AWS-Linux
    Instance ID: i-4d93c888
    Root device /dev/sda1
    Block devices /dev/sda1
    AZ: us-west-2a


/etc/grub file:

    cat /etc/grub.conf
    default=0
    timeout=0


    title CentOS Linux (3.10.0-229.11.1.el7.x86_64) 7 (Core)
	root (hd0)
	kernel /boot/vmlinuz-3.10.0-229.11.1.el7.x86_64 ro root=UUID=0f790447-ebef-4ca0-b229-d0aa1985d57f console=hvc0 LANG=en_US.UTF-8
    title CentOS Linux 7 (3.10.0-123.8.1.el7.x86_64)
	root (hd0)
	kernel /boot/vmlinuz-3.10.0-123.8.1.el7.x86_64 ro root=UUID=0f790447-ebef-4ca0-b229-d0aa1985d57f console=hvc0 LANG=en_US.UTF-8
	initrd /boot/initramfs-3.10.0-123.8.1.el7.x86_64.img


[centos@ip-172-31-21-241 ~]$ df -h

    Filesystem      Size  Used Avail Use% Mounted on
    /dev/xvda1      8.0G  1.6G  6.5G  20% /
    devtmpfs        480M     0  480M   0% /dev
    tmpfs           497M     0  497M   0% /dev/shm
    tmpfs           497M   13M  484M   3% /run
    tmpfs           497M     0  497M   0% /sys/fs/cgroup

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

