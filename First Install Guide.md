Disable selinux, how to work with selinux will be in another document.

```
[root@master ~]# setenforce 0
[root@master ~]# sed -i 's/SELINUX=enforcing/SELINUX=permissive/g' /etc/sysconfig/selinux
[root@master ~]# sed -i 's/SELINUX=enforcing/SELINUX=permissive/g' /etc/selinux/config
```

Allow cluster networks access to this master host in /etc/sysconfig/iptables
```
-A INPUT -s 192.168.100.0/24 -j ACCEPT
```

Restart iptables to apply the new configuration
```
root@master config]# service iptables restart
```


Add the EPEL repository
```
rpm -i http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
```

Upgrade all packages
```
yum -y upgrade
```

Install some things we will need for cobbler
```
yum -y install cobbler httpd wget bind dhcp
```

Configure cobbler server address in /etc/cobbler/settings
```
server: 192.168.100.2
```

Configure cobbler to enable dns management in /etc/cobbler/settings
```
manage_dns: 1
```
Configure cobbler kickstart password in /etc/cobbler/settings
```
# The simplest way to change the password is to run 
# openssl passwd -1
# and put the output between the "" below.
default_password_crypted: "$1$mF86/UHC$WvcIcX2t6crBz2onWxyac."
```

Configure cobbler to manage forward and reverse dns zones in /etc/cobbler/settings
```
manage_forward_zones: ['clustername.tacc.utexas.edu']
manage_reverse_zones: ['192.168.100']
```

Configure cobbler to send PXE booting clients to the master node
```
next_server: 192.168.100.2
```

Configure cobbler to manage dhcp
```
manage_dhcp: 1
```

Configure the dhcp server through cobbler in /etc/cobbler/dhcp.template
You should only really need to modify this block
```
subnet 192.168.100.0 netmask 255.255.255.0 {
     option routers             192.168.100.1;
     option domain-name-servers 192.168.100.2;
     option subnet-mask         255.255.255.0;
     range dynamic-bootp        192.168.100.10 192.168.100.125;
```

Configure the name server through cobbler in /etc/cobbler/named.template
You should only really need to modify this block
```
options {
          listen-on port 53 { 192.168.100.2; };
          directory       "/var/named";
          dump-file       "/var/named/data/cache_dump.db";
          statistics-file "/var/named/data/named_stats.txt";
          memstatistics-file "/var/named/data/named_mem_stats.txt";
          allow-query     { 192.168.100.0/24; };
          allow-transfer  { 129.100.100.50; };
          recursion yes;
};
```

For tftp, start xinetd
```
[root@master ~]# service xinetd start
[root@master ~]# chkconfig xinetd on
```

Start cobbler for the first time
```
[root@master ~]# service httpd start
Starting httpd: 
[root@master ~]# service cobblerd start
Starting cobbler daemon:                                   [  OK  ]
```

Always start cobbler and httpd
```
[root@master ~]# chkconfig cobblerd on
[root@master ~]# chkconfig httpd on
```

Get the network bootloaders for cobbler
```
[root@master ~]# cobbler get-loaders
```

You can now cobbler sync for the first time
```
[root@master ~]# cobbler sync
```

Create a distribution in Cobbler, in this example we are using 6 (rolling)
There are a few ways to do this, rsync is probably the best in most situations
```
[root@master ~]# cobbler import --path=rsync://ftp.utexas.edu/CentOS/6/os/x86_64/ --name=centos6 --arch=x86_64
```

Make a mirror for the main operating system, EPEL, updates, and extras.
```
[root@master ~]# cobbler repo add --mirror=http://mirror.utexas.edu/centos/6/extras/x86_64/ --name=centos6
[root@master ~]# cobbler repo add --mirror=http://mirror.utexas.edu/epel/6/x86_64 --name=epel6
[root@master ~]# cobbler repo add --mirror=http://mirror.utexas.edu/centos/6/updates/x86_64 --name=updates6
[root@master ~]# cobbler repo add --mirror=http://mirror.utexas.edu/centos/6/extras/x86_64/ --name=extras6
```

It is a good habit to run cobbler sync after making changes to cobbler.
```
[root@master ~]# cobbler sync
```

Mirror the repositories we have added to the local machine. 
```
[root@master ~]# cobbler reposync
```

Add the mirrors to our system profile in cobbler
```
[root@master ~]# cobbler profile edit --name=centos6-x86_64 --repos="centos6 epel6 updates6 extras6"
```

Install some dependencies of LosF
```
[root@master ~]# yum install git yum perl-Log-Log4perl yum-plugin-downloadonly perl-Config-IniFiles
```
Install LosF, /admin is the normal location for this.
```
[root@master ~]# cd /admin
[root@master admin]# wget https://github.com/hpcsi/losf/archive/master.zip
[root@master admin]# unzip master.zip
[root@master admin]# mv losf-master/ losf
```

Create this configuration file for losf, containing one simple location identifying the configuration directory.
``` 
[root@master admin]# echo "/admin/losf/config/" > /admin/losf/config/config_dir
```

Run this configuration utility, passing it a single argument representing your desired cluster name.
```
[root@master admin]# /admin/losf/initconfig clusternamehere
```

You probably want to have these losf related locations in your path as root, so add this to your /root/.bashrc
```
# Losf paths
if [ -d /admin/losf/utils ];then
    export PATH=/admin/losf/utils:$PATH
fi

if [ -d /admin/losf ];then
    export PATH=/admin/losf:$PATH
fi
```

Add an NFS export for the /admin directory to share the losf configuration for the nodes in /etc/exports
```
/admin 192.168.100.0/255.255.255.0(rw,async,no_root_squash)
```

Start the NFS service
```
[root@master ~]# service nfs start
[root@master ~]# chkconfig nfs on
```

At this point, you should be able to run the update utility on the master node like this
```
[root@master ~]# update
** Config dir -> /admin/losf/config
** Checking on OS packages to remove (discovery:master)
** Checking on Custom packages to remove (discovery:master)
** Syncing OS packages (discovery:master)
** Syncing Custom packages (discovery:master)
** Syncing configuration files (discovery:master)
** Syncing partial file contents (discovery:master)
** Syncing non-existence of configuration files (discovery:master)
** Syncing soft links (discovery:master)
** Syncing runlevel services (discovery:master)
** Syncing file/directory permissions (discovery:master)

OK: [RPMs: OS     0/0  Custom     0/0] [Files:    0/0] [Links:   0/0] [Services:   0/0] [Perms:   0/0] -> master
```

The installation is now done, you probably want to add a new "node type" next. You will find how to do that in another section of this documentation.