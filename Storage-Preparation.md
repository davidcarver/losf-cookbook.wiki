LosF is intended to run from a shared directory between all nodes. This usually means a shared filesystem. For this example, it will be an NFS exported filesystem. A good standard name for the LosF installation directory is "/admin/losf". 

```
Filesystem                      Size  Used Avail Use%  Mounted on
/dev/mapper/vg_os-lv_root       145G  1.9G  135G   2%  /
/dev/md0                        380M   35M  326M  10%  /boot
tmpfs                            32G     0   32G   0%  /dev/shm
/dev/mapper/vg_os-lv_tmp        145G   60M  137G   1%  /tmp
/dev/mapper/vg_os-lv_var        145G   23G  115G  17%  /var
/dev/mapper/vg_storage-lv_home  4.7T   62M  4.5T   1%  /home
/dev/mapper/vg_storage-lv_admin 481G  223G  456G   49% /admin
```

The /var directory should have sufficient space for Cobbler repositories. The /admin directory should have sufficient space for all RPMs that will be installed on all nodes. This may be more than you would expect, because when installing an RPM in LosF, the normal yum repository is not where the rpm is downloaded from. Every rpm added in LosF is instead copied to the local /admin/losf/ installation directory and there should be space to accomodate all of them.