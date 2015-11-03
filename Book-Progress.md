Learning Chef (for some reason this book showed up in my account in Packtpub on 10/17/2015) - page 14

Working on Learning AWS OpsWorks. I have the stack created and added the PHP app to the layer with an ELB included. Now added a MySQL Layer. It talks about auto healing on p 46. For more detail on auto healing see:
http://docs.aws.amazon.com/opsworks/latest/userguide/workinginstances-autohealing.html



Left off on page 38 examining the built-in Chef recipes for your layer.

Need to resize the volumes on my existing EBS because I will exceed 30G using the exercises in this book:

http://atodorov.org/blog/2014/02/07/aws-tip-shrinking-ebs-root-volume-size/

Write down details of volume you want to shrink:

    Name: Zabbix CentOS7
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

[centos@ip-172-31-21-241 ~]$ cat /etc/fstab

    #
    # /etc/fstab
    # Created by anaconda on Mon Sep 29 21:48:54 2014
    #
    # Accessible filesystems, by reference, are maintained under '/dev/disk'
    # See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
    #
    UUID=0f790447-ebef-4ca0-b229-d0aa1985d57f /                       xfs     defaults        1 1


Next details of PHP-App volume you want to shrink:

    Name: Staging - php-app1
    Instance ID: i-0277dcc6
    Root device /dev/xvda
    Block devices /dev/xvda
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
    cat /etc/grub.conf
    default=0
    timeout=0

[centos@ip-172-31-21-241 ~]$ df -h

    Filesystem      Size  Used Avail Use% Mounted on
    /dev/xvda1      8.0G  1.6G  6.5G  20% /
    devtmpfs        480M     0  480M   0% /dev
    tmpfs           497M     0  497M   0% /dev/shm
    tmpfs           497M   13M  484M   3% /run
    tmpfs           497M     0  497M   0% /sys/fs/cgroup


[centos@ip-172-31-21-241 ~]$ cat /etc/fstab

    #
    # /etc/fstab
    # Created by anaconda on Mon Sep 29 21:48:54 2014
    #
    # Accessible filesystems, by reference, are maintained under '/dev/disk'
    # See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
    #
    UUID=0f790447-ebef-4ca0-b229-d0aa1985d57f /                       xfs     defaults        1 1