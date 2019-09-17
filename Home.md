Welcome to the ceph-ansible wiki!

mon
systemctl start ceph-mon@*
systemctl stop ceph-mon@*
systemctl status ceph-mon@*

osd
systemctl start ceph-osd@0
systemctl stop ceph-osd@1
systemctl status ceph-osd@2

Monitor
ceph -s
  cluster:
    id:     126f14c4-7fe1-40e4-94eb-9240b63de5c1
    health: HEALTH_OK

  services:
    mon: 3 daemons, quorum mon1,mon3,mon2x
    mgr: mon3(active)
    mds: cephfs-1/1/1 up  {0=mon2x=up:active}
    osd: 2 osds: 2 up, 2 in

  data:
    pools:   6 pools, 48 pgs
    objects: 33 objects, 3.28KiB
    usage:   2.00GiB used, 748GiB / 750GiB avail
    pgs:     48 active+clean



Add mon,osd
file -> ceph-cluster.ini
#Add mon (minimum 2)
[mons]
...
ceph-cluster-mon-4 ansible_host=10.148.0.7 ansible_user=tapootum
ceph-cluster-mon-5 ansible_host=10.148.0.8 ansible_user=tapootum

[osds]
...
ceph-cluster-osd-4 ansible_host=10.148.0.19 ansible_user=tapootum
ceph-cluster-osd-5 ansible_host=10.148.0.20 ansible_user=tapootum
For osd add file for devices path.
-> host_vars/ceph-cluster-osd-4.yml
-> host_vars/ceph-cluster-osd-5.yml
---
devices:
  - /dev/sdb

Run add mon and osd.
ansible-playbook -i ceph-cluster.ini site.yml

mount cephfs
mount -t ceph mon1:6789,mon2:6789,mon3:6789:/ /mnt/cephfs/ -o name=admin,secret=AQBt2nVdJTd8IBAAViediOarcv8jLJzGTM2Kqg==

Add pool
ceph osd pool create {pool-name} {pg-num} [replicated]
ceph osd pool create test1-pool 128 3

Operation
[root@mon1 ~]# ceph osd df
ID CLASS WEIGHT  REWEIGHT SIZE   USE     AVAIL  %USE VAR  PGS
 0  nvme 0.36609  1.00000 375GiB 1.00GiB 374GiB 0.27 1.00 112
 1  nvme 0.36609  1.00000 375GiB 1.00GiB 374GiB 0.27 1.00 112
                    TOTAL 750GiB 2.00GiB 748GiB 0.27
MIN/MAX VAR: 1.00/1.00  STDDEV: 0