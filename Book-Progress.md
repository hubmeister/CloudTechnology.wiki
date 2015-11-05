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
    EBS ID vol-16f253e2
    AZ: us-west-2a

    Snapshot Name: Zabbix-CentOS7-vol-snapshot
    View snapshot snap-3bc68a6b
    Block Device /dev/sdf
    EBS ID vol-ce01313a

    Volume Based on Snapshot: View snapshot snap-3bc68a6b
    Volume empty 3G: vol-ce01313a
    Block Device /dev/sdg
    EBS ID vol-571f2fa3

fdisk -l after attaching the volumes
    [root@ip-172-31-21-241 centos]# fdisk -l

    Disk /dev/xvda: 8589 MB, 8589934592 bytes, 16777216 sectors
    Units = sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disk label type: dos
    Disk identifier: 0x000aec37

    Device Boot      Start         End      Blocks   Id  System
    /dev/xvda1   *        2048    16777215     8387584   83  Linux

    Disk /dev/xvdg: 8589 MB, 8589934592 bytes, 16777216 sectors
    Units = sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disk label type: dos
    Disk identifier: 0x000aec37

    Device Boot      Start         End      Blocks   Id  System
    /dev/xvdg1   *        2048    16777215     8387584   83  Linux

    Disk /dev/xvdf: 3221 MB, 3221225472 bytes, 6291456 sectors
    Units = sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes

Now the mkfs.ext4 command:

    [root@ip-172-31-21-241 centos]# mkfs.ext4 /dev/xvdf
    mke2fs 1.42.9 (28-Dec-2013)
    Filesystem label=
    OS type: Linux
    Block size=4096 (log=2)
    Fragment size=4096 (log=2)
    Stride=0 blocks, Stripe width=0 blocks
    196608 inodes, 786432 blocks
    39321 blocks (5.00%) reserved for the super user
    First data block=0
    Maximum filesystem blocks=805306368
    24 block groups
    32768 blocks per group, 32768 fragments per group
    8192 inodes per group
    Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912

    Allocating group tables: done                            
    Writing inode tables: done                            
    Creating journal (16384 blocks): done
    Writing superblocks and filesystem accounting information: done 

Here you need to sort out the UUID conflicts
https://liquidat.wordpress.com/2007/10/15/short-tip-get-uuid-of-hard-disks/

    There are several ways to get the UUID. The first one uses the /dev/ directory. While you are on is you might want to check other by-* directories, I never knew of them.

    $ ls -l /dev/disk/by-uuid
    lrwxrwxrwx 1 root root 10 11. Okt 18:02 53cdad3b-4b01-4a6c-a099-be1cdf1acf6d -> ../../sda2
    Another way to get the uuid by usage of the tool blkid:

    $ blkid /dev/sda1
    /dev/sda1: LABEL="/" UUID="ee7cf0a0-1922-401b-a1ae-6ec9261
    
Make the directories and and mount the file systems:

    mkdir /source
    mkdir /target
    [root@ip-172-31-21-241 centos]# mount /dev/xvdg1 /source
    [root@ip-172-31-21-241 centos]# mount /dev/xvdf /target

Now run rsync to sync up the file systems:

    [root@ip-172-31-21-241 centos]# rsync -aHAXxSP /source/ /target
    lots of output here and then finally:
    sent 1513077677 bytes  received 1010776 bytes  17708636.88 bytes/sec
    total size is 1538175084  speedup is 1.02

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

[centos@ip-172-31-21-241 ~]$ cat /etc/mtab
 
    rootfs / rootfs rw 0 0
    proc /proc proc rw,nosuid,nodev,noexec,relatime 0 0
    sysfs /sys sysfs rw,nosuid,nodev,noexec,relatime 0 0
    devtmpfs /dev devtmpfs rw,nosuid,size=490748k,nr_inodes=122687,mode=755 0 0
    securityfs /sys/kernel/security securityfs rw,nosuid,nodev,noexec,relatime 0 0
    tmpfs /dev/shm tmpfs rw,nosuid,nodev 0 0
    devpts /dev/pts devpts rw,nosuid,noexec,relatime,gid=5,mode=620,ptmxmode=000 0 0
    tmpfs /run tmpfs rw,nosuid,nodev,mode=755 0 0
    tmpfs /sys/fs/cgroup tmpfs rw,nosuid,nodev,noexec,mode=755 0 0
    cgroup /sys/fs/cgroup/systemd cgroup rw,nosuid,nodev,noexec,relatime,xattr,release_agent=/usr/lib/systemd/systemd-cgroups-agent,name=systemd 0 0
    pstore /sys/fs/pstore pstore rw,nosuid,nodev,noexec,relatime 0 0
    cgroup /sys/fs/cgroup/cpuset cgroup rw,nosuid,nodev,noexec,relatime,cpuset 0 0
    cgroup /sys/fs/cgroup/cpu,cpuacct cgroup rw,nosuid,nodev,noexec,relatime,cpuacct,cpu 0 0
    cgroup /sys/fs/cgroup/memory cgroup rw,nosuid,nodev,noexec,relatime,memory 0 0
    cgroup /sys/fs/cgroup/devices cgroup rw,nosuid,nodev,noexec,relatime,devices 0 0
    cgroup /sys/fs/cgroup/freezer cgroup rw,nosuid,nodev,noexec,relatime,freezer 0 0
    cgroup /sys/fs/cgroup/net_cls cgroup rw,nosuid,nodev,noexec,relatime,net_cls 0 0
    cgroup /sys/fs/cgroup/blkio cgroup rw,nosuid,nodev,noexec,relatime,blkio 0 0
    cgroup /sys/fs/cgroup/perf_event cgroup rw,nosuid,nodev,noexec,relatime,perf_event 0 0
    cgroup /sys/fs/cgroup/hugetlb cgroup rw,nosuid,nodev,noexec,relatime,hugetlb 0 0
    configfs /sys/kernel/config configfs rw,relatime 0 0
    /dev/xvda1 / xfs rw,relatime,attr2,inode64,noquota 0 0
    rpc_pipefs /var/lib/nfs/rpc_pipefs rpc_pipefs rw,relatime 0 0
    systemd-1 /proc/sys/fs/binfmt_misc autofs rw,relatime,fd=32,pgrp=1,timeout=300,minproto=5,maxproto=5,direct 0 0
    debugfs /sys/kernel/debug debugfs rw,relatime 0 0
    mqueue /dev/mqueue mqueue rw,relatime 0 0
    hugetlbfs /dev/hugepages hugetlbfs rw,relatime 0 0
    nfsd /proc/fs/nfsd nfsd rw,relatime 0 0