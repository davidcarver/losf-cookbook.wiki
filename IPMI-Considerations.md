This section is very Dell-centric currently, using the proprietary Dell DRAC card to configure many aspects of the BIOS and IPMI LoM card. 

To enable remote management of all aspects of a node, the BIOS must use the serial port as a physical serial terminal. Once the bootloader starts the OS, the OS then must know to use the serial port as a serial console. This allows the remote access card to serve the serial port as an IPMI remote terminal. This involves both configuring the BIOS and passing the OS kernel the correct flags to use the serial terminal. 

First, install the packages that allow configuration of the Dell DRAC. This is a generous list that may include some unnecessary packages.
```
ipmitool-1.8.11-16.el6.x86_64.rpm              
libsmbios-2.2.27-4.12.1.el6.x86_64.rpm         
libsmbios-devel-2.2.27-4.12.1.el6.x86_64.rpm   
libxslt-1.1.26-2.el6_3.1.x86_64.rpm            
raidcfg-4.4.0-4.156.2.el6.x86_64.rpm           
smbios-utils-bin-2.2.27-4.12.1.el6.x86_64.rpm  
srvadmin-argtable2-7.4.0-4.2.1.el6.x86_64.rpm  
srvadmin-base-7.4.0-4.2.1.el6.x86_64.rpm       
srvadmin-cm-7.4.0-4.1.115.el6.x86_64.rpm       
srvadmin-deng-7.4.0-4.14.1.el6.x86_64.rpm      
srvadmin-deng-snmp-7.4.0-4.14.1.el6.x86_64.rpm 
srvadmin-hapi-7.4.0-4.28.2.el6.x86_64.rpm      
srvadmin-idrac-7.4.0-4.12.6.el6.x86_64.rpm     
srvadmin-idrac7-7.4.0-4.36.6.el6.x86_64.rpm
srvadmin-idracadm-7.4.0-4.12.6.el6.x86_64.rpm   
srvadmin-idracadm7-7.4.0-4.36.6.el6.x86_64.rpm  
srvadmin-idrac-ivmcli-7.4.0-4.5.3.el6.x86_64.rpm
srvadmin-idrac-snmp-7.4.0-4.12.6.el6.x86_64.rpm 
srvadmin-idrac-vmcli-7.4.0-4.10.1.el6.x86_64.rpm
srvadmin-isvc-7.4.0-4.42.2.el6.x86_64.rpm       
srvadmin-isvc-snmp-7.4.0-4.42.2.el6.x86_64.rpm  
srvadmin-jre-7.4.0-4.98.1.el6.x86_64.rpm        
srvadmin-nvme-7.4.0-4.178.1.el6.x86_64.rpm      
srvadmin-omacore-7.4.0-4.97.1.el6.x86_64.rpm    
srvadmin-omacs-7.4.0-4.97.1.el6.x86_64.rpm      
srvadmin-omcommon-7.4.0-4.97.1.el6.x86_64.rpm   
srvadmin-omilcore-7.4.0-4.100.1.el6.x86_64.rpm  
srvadmin-ominst-7.4.0-4.97.1.el6.x86_64.rpm     
srvadmin-oslog-7.4.0-4.100.1.el6.x86_64.rpm          
srvadmin-rac4-7.4.0-4.1.158.el6.x86_64.rpm           
srvadmin-rac4-populator-7.4.0-4.1.158.el6.x86_64.rpm 
srvadmin-rac5-7.4.0-4.1.157.el6.x86_64.rpm           
srvadmin-racadm4-7.4.0-4.1.158.el6.x86_64.rpm        
srvadmin-racadm5-7.4.0-4.1.158.el6.x86_64.rpm        
srvadmin-rac-components-7.4.0-4.12.6.el6.x86_64.rpm  
srvadmin-racdrsc-7.4.0-4.12.6.el6.x86_64.rpm         
srvadmin-racsvc-7.4.0-4.1.158.el6.x86_64.rpm         
srvadmin-realssd-7.4.0-4.178.1.el6.x86_64.rpm        
srvadmin-rnasoap-7.4.0-4.152.1.el6.x86_64.rpm        
srvadmin-server-cli-7.4.0-4.1.1.el6.x86_64.rpm       
srvadmin-server-snmp-7.4.0-4.1.1.el6.x86_64.rpm
srvadmin-smcommon-7.4.0-4.152.2.el6.x86_64.rpm
srvadmin-smweb-7.4.0-4.152.2.el6.x86_64.rpm
srvadmin-storage-7.4.0-4.152.2.el6.x86_64.rpm
srvadmin-storage-cli-7.4.0-4.152.2.el6.x86_64.rpm
srvadmin-storageservices-7.4.0-4.1.1.el6.x86_64.rpm
srvadmin-storageservices-cli-7.4.0-4.1.1.el6.x86_64.rpm
srvadmin-storageservices-snmp-7.4.0-4.1.1.el6.x86_64.rpm
srvadmin-storage-snmp-7.4.0-4.152.2.el6.x86_64.rpm
srvadmin-storelib-7.4.0-4.177.1.el6.x86_64.rpm
srvadmin-storelib-sysfs-7.4.0-4.1.1.el6.x86_64.rpm
srvadmin-sysfsutils-7.4.0-4.1.1.el6.x86_64.rpm
srvadmin-xmlsup-7.4.0-4.24.1.el6.x86_64.rpm
syscfg-4.4.0-4.50.1.el6.x86_64.rpm
```

