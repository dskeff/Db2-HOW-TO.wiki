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
* <b>Public instance:</b> Quantity(1), Billing(Monthly), Hostname(bl1srv01),Domain(ibm.poc)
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
Linux bl2srv02.ibm.poc 3.10.0-957.21.3.el7.x86_64 #1 SMP Fri Jun 14 02:54:29 EDT 2019 x86_64 x86_64 x86_64 GNU/Linux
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
6 - Review each "Storage hardware requirements" and "Network prerequisites" explained on the reference: [https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/r0057441.html](Installation prerequisites for Db2 pureScale Feature) [Installation prerequisites for Db2 pureScale Feature]<br>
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
The directory "/tmp" has enough space on host "bl2srv02.ibm.poc". 
   Requirement matched. 
   
Validating "free space" ... 
The directory "/var" has enough space on host "bl2srv02.ibm.poc". 
   Requirement matched. 
   
Validating "free space" ... 
The directory "/usr" has enough space on host "bl2srv02.ibm.poc". 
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
6 - Access the folder "/tmp/ibm/db2/server_t" and execute the binary install:<br>

```
[root@bl2srv02 server_t]# ./db2_install
Read the license agreement file in the db2/license directory.

***********************************************************
To accept those terms, enter "yes". Otherwise, enter "no" to cancel the install process. [yes/no]
yes
 
 
Default directory for installation of products - /opt/ibm/db2/V11.1

***********************************************************
Install into default directory (/opt/ibm/db2/V11.1) ? [yes/no] 
no
Enter the full path of the base installation directory:

------------------------------------------------
/opt/ibm/db2/V11.1.4.4a
 
 
Specify one of the following keywords to install DB2 products.

  SERVER 
  CONSV 
  CLIENT 
  RTCL 
 
Enter "help" to redisplay product names.

Enter "quit" to exit.

***********************************************************
SERVER
***********************************************************
Do you want to install the DB2 pureScale Feature? [yes/no] 
yes
DB2 installation is being initialized.

 Total number of tasks to be performed: 63 
Total estimated time for all tasks to be performed: 2848 second(s) 

Task #1 start
Description: Checking license agreement acceptance 
Estimated time 1 second(s) 
Task #1 end 

Task #2 start
Description: Base Client Support for installation with root privileges 
Estimated time 3 second(s) 
Task #2 end 

Task #3 start
Description: Product Messages - English 
Estimated time 14 second(s) 
Task #3 end 

Task #4 start
Description: Base client support 
Estimated time 366 second(s) 
Task #4 end 

Task #5 start
Description: Java Runtime Support 
Estimated time 210 second(s) 
Task #5 end 

Task #6 start
Description: Java Help (HTML) - English 
Estimated time 7 second(s) 
Task #6 end 

Task #7 start
Description: Base server support for installation with root privileges 
Estimated time 8 second(s) 
Task #7 end 

Task #8 start
Description: Global Secure ToolKit 
Estimated time 69 second(s) 
Task #8 end 

Task #9 start
Description: Java support 
Estimated time 13 second(s) 
Task #9 end 

Task #10 start
Description: SQL procedures 
Estimated time 3 second(s) 
Task #10 end 

Task #11 start
Description: ICU Utilities 
Estimated time 34 second(s) 
Task #11 end 

Task #12 start
Description: Java Common files 
Estimated time 18 second(s) 
Task #12 end 

Task #13 start
Description: Base server support 
Estimated time 622 second(s) 
Task #13 end 

Task #14 start
Description: Control Center Help (HTML) - English 
Estimated time 13 second(s) 
Task #14 end 

Task #15 start
Description: Relational wrappers common 
Estimated time 3 second(s) 
Task #15 end 

Task #16 start
Description: DB2 data source support 
Estimated time 6 second(s) 
Task #16 end 

Task #17 start
Description: ODBC data source support 
Estimated time 222 second(s) 
Task #17 end 

Task #18 start
Description: Teradata data source support 
Estimated time 4 second(s) 
Task #18 end 

Task #19 start
Description: Spatial Extender server support 
Estimated time 18 second(s) 
Task #19 end 

Task #20 start
Description: Scientific Data Sources 
Estimated time 5 second(s) 
Task #20 end 

Task #21 start
Description: JDBC data source support 
Estimated time 154 second(s) 
Task #21 end 

Task #22 start
Description: IBM Software Development Kit (SDK) for Java(TM) 
Estimated time 53 second(s) 
Task #22 end 

Task #23 start
Description: DB2 LDAP support 
Estimated time 4 second(s) 
Task #23 end 

Task #24 start
Description: DB2 Instance Setup wizard 
Estimated time 25 second(s) 
Task #24 end 

Task #25 start
Description: Structured file data sources 
Estimated time 5 second(s) 
Task #25 end 

Task #26 start
Description: Integrated Flash Copy Support 
Estimated time 3 second(s) 
Task #26 end 

Task #27 start
Description: General Parallel File System (GPFS) 
Estimated time 100 second(s) 
Task #27 end 

Task #28 start
Description: Oracle data source support 
Estimated time 4 second(s) 
Task #28 end 

Task #29 start
Description: Connect support 
Estimated time 3 second(s) 
Task #29 end 

Task #30 start
Description: Application data sources 
Estimated time 4 second(s) 
Task #30 end 

Task #31 start
Description: Spatial Extender client 
Estimated time 3 second(s) 
Task #31 end 

Task #32 start
Description: SQL Server data source support 
Estimated time 4 second(s) 
Task #32 end 

Task #33 start
Description: Communication support - TCP/IP 
Estimated time 3 second(s) 
Task #33 end 

Task #34 start
Description: Tivoli SA MP 
Estimated time 300 second(s) 
Task #34 end 

Task #35 start
Description: Base application development tools 
Estimated time 38 second(s) 
Task #35 end 

Task #36 start
Description: DB2 Update Service 
Estimated time 4 second(s) 
Task #36 end 

Task #37 start
Description: Parallel Extension 
Estimated time 3 second(s) 
Task #37 end 

Task #38 start
Description: EnterpriseDB code 
Estimated time 4 second(s) 
Task #38 end 

Task #39 start
Description: Replication tools 
Estimated time 60 second(s) 
Task #39 end 

Task #40 start
Description: Cluster Caching Facility 
Estimated time 67 second(s) 
Task #40 end 

Task #41 start
Description: Sample database source 
Estimated time 4 second(s) 
Task #41 end 

Task #42 start
Description: itlm 
Estimated time 3 second(s) 
Task #42 end 

Task #43 start
Description: DB2 Text Search 
Estimated time 123 second(s) 
Task #43 end 

Task #44 start
Description: Command Line Processor Plus 
Estimated time 6 second(s) 
Task #44 end 

Task #45 start
Description: Sybase data source support 
Estimated time 3 second(s) 
Task #45 end 

Task #46 start
Description: Informix data source support 
Estimated time 4 second(s) 
Task #46 end 

Task #47 start
Description: Federated Data Access Support 
Estimated time 3 second(s) 
Task #47 end 

Task #48 start
Description: IBM DB2 pureScale Feature 
Estimated time 3 second(s) 
Task #48 end 

Task #49 start
Description: First Steps 
Estimated time 3 second(s) 
Task #49 end 

Task #50 start
Description: Product Signature for DB2 Server Edition 
Estimated time 7 second(s) 
Task #50 end 

Task #51 start
Description: Guardium Installation Manager Client 
Estimated time 36 second(s) 
Task #51 end 

Task #52 start
Description: Setting DB2 library path 
Estimated time 180 second(s) 
Task #52 end 

Task #53 start
Description: Copying DB2 image 
Estimated time 600 second(s) 
Task #53 end 

Task #54 start
Description: Installing or updating DB2 HA scripts for IBM Tivoli System Automation for Multiplatforms (Tivoli SA MP) 
Estimated time 40 second(s) 
Task #54 end 

Task #55 start
Description: Installing or updating DB2 Cluster Scripts for IBM General Parallel File System (GPFS) 
Estimated time 40 second(s) 
Task #55 end 

Task #56 start
Description: Installing or updating DB2 SSH Utilities 
Estimated time 5 second(s) 
Task #56 end 

Task #57 start
Description: Compiling GPL 
Estimated time 30 second(s) 
Task #57 end 

Task #58 start
Description: Executing control tasks 
Estimated time 20 second(s) 
Task #58 end 

Task #59 start
Description: Updating global registry 
Estimated time 20 second(s) 
Task #59 end 

Task #60 start
Description: Updating the db2ls and db2greg link 
Estimated time 1 second(s) 
Task #60 end 

Task #61 start
Description: Registering DB2 licenses 
Estimated time 5 second(s) 
Task #61 end 

Task #62 start
Description: Setting default global profile registry variables 
Estimated time 1 second(s) 
Task #62 end 

Task #63 start
Description: Initializing instance list 
Estimated time 5 second(s) 
Task #63 end 

Task #64 start
Description: Registering DB2 Update Service 
Estimated time 30 second(s) 
Task #64 end 

Task #65 start
Description: Updating global profile registry 
Estimated time 3 second(s) 
Task #65 end 

The execution completed successfully.

For more information see the DB2 installation log at
"/tmp/db2_install.log.49910".
```

