Disable selinux, how to work with selinux will be in another document. This should both disable selinux in the current running OS and disable selinux perpetually over reboots.

```
[root@master ~]# setenforce 0
[root@master ~]# sed -i 's/SELINUX=enforcing/SELINUX=permissive/g' /etc/sysconfig/selinux
[root@master ~]# sed -i 's/SELINUX=enforcing/SELINUX=permissive/g' /etc/selinux/config
```