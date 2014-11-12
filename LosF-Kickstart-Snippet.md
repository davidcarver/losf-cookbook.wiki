You probably want LosF to install itself and run for the first time during the kickstart process. 

Copy the LosF snippet into Cobbler
```
[root@master losf]# mkdir /var/lib/cobbler/snippets/LosF
[root@master losf]# ln -s /admin/losf/snippets/update /var/lib/cobbler/snippets/LosF/update

```