<br>
7 - It is important for the success of Db2 pureScale instance configuration that each binary installation happen with out errors. For grant that always review the "DB2 installation log":<br>

```
[root@bl2srv02 server_t]# cat /tmp/db2_install.log.49910

DB2 Setup log file started at:  Mon Oct 21 08:21:20 AM 2019 CDT
============================================================

Operating system information: Linux 3.10.0-957.21.3.el7.x86_64.#1 SMP Fri Jun 14 02:54:29 EDT 2019 x86_64 
                                        
Product to install:                     	DB2 Server Edition 
                                        
Previously Installed Components:        
                                        
Components to be installed:             
    Base client support                 	
    Java support                        	
    SQL procedures                      	
    Base server support                 	
    DB2 data source support             	
    ODBC data source support            	
    Teradata data source support        	
    Spatial Extender server support     	
    Scientific Data Sources             	
    JDBC data source support            	
    IBM Software Development Kit (SDK) for Java(TM) 	
    DB2 LDAP support                    	
    DB2 Instance Setup wizard           	
    Structured file data sources        	
    Integrated Flash Copy Support       	
    General Parallel File System (GPFS) 	
    Oracle data source support          	
    Connect support                     	
    Application data sources            	
    Spatial Extender client             	
    SQL Server data source support      	
    Communication support - TCP/IP      	
    Tivoli SA MP                        	
    Base application development tools  	
    DB2 Update Service                  	
    Replication tools                   	
    Sample database source              	
    DB2 Text Search                     	
    Sybase data source support          	
    Informix data source support        	
    Federated Data Access Support       	
    IBM DB2 pureScale Feature           	
    First Steps                         	
    Guardium Installation Manager Client 	
                                        
Languages:                              
                                        
Target directory:                       	/opt/ibm/db2/V11.1.4.4a
                                        
Space required:                         	4072 MB 
Install IBM Tivoli System Automation for Multiplatforms (Tivoli SA MP): 	Yes 
                                        
                                        
                                        
                                        

Checking license agreement acceptance :.......Success 
Installing: BASE_CLIENT_R

Installing: DB2_PRODUCT_MESSAGES_EN

Installing: BASE_CLIENT

Installing: JAVA_RUNTIME_SUPPORT

Installing: DB2_JAVA_HELP_EN

Installing: BASE_DB2_ENGINE_R

Installing: GSK

Installing: JAVA_SUPPORT

Installing: SQL_PROCEDURES

Installing: ICU_SUP

Installing: JAVA_COMMON_FILES

Installing: BASE_DB2_ENGINE

Installing: DB2_CONTROL_CENTER_HELP_EN

Installing: RELATIONAL_WRAPPERS_COMMON

Installing: DB2_DATA_SOURCE_SUPPORT

Installing: ODBC_DATA_SOURCE_SUPPORT

Installing: TERADATA_DATA_SOURCE_SUPPORT

Installing: SPATIAL_EXTENDER_SERVER_SUPPORT

Installing: IINR_SCIENTIFIC_WRAPPER

Installing: JDBC_DATA_SOURCE_SUPPORT

Installing: JDK

Installing: LDAP_EXPLOITATION

Installing: INSTANCE_SETUP_SUPPORT

Installing: IINR_STRUCTURED_FILES_WRAPPER

Installing: ACS

Installing: GPFS

Installing: ORACLE_DATA_SOURCE_SUPPORT

Installing: CONNECT_SUPPORT

Installing: IINR_APPLICATIONS_WRAPPER

Installing: SPATIAL_EXTENDER_CLIENT_SUPPORT

Installing: SQL_SERVER_DATA_SOURCE_SUPPORT

Installing: COMMUNICATION_SUPPORT_TCPIP

Installing: TSAMP

Installing: APPLICATION_DEVELOPMENT_TOOLS

Installing: DB2_UPDATE_SERVICE

Installing: DATABASE_PARTITIONING_SUPPORT

Installing: EDB

Installing: REPL_CLIENT

Installing: CF

Installing: DB2_SAMPLE_DATABASE

Installing: ITLM

Installing: TEXT_SEARCH

Installing: CLPPLUS

Installing: SYBASE_DATA_SOURCE_SUPPORT

Installing: INFORMIX_DATA_SOURCE_SUPPORT

Installing: FED_DATA_SOURCE_SUPPORT

Installing: PURESCALE

Installing: FIRST_STEPS

Installing: ESE_PRODUCT_SIGNATURE

Installing: GUARDIUM_INST_MNGR_CLIENT

Installing DB2 file sets :.......Success 
DBI1514I  The DB2 High Availability (HA) scripts for the IBM Tivoli
      System Automation for Multiplatforms (SA MP) were successfully
      installed.

Explanation: 

You need DB2 HA scripts to use SA MP with the DB2 HA feature.

These DB2 HA scripts are located at /usr/sbin/rsct/sapolicies/db2. The
database product installer detects whether these DB2 HA scripts need to
be installed or updated.

User response: 

No action is required.


Installing or updating DB2 HA scripts for IBM Tivoli System Automation for Multiplatforms (Tivoli SA MP) :.......Success 
Installing or updating DB2 Cluster Scripts for IBM General Parallel File System (GPFS) :.......Success 
Installing or updating DB2 SSH Utilities :.......Success 
Compiling GPL :.......Success 
Executing control tasks :.......Success 
Updating global registry :.......Success 
Updating the db2ls and db2greg link :.......Success 
Registering DB2 licenses :.......Success 
Setting default global profile registry variables :.......Success 
Initializing instance list :.......Success 
Registering DB2 Update Service :.......Success 
Updating global profile registry :.......Success 

Post-installation instructions 
-------------------------------

Required steps: 
Set up a DB2 instance to work with DB2. 

Optional steps: 
Refer to "What's new" https://www-01.ibm.com/support/knowledgecenter/SSEPGG_11.1.0/com.ibm.db2.luw.wn.doc/doc/r0051514.html in the DB2 Information Center to learn about the new functions for DB2 V11.1. 

Open First Steps by running "db2fs" using a valid user ID such as the DB2 instance owner's ID. You will need to have DISPLAY set and a supported web browser in the path of this user ID. 

Ensure that you have the correct license entitlements for DB2 products and features installed on this machine. Each DB2 product or feature comes with a license certificate file (also referred to as a license key) that is distributed on an Activation CD, which also includes instructions for applying the license file. If you purchased a base DB2 product, as well as, separately priced features, you might need to install more than one license certificate. The Activation CD for your product or feature can be downloaded from Passport Advantage if it is not part of the physical media pack you received from IBM. For more information about licensing, search the Information Center (https://www-01.ibm.com/support/knowledgecenter/SSEPGG_11.1.0/com.ibm.db2.luw.kc.doc/welcome.html) using terms such as "license compliance", "licensing" or "db2licm". 

To use your DB2 database product, you must have a valid license. For information about obtaining and applying DB2 license files, see http://www-01.ibm.com/support/knowledgecenter/SSEPGG_11.1.0/com.ibm.db2.luw.qb.server.doc/doc/c0061199.html. 


DB2 Setup log file finished at:  Mon Oct 21 08:25:07 AM 2019 CDT
============================================================
```


## Instance Configuration
1 - Using the "root" credentials, open one ssh session for each host provisioned for this HOW-TO guide: bl1srv01 and bl1srv02;<br>
2 - The next steps should be executed in one of the servers listed in the "step 1" of this session;<br>
3 - I choose execute on server "bl1srv01":<br>

```
cd /opt/ibm/db2/V11.1.4.4a/instance/
export CT_MANAGEMENT_SCOPE=2
preprpnode bl1srv01 bl1srv02
./db2icrt -m bl1srv01 -mnet bl1srv01-1 -cf bl1srv01 -cfnet bl1srv01-1 -instance_shared_dev /dev/sdj -tbdev /dev/sde -u db2ps1 db2ps1
./db2iupdt -add -cf bl1srv02 -cfnet bl1srv02-1 db2ps1
db2stop CF 129
./db2iupdt -add -m bl1srv02 -mnet bl1srv02-1 -mid 1 db2ps1
db2start CF 129 
db2start member 1
./db2cluster -create -filesystem db2data -disk /dev/sdf -mount /db2fs1/db2data
./db2cluster -create -filesystem db2logs -disk /dev/sdh -mount /db2fs1/db2logs
```


## Post Install and Basic Tests
1 - Using the "instance owner" credentials, open one ssh session for each host provisioned for this HOW-TO guide: bl1srv01 and bl1srv02;<br>
2 - The next steps should be executed in the servers listed in the "step 1" of this session;<br>
3 - Review the state of the Db2 pureScale cluster instance:<br>

