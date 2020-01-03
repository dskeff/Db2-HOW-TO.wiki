# Overview
The Db2 pureScale (pS) is one of the Db2's options for cover the "high availability" (HA) subject. The Db2 in this paper is used for reference the Db2 for Linux, UNIX and Windows. The Db2 pS properly delivery "continuous availability" (CA) that means that it is more than simple HA. Until now, the pS environment is designated exclusively for online transaction processing (OLTP) workloads scaling-out clusters improving the availability and scalability.

# Db2 pureScale Architecture Components by IBM
![Db2 pureScale Cluster](https://github.com/dskeff/Db2-HOW-TO/blob/master/Selection_496.png)
**Figure 1** - The Db2 pureScale cluster architecture provided by IBM in a overview presentation.<br/><br/>

# Db2 pureScale Architecture used in this HOW-TO guide
![Db2 pureScale Cluster](https://github.com/dskeff/Db2-HOW-TO/blob/master/Selection_493.png)
**Figure 2** - The Db2 pureScale cluster used in the case is composed by two servers. Each server act in the pS cluster with two roles: Member (M) and Cache Facility (CF). This draw is derivated from "<b>Figure 1</b>". This HOW-TO case was delivered using the "Classic Infrastructure" in the IBM Cloud.<br/><br/>

# IBM Cloud Infra-structure

# Install Process
## Pre-requirements review
## Binary Installation
## Instance Configuration
## Post instalattion and configuration tests

# References
I - [Introduction to a Db2 pureScale environment](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.licensing.doc/doc/c0057442.html)<br>
II - [Installing a Db2 pureScale environment (Linux)](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.qb.server.doc/doc/t0061541.html)<br>