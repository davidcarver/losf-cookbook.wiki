Install some dependencies of LosF
```
#perl-Log-Log4perl and perl-Config-IniFiles require EPEL
[root@master ~]# yum install git perl-Env perl-Log-Log4perl yum-plugin-downloadonly perl-Config-IniFiles perl-Log-Message perl-Log-Log4perl perl-Config-IniFiles perl-Time-Piece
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