```
[db2ps1@bl1srv01 ~]$ db2instance -list
ID	  TYPE	           STATE		HOME_HOST		CURRENT_HOST		ALERT	PARTITION_NUMBER	LOGICAL_PORT	NETNAME
--	  ----	           -----		---------		------------		-----	----------------	------------	-------
0	MEMBER	         STARTED		 bl1srv01		    bl1srv01		   NO	               0	           0	bl1srv01-1
1	MEMBER	         STARTED		 bl1srv02		    bl1srv02		   NO	               0	           0	bl1srv02-1
128	CF	         PRIMARY		 bl1srv01		    bl1srv01		   NO	               -	           0	bl1srv01-1
129	CF	            PEER		 bl1srv02		    bl1srv02		   NO	               -	           0	bl1srv02-1

HOSTNAME		   STATE		INSTANCE_STOPPED	ALERT
--------		   -----		----------------	-----
bl1srv02		  ACTIVE		              NO	   NO
bl1srv01		  ACTIVE		              NO	   NO
```

<br>
4 - Review the state of the resources of the Db2 pureScale cluster:<br>

```
[root@bl1srv01 ~]# lssam
Online IBM.ResourceGroup:ca_db2ps1_0-rg Control=MemberInProblemState Nominal=Online
        '- Online IBM.Application:ca_db2ps1_0-rs Control=MemberInProblemState
                |- Failed offline IBM.Application:ca_db2ps1_0-rs:bl1srv01
                '- Online IBM.Application:ca_db2ps1_0-rs:bl1srv02
Online IBM.ResourceGroup:db2_db2ps1_0-rg Control=MemberInProblemState Nominal=Online
        '- Online IBM.Application:db2_db2ps1_0-rs Control=MemberInProblemState
                |- Failed offline IBM.Application:db2_db2ps1_0-rs:bl1srv01
                '- Online IBM.Application:db2_db2ps1_0-rs:bl1srv02
Online IBM.ResourceGroup:db2_db2ps1_1-rg Control=MemberInProblemState Nominal=Online
        '- Online IBM.Application:db2_db2ps1_1-rs Control=MemberInProblemState
                |- Failed offline IBM.Application:db2_db2ps1_1-rs:bl1srv01
                '- Online IBM.Application:db2_db2ps1_1-rs:bl1srv02
Online IBM.ResourceGroup:db2mnt-db2fs1_db2data-rg Nominal=Online
        '- Online IBM.Application:db2mnt-db2fs1_db2data-rs
                |- Pending online IBM.Application:db2mnt-db2fs1_db2data-rs:bl1srv01
                '- Online IBM.Application:db2mnt-db2fs1_db2data-rs:bl1srv02
Online IBM.ResourceGroup:db2mnt-db2sd_20191022114551-rg Nominal=Online
        '- Online IBM.Application:db2mnt-db2sd_20191022114551-rs
                |- Pending online IBM.Application:db2mnt-db2sd_20191022114551-rs:bl1srv01
                '- Online IBM.Application:db2mnt-db2sd_20191022114551-rs:bl1srv02
Offline IBM.ResourceGroup:idle_db2ps1_997_bl1srv01-rg Binding=Sacrificed Nominal=Online
        '- Offline IBM.Application:idle_db2ps1_997_bl1srv01-rs
                '- Offline IBM.Application:idle_db2ps1_997_bl1srv01-rs:bl1srv01
Online IBM.ResourceGroup:idle_db2ps1_997_bl1srv02-rg Nominal=Online
        '- Online IBM.Application:idle_db2ps1_997_bl1srv02-rs
                '- Online IBM.Application:idle_db2ps1_997_bl1srv02-rs:bl1srv02
Offline IBM.ResourceGroup:idle_db2ps1_998_bl1srv01-rg Binding=Sacrificed Nominal=Online
        '- Offline IBM.Application:idle_db2ps1_998_bl1srv01-rs
                '- Offline IBM.Application:idle_db2ps1_998_bl1srv01-rs:bl1srv01
Online IBM.ResourceGroup:idle_db2ps1_998_bl1srv02-rg Nominal=Online
        '- Online IBM.Application:idle_db2ps1_998_bl1srv02-rs
                '- Online IBM.Application:idle_db2ps1_998_bl1srv02-rs:bl1srv02
Offline IBM.ResourceGroup:idle_db2ps1_999_bl1srv01-rg Binding=Sacrificed Nominal=Online
        '- Offline IBM.Application:idle_db2ps1_999_bl1srv01-rs
                '- Offline IBM.Application:idle_db2ps1_999_bl1srv01-rs:bl1srv01
Online IBM.ResourceGroup:idle_db2ps1_999_bl1srv02-rg Nominal=Online
        '- Online IBM.Application:idle_db2ps1_999_bl1srv02-rs
                '- Online IBM.Application:idle_db2ps1_999_bl1srv02-rs:bl1srv02
Online IBM.ResourceGroup:primary_db2ps1_900-rg Nominal=Online
        '- Online IBM.Application:primary_db2ps1_900-rs
                |- Offline IBM.Application:primary_db2ps1_900-rs:bl1srv01
                '- Online IBM.Application:primary_db2ps1_900-rs:bl1srv02
Online IBM.Equivalency:ca_db2ps1_0-rg_group-equ
        |- Online IBM.PeerNode:bl1srv01:bl1srv01
        '- Online IBM.PeerNode:bl1srv02:bl1srv02
Online IBM.Equivalency:cacontrol_db2ps1_equ
        |- Offline IBM.Application:cacontrol_db2ps1_128_bl1srv01:bl1srv01
        '- Online IBM.Application:cacontrol_db2ps1_129_bl1srv02:bl1srv02
Online IBM.Equivalency:db2_db2ps1_0-rg_group-equ
        |- Online IBM.PeerNode:bl1srv01:bl1srv01
        '- Online IBM.PeerNode:bl1srv02:bl1srv02
Online IBM.Equivalency:db2_db2ps1_1-rg_group-equ
        |- Online IBM.PeerNode:bl1srv01:bl1srv01
        '- Online IBM.PeerNode:bl1srv02:bl1srv02
Online IBM.Equivalency:db2_public_network_db2ps1_0
        |- Online IBM.NetworkInterface:eth1:bl1srv01
        '- Online IBM.NetworkInterface:eth1:bl1srv02
Online IBM.Equivalency:db2mnt-db2fs1_db2data-rg_group-equ
        |- Online IBM.PeerNode:bl1srv01:bl1srv01
        '- Online IBM.PeerNode:bl1srv02:bl1srv02
Online IBM.Equivalency:db2mnt-db2sd_20191022114551-rg_group-equ
        |- Online IBM.PeerNode:bl1srv01:bl1srv01
        '- Online IBM.PeerNode:bl1srv02:bl1srv02
Online IBM.Equivalency:idle_db2ps1_997_bl1srv01-rg_group-equ
        '- Online IBM.PeerNode:bl1srv01:bl1srv01
Online IBM.Equivalency:idle_db2ps1_997_bl1srv02-rg_group-equ
        '- Online IBM.PeerNode:bl1srv02:bl1srv02
Online IBM.Equivalency:idle_db2ps1_998_bl1srv01-rg_group-equ
        '- Online IBM.PeerNode:bl1srv01:bl1srv01
Online IBM.Equivalency:idle_db2ps1_998_bl1srv02-rg_group-equ
        '- Online IBM.PeerNode:bl1srv02:bl1srv02
Online IBM.Equivalency:idle_db2ps1_999_bl1srv01-rg_group-equ
        '- Online IBM.PeerNode:bl1srv01:bl1srv01
Online IBM.Equivalency:idle_db2ps1_999_bl1srv02-rg_group-equ
        '- Online IBM.PeerNode:bl1srv02:bl1srv02
Online IBM.Equivalency:instancehost_db2ps1-equ
        |- Offline IBM.Application:instancehost_db2ps1_bl1srv01:bl1srv01
        '- Online IBM.Application:instancehost_db2ps1_bl1srv02:bl1srv02
Online IBM.Equivalency:primary_db2ps1_900-rg_group-equ
        |- Online IBM.PeerNode:bl1srv01:bl1srv01
        '- Online IBM.PeerNode:bl1srv02:bl1srv02
```

