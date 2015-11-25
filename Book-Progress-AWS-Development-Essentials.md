Page 31 shows m3.medium as having 1x4G SSD storage but creating a m3.medium on AWS shows:

[root@test-ccom-dirck2 dcopeland]# fdisk -l

    Disk /dev/xvda1: 8589 MB, 8589934592 bytes, 16777216 sectors
    Units = sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes

    Disk /dev/xvdb: 4289 MB, 4289200128 bytes, 8377344 sectors
    Units = sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes

