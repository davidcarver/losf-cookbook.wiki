What if, F12 pxe boot... turn of ipv4 dhcp, and it fails ove to the ib one?

Netbooting over Infiniband is accomplished through Mellanox's FlexBoot. There may be other ways to pass a PXE rom to an infiniband card, but this is the path of least resistance for the hardware being used to write this document at this time.


> For an InfiniBand port, Mellanox FlexBoot implements a network driver with IP over IB 
> acting as the transport layer. IP over IB is part of the Mellanox OFED for Linux software 
> package. The binary code is exported by the device as an expansion ROM image.
> For detailed information on Mellanox FlexBoot see Mellanox FlexBoot User Manual


Get your infiniband drivers installed. You probably want to reboot after installing these packages.
```
yum -y install libmlx4 libmthca ibutils infiniband-diags
```

Make the driver for IP over IB load every time by making this file.
```
[root@scout16.rustler]# pwd
/etc/sysconfig/modules
[root@scout16.rustler]# vim ib.modules
[root@scout16.rustler]# chmod +x ib.modules 
[root@scout16.rustler]# cat ib.modules 
#!/bin/bash

# Common modules
modprobe rdma_ucm 2>&1
modprobe ib_umad 2>&1
modprobe ib_uverbs 2>&1
# IP over IB
modprobe ib_ipoib 2>&1
```

At this point, after a reboot or manually adding the kernel module, your IB interfaces should show up.
```
[root@scout16.rustler]# ip link show | grep ib 
6: ib0: <BROADCAST,MULTICAST> mtu 4092 qdisc noop state DOWN qlen 256
    link/infiniband 80:00:00:48:fe:80:00:00:00:00:00:00:f4:52:14:03:00:7b:de:a1 brd 00:ff:ff:ff:ff:12:40:1b:ff:ff:00:00:00:00:00:00:ff:ff:ff:ff
7: ib1: <BROADCAST,MULTICAST> mtu 4092 qdisc noop state DOWN qlen 256
    link/infiniband 80:00:00:49:fe:80:00:00:00:00:00:00:f4:52:14:03:00:7b:de:a2 brd 00:ff:ff:ff:ff:12:40:1b:ff:ff:00:00:00:00:00:00:ff:ff:ff:ff
```

Let's find which ib interface has something plugged into it, look for "LinkUp". Notice that the "ip" command didn't know the state was up, but this utility does.
```
[root@scout15.rustler]# ibstat | tail -n 20
        Port 1:
                State: Initializing
                Physical state: LinkUp
                Rate: 56
                Base lid: 0
                LMC: 0
                SM lid: 0
                Capability mask: 0x02514868
                Port GUID: 0xf4521403007c2d51
                Link layer: InfiniBand
        Port 2:
                State: Down
                Physical state: Disabled
                Rate: 10
                Base lid: 0
                LMC: 0
                SM lid: 0
                Capability mask: 0x02514868
                Port GUID: 0xf4521403007c2d52
                Link layer: InfiniBand
```

Lets get the openib subnet manager running on the server we will be PXE booting from. If you already have a subnet manager running somewhere, you don't need to do this.
```
[root@scout16.rustler]# yum install opensm
[root@scout16.rustler]# service opensm start
[root@scout16.rustler]# chkconfig opensm on
```

If everything is working, you will see State: Active where previously it was State: Initializing
```
root@scout16.rustler]# ibstat | tail -n 20                                                                                                                                                                         
        Port 1:
                State: Active
                Physical state: LinkUp
                Rate: 56
                Base lid: 1
                LMC: 0
                SM lid: 1
                Capability mask: 0x0251486a
                Port GUID: 0xf4521403007bdea1
                Link layer: InfiniBand
        Port 2:
                State: Down
                Physical state: Polling
                Rate: 10
                Base lid: 0
                LMC: 0
                SM lid: 0
                Capability mask: 0x02514868
                Port GUID: 0xf4521403007bdea2
                Link layer: InfiniBand
```



Let's use cobbler for PXE boot
```
yum -y install cobbler httpd wget bind dhcp
```


