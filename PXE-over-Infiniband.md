What if, F12 pxe boot... turn of ipv4 dhcp, and it fails ove to the ib one?

```
For an InfiniBand port, Mellanox FlexBoot implements a network driver with IP over IB 
acting as the transport layer. IP over IB is part of the Mellanox OFED for Linux software 
package (see www.mellanox.com <http://www.mellanox.com> > Products > InfiniBand/VPI SW/Drivers ).
The binary code is exported by the device as an expansion ROM image.
For detailed information on Mellanox FlexBoot see Mellanox FlexBoot User Manual
```

Get your infiniband drivers installed. You probably want to reboot after installing these packages.
```
yum -y install libmlx4 libmthca
```

Make the driver for IP over IB load every time
```
[root@scout16.rustler]# pwd
/etc/sysconfig/modules
[root@scout16.rustler]# vim ib_ipoib.modules
[root@scout16.rustler]# chmod +x ib_ipoib.modules 
[root@scout16.rustler]# cat ib_ipoib.modules 
#!/bin/bash

modprobe ib_ipoib 2>&1
```

Let's use cobbler for PXE boot
```
yum -y install cobbler httpd wget bind dhcp
```