<br>
5 - Create, Activate, Connect and Query sample data from the database SAMPLE:<br>

```
[db2ps1@bl1srv01 ~]$ db2sampl -sql && db2 activate db sample && db2 connect to sample && db2 "select * from DB2PS1.ACT"

  Creating database "SAMPLE"...
  Connecting to database "SAMPLE"...
  Creating tables and data in schema "DB2PS1"...

  'db2sampl' processing complete.

DB20000I  The ACTIVATE DATABASE command completed successfully.

   Database Connection Information

 Database server        = DB2/LINUXX8664 11.1.4.4
 SQL authorization ID   = DB2PS1
 Local database alias   = SAMPLE


ACTNO  ACTKWD ACTDESC             
------ ------ --------------------
    10 MANAGE MANAGE/ADVISE       
    20 ECOST  ESTIMATE COST       
    30 DEFINE DEFINE SPECS        
    40 LEADPR LEAD PROGRAM/DESIGN 
    50 SPECS  WRITE SPECS         
    60 LOGIC  DESCRIBE LOGIC      
    70 CODE   CODE PROGRAMS       
    80 TEST   TEST PROGRAMS       
    90 ADMQS  ADM QUERY SYSTEM    
   100 TEACH  TEACH CLASSES       
   110 COURSE DEVELOP COURSES     
   120 STAFF  PERS AND STAFFING   
   130 OPERAT OPER COMPUTER SYS   
   140 MAINT  MAINT SOFTWARE SYS  
   150 ADMSYS ADM OPERATING SYS   
   160 ADMDB  ADM DATA BASES      
   170 ADMDC  ADM DATA COMM       
   180 DOC    DOCUMENT            

  18 record(s) selected.
```

