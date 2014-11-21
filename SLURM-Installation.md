For this example, we will be using the master node as host for the job scheduling services of SLURM.

```
[root@master work_slurm]# yum groupinstall Development Tools
[root@master work_slurm]# losf addpkg rpm-build readline-devel openssl-devel munge-devel munge-libs pam-devel munge
[root@master work_slurm]# update
[root@master work_slurm]# wget http://www.schedmd.com/download/latest/slurm-14.11.0.tar.bz2
[root@master work_slurm]# rpmbuild -ta slurm-14.11.0.tar.bz2

[root@master2 x86_64]# cd ~/rpmbuild/RPMS/x86_64/
[root@master2 x86_64]# for rpm in $(ls ./); do losf addrpm $rpm; done
[root@master2 x86_64]# update


[root@master2 x86_64]# create-munge-key 
[root@master2 x86_64]# service munge restart




In config.cluster
```

[Services/name]
munge                           = on

/etc/slurm/slurm.conf                   = yes
/etc/munge/munge.key            = yes



```