Here are some admittedly ambiguous commands to configure the BIOS, DRAC, and IPMI settings. More fine-grained documentation of this will be done eventually. Also note that it includes a small script to set the LoM card's IP address's final octet to the same final octet of its compute IP address, just on a different subnet.
```
# Get ready to do bios stuff
/opt/dell/srvadmin/sbin/srvadmin-services.sh start

# Disable HT
/opt/dell/srvadmin/bin/omconfig chassis biossetup attribute=LogicalProc setting=Disabled

# Setup the DRAC for ipmi etc
/opt/dell/srvadmin/sbin/srvadmin-services.sh start

/opt/dell/srvadmin/bin/omconfig chassis biossetup attribute=SerialComm setting=OnConRedirCom1
/opt/dell/srvadmin/bin/omconfig chassis biossetup attribute=SerialPortAddress setting=Serial1Com1Serial2Com2
/opt/dell/srvadmin/bin/omconfig chassis biossetup attribute=ExtSerialConnector setting=Serial1
/opt/dell/srvadmin/bin/omconfig chassis biossetup attribute=FailSafeBaud setting=115200
/opt/dell/srvadmin/bin/omconfig chassis biossetup attribute=ConTermType setting=Ansi
/opt/dell/srvadmin/bin/omconfig chassis biossetup attribute=RedirAfterBoot setting=Enabled

opt/dell/srvadmin/sbin/racadm config -g cfgIpmiLan -o cfgIpmiLanEnable 1
/opt/dell/srvadmin/sbin/racadm config -g cfgIpmiLan -o cfgIpmiLanPrivilegeLimit 4
/opt/dell/srvadmin/sbin/racadm config -g cfgIpmiSol -o cfgIpmiSolEnable 1
/opt/dell/srvadmin/sbin/racadm config -g cfgIpmiSol -o cfgIpmiSolMinPrivilege 4
/opt/dell/srvadmin/sbin/racadm config -g cfgIpmiSol -o cfgIpmiSolBaudRate 115200
/usr/bin/ipmitool lan set 1 vlan id 1337
/usr/bin/ipmitool lan set 1 ipaddr 192.168.100.\$(ifconfig em1 | grep "inet addr:" | cut -d ":" -f 2 | cut -d " " -f 1 | cut -d "." -f 4)
/usr/bin/ipmitool lan set 1 netmask 255.255.255.0
/usr/bin/ipmitool lan set 1 defgw ipaddr 192.168.100.1
/usr/bin/ipmitool lan set 1 access on
/usr/bin/ipmitool lan set 1 snmp clustercom
/usr/bin/ipmitool user set password 2 passwordhere
/opt/dell/srvadmin/sbin/srvadmin-services.sh stop
```