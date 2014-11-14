You can symbolically link files to share a file between two different node types. 

```
[root@master]# cd /admin/losf/config/const_files/clustername/login/
[root@master]# ln -s ../master/hosts
```

Resulting in
```
[root@master login]# pwd
/admin/losf/config/const_files/discovery/login
[root@master login]# ls -al hosts
lrwxrwxrwx. 1 root root 15 Nov 14 09:33 hosts -> ../master/hosts
```