6 - If you arrive here you are able to complete this HOW-TO guide.<br>

# References for More Information
I - [IBM Cloud](https://cloud.ibm.com/login)<br>
II - [IBM Cloud Virtual Servers](https://cloud.ibm.com/docs/vsi?topic=virtual-servers-ordering-vs-public)<br>
III - [IBM Cloud Storage - Block Storage](https://cloud.ibm.com/docs/infrastructure/BlockStorage?topic=BlockStorage-getting-started)<br>
IV - [Download DB2 Fix Packs by version for DB2 for Linux, UNIX and Windows](https://www.ibm.com/support/pages/download-db2-fix-packs-version-db2-linux-unix-and-windows)<br>
V - [Introduction to a Db2 pureScale environment](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.licensing.doc/doc/c0057442.html)<br>
VI - [Installing a Db2 pureScale environment (Linux)](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/t0061541.html)<br>
VII - [Installation prerequisites for Db2 pureScale Feature](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/r0057441.html)<br>
VIII - [Modifying kernel parameters](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/t0008238.html?pos=3)<br>
IX - [Configuring a TCP/IP network - Linux](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/c0061563.html)<br>
X - [Installing and setting up OpenSSH](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/t0055342.html?pos=3)<br>
XI - [Creating required users for a Db2 pureScale Feature installation](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/t0055374.html?pos=2)<br> 
