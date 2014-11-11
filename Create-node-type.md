Configure the kickstart file to be used for the node type in /admin/losf/config/config.clustername 
```
[Kickstarts]
login   = /admin/losf/kickstarts/standard.2drive.raid1
```

Configure the profile to be used for the node type in /admin/losf/config/config.clustername This should correspond with the profile used in cobbler. For example,
```
[root@master kickstarts]# cobbler profile list
   centos6-x86_64
```
So in config.clustername
```
[Profiles]