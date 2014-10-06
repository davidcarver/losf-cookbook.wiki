Disable selinux, we'll address how to work within selinux in another document.

```
echo 0 > /selinux/enforce
sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/sysconfig/selinux
sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config
```

We will need the EPEL repository
```
rpm -i http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
```

Install some things we will need for cobbler
```
yum -y install cobbler httpd wget bind dhcp
```

