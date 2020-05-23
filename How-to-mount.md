
```sh
ping 172... bioll这台设备的ip通么？

[xugang@cnode lulab_b]$ df -h
Filesystem                                    Size  Used Avail Use% Mounted on
/dev/mapper/centos-root                        99G   59G   35G  63% /
devtmpfs                                       63G     0   63G   0% /dev
tmpfs                                          63G     0   63G   0% /dev/shm
tmpfs                                          63G  9.1M   63G   1% /run
tmpfs                                          63G     0   63G   0% /sys/fs/cgroup
/dev/sda2                                    1014M  197M  818M  20% /boot
/dev/mapper/centos-home                        11T   10T  283G  98% /home
172.22.220.98:/data                            89T  4.1T   81T   5% /databackup
172.235.81.30@tcp:/lustre                      96T   44T   48T  49% /lulab/lustre2
rofs                                           99G   59G   35G  63% /readonly/lustre2
172.235.0.203@tcp:172.235.0.204@tcp:/E_Share  2.3P  1.2P  1.2P  52% /Share2
rofs                                           99G   59G   35G  63% /readonly/Share2
tmpfs                                          13G     0   13G   0% /run/user/6107

sudo mount -t nfs -o vers=3 172.235.81.13:/BioII /BioII

df -h
[xugang@cnode lulab_b]$ df -h
Filesystem                                    Size  Used Avail Use% Mounted on
/dev/mapper/centos-root                        99G   59G   35G  63% /
devtmpfs                                       63G     0   63G   0% /dev
tmpfs                                          63G     0   63G   0% /dev/shm
tmpfs                                          63G  9.2M   63G   1% /run
tmpfs                                          63G     0   63G   0% /sys/fs/cgroup
/dev/sda2                                    1014M  197M  818M  20% /boot
/dev/mapper/centos-home                        11T   10T  283G  98% /home
172.22.220.98:/data                            89T  4.1T   81T   5% /databackup
172.235.81.30@tcp:/lustre                      96T   44T   48T  49% /lulab/lustre2
rofs                                           99G   59G   35G  63% /readonly/lustre2
172.235.0.203@tcp:172.235.0.204@tcp:/E_Share  2.3P  1.2P  1.2P  52% /Share2
rofs                                           99G   59G   35G  63% /readonly/Share2
tmpfs                                          13G     0   13G   0% /run/user/6107
tmpfs                                          13G     0   13G   0% /run/user/7077
172.235.81.13:/BioII                          998T  815T  183T  82% /BioII

#BioII加到 /etc/fstab了，以后启动会自动加载，不用手动了
[xugang@cnode ~]$ cat /etc/fstab

#
# /etc/fstab
# Created by anaconda on Thu Mar 29 19:23:15 2018
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
#
/dev/mapper/centos-root /                       ext4    defaults,usrquota        1 1
UUID=65af1217-1f4c-4012-a2d2-100237a16709 /boot                   xfs     defaults        0 0
/dev/mapper/centos-home /home                   ext4    defaults,usrquota        1 2
/dev/mapper/centos-swap swap                    swap    defaults        0 0
172.235.81.30@tcp:/lustre /lulab/lustre2	lustre	localflock	0 0
172.0.0.100:/ifs/data/400Tfor20Nodes/GenomicsDatabase	/C_Share/GenomicsDatabase nfs	vers=3	0 0
172.22.220.98:/data 	/databackup	nfs	vers=3 0 0
172.235.81.13:/BioII   /BioII 		nfs	vers=3 0 0

```