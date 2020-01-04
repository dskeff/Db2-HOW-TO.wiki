# Overview
The Db2 pureScale (pS) is one of the Db2's options for cover the "high availability" (HA) subject. The Db2 in this paper is used for reference the Db2 for Linux, UNIX and Windows. The Db2 pS properly delivery "continuous availability" (CA) that means that it is more than simple HA. Until now, the pS environment is designated exclusively for online transaction processing (OLTP) workloads scaling-out clusters improving the availability and scalability.

<b>ATTENTION:</b> THIS IS NOT A SIZING OR CAPACITY PLANNING SUGGESTION!!! THIS IS ONLY A HOW-TO GUIDE THAT ILLUSTRATE HOW TO USE THE IBM CLOUD CLASSIC INFRA-STRUCTURE FOR DEPLOY A DB2 PURESCALE CLUSTER. CONTACT YOUR IBM TERRITORY SALES REPRESENTATIVE FOR PERFORM YOUR CUSTOM CASE ANALYSIS AND RECOMMENDATION.

# Db2 pureScale Architecture Components by IBM
![Db2 pureScale Cluster](https://github.com/dskeff/Db2-HOW-TO/blob/master/Selection_496.png)<br/>
**Figure 1** - The Db2 pureScale cluster architecture provided by IBM in a overview presentation.<br/><br/>

# Db2 pureScale Architecture used in this HOW-TO guide
![Db2 pureScale Cluster](https://github.com/dskeff/Db2-HOW-TO/blob/master/Selection_493.png)<br/>
**Figure 2** - The Db2 pureScale cluster used in the case is composed by two servers. Each server act in the pS cluster with two roles: Member (M) and Cache Facility (CF). This draw is derivated from "<b>Figure 1</b>". This HOW-TO case was delivered using the "Classic Infrastructure" in the IBM Cloud.<br/><br/>

# IBM Cloud Infra-structure
## Infra-structure Provisioning Activities
1 - Access the IBM Cloud site on: https://cloud.ibm.com/login;<br>
2 - Perform the login if you have one using your IBM ID. Case else create one here: https://cloud.ibm.com/registration;<br>
3 - After perform the login, in the top of the main screen, choose "Catalog" in the bar on the top of the page;<br>
4 - On the left side menu choose "Compute";<br>
5 - The "Service" page will show a list of server options, choose "Virtual Server";<br>
6 - The "Virtual server instance" page will show you a list of options for configure your server. For perform this HOW-TO guide was choosed the following options (we need two of this kind of virtual server):
* <b>Type of virtual server:</b> Public
* <b>Public instance:</b> Quantity(1), Billing(Monthly), Hostname(bl1srv01),Domain(poc.ibm)
* <b>Location:</b> NA South(DAL13 - Dallas)
* <b>Profile:</b> M1.16x128(vCPU=16; RAM=128GB)
* <b>Image:</b> Red Hat 7.x Minimal (64 bit) - HVM 
* <b>Attached storage disks:</b> Disk(Boot disk), Type(SAN), Size(100 GB SAN)
* <b>Network interface:</b> Uplink port speeds(1 Gbps non rate-limited public & private network uplinks), Public egress - bandwidth(1000 GB)

7 - Repeat the "step 6" of this session and use "bl1srv02" the name of the "Hostname" on "Public instance"<br>
8 - In the main screen, choose "Catalog" in the bar on the top of the page;<br>
9 - On the left side menu choose "Storage";<br> 
10 - The "Service" page will show a list of storage options, choose "Block Storage";<br>
11 - The "Block Storage" page will show you a list of options for configure your Block Storage. For perform this HOW-TO guide was choosed the following options (we need two disks of this kind of Block Storage, one for Db2 pureScale Instance and Data; and other for the database Transaction Logs):
* <b>Location:</b> US South(DAL13 - Dallas) 
* <b>Billing Method:</b> Monthly
* <b>Size:</b> 200 GB 
* <b>Endurance (IOPS tiers):</b> 10 IOPS/GB

12 - Once the "step 11" of this session is finished, go to IBM Cloud main screen again, the left side menu choose "List of Resources";<br>
13 - On the "Resource List" page, expand the "Storage" option;<br>
14 - Choose the first storage in the list. In this storage page detail, "Volume details" session, input in the "Notes" a description of this Block Storage, preferentially associating it with its function in Db2 pureScale cluster;<br>
15 - Next, yet in this storage page detail, on the left menu, choose "Authorized hosts" and associate this Block Storage with the hosts "bl1srv01" and "bl1srv02";<br>
16 - If you arrived here without any issues you are able to start the next session. Create a sheet on your computer with informations like: user name, password, hostname, host ip address and etc. of each of the hosts provisioned for perform this HOW-TO guide. This action will facilitate the next steps without you need to return every time to the IBM Cloud web site for recovery those information.

# Db2 pureScale Installation Process

## Pre-requirements Review
1 - Using "root" credentials, open one ssh session for each host provisioned for this HOW-TO guide: bl1srv01 and bl1srv02;<br>
2 - The next steps should be executed in the servers listed in the "step 1" of this session;<br>
3 - Confirm the GNU/Linux release:<br>

```
[root@bl2srv02 ~]# cat /etc/redhat-release 
Red Hat Enterprise Linux Server release 7.6 (Maipo)
```

<br>
4 - Confirm the GNU/Linux kernel version:<br>

```
[root@bl2srv02 /tmp]# uname -a
Linux bl2srv02.bacen.poc 3.10.0-957.21.3.el7.x86_64 #1 SMP Fri Jun 14 02:54:29 EDT 2019 x86_64 x86_64 x86_64 GNU/Linux
```

<br>
5 - Install each required library by your OS as instruct in the reference: [Installation prerequisites for Db2 pureScale Feature](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/r0057441.html)<br>

```
[root@bl1srv02 /tmp]# yum install unzip -y
Loaded plugins: product-id, search-disabled-repos, subscription-manager
rhel-7-server-optional-rpms                                                                                                                                                                                            | 1.8 kB  00:00:00     
rhel-7-server-rpms                                                                                                                                                                                                     | 2.0 kB  00:00:00     
rhel-7-server-supplementary-rpms                                                                                                                                                                                       | 2.0 kB  00:00:00     
Resolving Dependencies
--> Running transaction check
---> Package unzip.x86_64 0:6.0-20.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

==============================================================================================================================================================================================================================================
 Package                                              Arch                                                  Version                                                   Repository                                                         Size
==============================================================================================================================================================================================================================================
Installing:
 unzip                                                x86_64                                                6.0-20.el7                                                rhel-7-server-rpms                                                170 k

Transaction Summary
==============================================================================================================================================================================================================================================
Install  1 Package

Total download size: 170 k
Installed size: 365 k
Downloading packages:
unzip-6.0-20.el7.x86_64.rpm                                                                                                                                                                                            | 170 kB  00:00:00     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : unzip-6.0-20.el7.x86_64                                                                                                                                                                                                    1/1 
  Verifying  : unzip-6.0-20.el7.x86_64                                                                                                                                                                                                    1/1 

Installed:
  unzip.x86_64 0:6.0-20.el7                                                                                                                                                                                                                   

Complete!
```

<br>
6 - Review each "Storage hardware requirements" and "Network prerequisites" explained on the reference: [Installation prerequisites for Db2 pureScale Feature](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/r0057441.html)<br>
7 - Adjust the Kernel parameters as explained on the reference: [Modifying kernel parameters](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/t0008238.html?pos=3);<br>
8 - In this HOW-TO guide we choose use SOCKET TCPIP as the protocol for Shared Communication Area (SCA) of our Db2 pureScale Cluster. Adjust your file /etc/hosts like described in "[Configuring a TCP/IP network - Linux](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/c0061563.html)";<br>
9 - Configure the OpenSSH like instruct in: "[Installing and setting up OpenSSH](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/t0055342.html?pos=3)";<br>
10 - Create user and groups as following: "[Creating required users for a Db2 pureScale Feature installation](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/t0055374.html?pos=2)";<br>
11 - Disable SELINUX as follow (this procedure will require a reboot for take effect during this installation process):<br>

```
[root@bl2srv02 ~]# cat /etc/sysconfig/selinux

# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=disabled
# SELINUXTYPE= can take one of three two values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected. 
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```

<br>
12 - Review if all "[Preinstallation checklist for Db2 pureScale Feature](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/r0057204.html)" and "[Checking installation prerequisites by using the db2prereqcheck command](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/c0060302.html?pos=3)" are met like:<br>

```
[root@bl2srv02 server_t]# ./db2prereqcheck -v 11.1.4.4 -p

==========================================================================

Checking prerequisites for DB2 installation with the DB2 pureScale Feature.  Version: "11.1.4.4".  Operating system: "Linux". 
   
Validating "Linux distribution " ... 
   Required minimum operating system distribution: "RHEL"; Version: "6"; Service pack: "7". 
   Actual operating system distribution Version: "7"; Service pack: "6". 
   Requirement matched. 
   
Validating "SELinux status " ... 
   SELinux is "disabled ". 
   Requirement matched. 
   
Validating "libc.so version " ... 
   glibc library is located in the following directory "/usr/lib64/libc-2.17.so". 
   Required minimum glibc library version: "2.4.0" 
   Actual glibc library version: "2.17.0" 
   Requirement matched. 
   
Validating "gcc" ... 
   Package (or file) found: "gcc" 
   Requirement matched. 
   
Validating "binutils" ... 
   Package (or file) found: "binutils" 
   Requirement matched. 
   
Validating "cpp" ... 
   Package (or file) found: "cpp" 
   Requirement matched. 
   
Validating "gcc-c++" ... 
   Package (or file) found: "gcc-c++" 
   Requirement matched. 
   
Validating "kernel-devel" ... 
   Package (or file) found: "kernel-devel" 
   Package "kernel-devel" level "3.10.0-957.21.3.el7.x86_64 " match with the system "kernel" level "3.10.0-957.21.3.el7.x86_64". 
   Requirement matched. 
   
Validating "/usr/bin/ksh" ... 
   Required minimum version for "/usr/bin/ksh": "20100621" 
   Actual version of package: "20120801" 
   Requirement matched. 
   
Validating "/usr/sbin/ntpd" ... 
   Required minimum version for "/usr/sbin/ntpd": "4.2.6p5" 
   Requirement matched. 
   
Validating "prereqSAM" ... 
prereqSAM: All prerequisites for the ITSAMP installation are met on operating system: 
Red Hat Enterprise Linux Server release 7.6 (Maipo)
   Requirement matched. 
   
Validating "free space" ... 
The directory "/tmp" has enough space on host "bl2srv02.bacen.poc". 
   Requirement matched. 
   
Validating "free space" ... 
The directory "/var" has enough space on host "bl2srv02.bacen.poc". 
   Requirement matched. 
   
Validating "free space" ... 
The directory "/usr" has enough space on host "bl2srv02.bacen.poc". 
   Requirement matched. 
   
Validating "sg3_utils" ... 
   Package (or file) found: "sg3_utils" 
   Requirement matched. 
   
Validating "sg_persist" ... 
   Package (or file) found: "/usr/bin/sg_persist" 
   Requirement matched. 
   
Validating "kernel level " ... 
   Required minimum operating system kernel level: "2.6.16". 
   Actual operating system kernel level: "3.10.0". 
   Requirement matched. 
   
Validating "C++ Library version " ... 
   Required minimum C++ library: "libstdc++.so.6" 
   Standard C++ library is located in the following directory: "/usr/lib64/libstdc++.so.6.0.19". 
   Actual C++ library: "CXXABI_1.3.1" 
   Requirement matched. 
   

Validating "32 bit version of "libstdc++.so.6" " ... 
   Found the 64 bit "/usr/lib64/libstdc++.so.6" in the following directory "/usr/lib64". 
   Found the 32 bit "/lib/libstdc++.so.6" in the following directory "/lib". 
   Requirement matched. 
   
Validating "libaio.so version " ... 
DBT3553I  The db2prereqcheck utility successfully loaded the libaio.so.1 file. 
   Requirement matched. 
   
Validating "libnuma.so version " ... 
DBT3610I  The db2prereqcheck utility successfully loaded the libnuma.so.1 file. 
   Requirement matched. 
   
Validating "/lib/libpam.so*" ... 
   Requirement matched. 
DBT3533I  The db2prereqcheck utility has confirmed that all installation prerequisites were met. 
```


## Binary Download
Access the site "[Download DB2 Fix Packs by version for DB2 for Linux, UNIX and Windows](https://www.ibm.com/support/pages/download-db2-fix-packs-version-db2-linux-unix-and-windows)" for perform the download of the Db2 binary. At the moment where this HOW-TO was executed, the last Db2 release available is V11.1.4.4a. This Db2 binary is a complete software with all features available on the release, improvements delivered in the modification pack and APARs for each bug fixed in the Fix Pack. Keep in mind that is the regular approach for each new Db2 binary available for download in this site. Other important thing is the license that comes inside of those binaries is all try out. This means that the software will work well during 30 days with all available features. After this evaluation period a definitive license should be apply on the software for maint its perfect functionality.

## Binary Installation
1 - Using "root" credentials, open one ssh session for each host provisioned for this HOW-TO guide: bl1srv01 and bl1srv02;<br>
2 - The next steps should be executed in the servers listed in the "step 1" of this session;<br>
3 - Create the path "/tmp/ibm/db2" below before upload de Db2 binary to the servers listed on the "step 1" of this session:<br>

```
[root@bl2srv02 ~]# mkdir -p /tmp/ibm/db2
```

<br>
4 - Transfer the binary "v11.1.4fp4a_linuxx64_server_t.tar.gz" to the path "/tmp/ibm/db2" on the servers listed on the "step 1" of this session;<br>
5 - Uncompress and unpack the binary "" on... as follow:<br>

```
[root@bl2srv02 db2]# tar -xvzf v11.1.4fp4a_linuxx64_server_t.tar.gz
server_t/
server_t/db2setup
server_t/db2checkCOL.tar.gz
server_t/db2_deinstall
server_t/installFixPack
server_t/ibm_im/
server_t/ibm_im/repository.config
server_t/ibm_im/groupinstc.ini
server_t/ibm_im/plugins/
server_t/ibm_im/plugins/com.ibm.help.common.doc.nl1_7.6.0.v20121115_1733.jar
(...)
server_t/db2/linuxamd64/bin/tsamp
server_t/db2/linuxamd64/bin/db2jdkp
server_t/db2/linuxamd64/bin/DB2prereqs.xml
server_t/db2/linuxamd64/bin/db2prereqcheck
server_t/db2/linuxamd64/bin/hostlookup
server_t/db2/linuxamd64/bin/db2gpinf
server_t/db2/linuxamd64/bin/locale
server_t/db2/linuxamd64/bin/db2usrinf
server_t/db2/linuxamd64/bin/db2prereqcheckoss
server_t/db2/linuxamd64/bin/disp_msg
server_t/db2/linuxamd64/bin/db2ALmanager_install
server_t/db2/linuxamd64/bin/db2rocmc
server_t/db2/linuxamd64/bin/db2langdir
server_t/db2/spec
server_t/db2/.client
server_t/db2/.consv
server_t/db2/.ese
```

<br>
6 - ;<br>

## Instance Configuration

## Post Install and Basic Tests

# References for More Information
I - [IBM Cloud](https://cloud.ibm.com/login)<br>
II - [IBM Cloud Virtual Servers](https://cloud.ibm.com/docs/vsi?topic=virtual-servers-ordering-vs-public)<br>
III - [IBM Cloud Storage - Block Storage](https://cloud.ibm.com/docs/infrastructure/BlockStorage?topic=BlockStorage-getting-started)<br>
IV - [Download DB2 Fix Packs by version for DB2 for Linux, UNIX and Windows](https://www.ibm.com/support/pages/download-db2-fix-packs-version-db2-linux-unix-and-windows)<br>
 - [Introduction to a Db2 pureScale environment](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.licensing.doc/doc/c0057442.html)<br>
 - [Installing a Db2 pureScale environment (Linux)](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/t0061541.html)<br>