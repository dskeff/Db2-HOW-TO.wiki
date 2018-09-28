Direct Link: [How to Implement a Simple Disaster Recovery Strategy for Db2 (LUW) with HADR](https://github.com/dskeff/Db2-HOW-TO/wiki/How-to-Implement-a-Simple-Disaster-Recovery-Strategy-for-Db2-(LUW)-with-HADR)

# Agenda

1. Pre-requirements
2. Architecture Cases Review
3. Scenario Description
4. Configuration of HADR
5. Testing the HADR
6. Monitoring the HADR
7. Maintenance of HADR
8. References
9. About the Author

# 1. Pre-requirements

This step-by-step guide assumes that you had installed previously any version of the Db2 V11.1 If you do not have performed this step please access the link below to get your own copy of Db2.

Download DB2 Fix Packs by version for DB2 for Linux, UNIX, and Windows<br/>https://www-01.ibm.com/support/docview.wss?uid=swg27007053

NOTE: And remember, if you do not acquire a regular license for the binary it will work for just 90 days. Do not forget to apply the right license to prevent future stop issues.

# 2. Architecture Cases Review

You can use Db2 and HADR in many different kinds of scenarios. Usually, this is the first option in terms of disaster recovery (DR) option chosen by the DBAs. Starting from HADR, there are many options that can be used to make this strategy strength and robust. I am going to cover this option in future "HOW TO" articles.

Bellow, I am going to share four simple scenarios that can be used to implement the knowledge shared here:

![CASE 1 / THE BOTH DB2 SERVERS AT THE SAME SITE](https://github.com/dskeff/Db2-HOW-TO/blob/master/2018-09-25_180017.png)
Figure 1 - The both Db2 servers at the same site. It is absolutely an on-premises case.

![CASE 2 / EACH DB2 SERVER RESIDENT ON DIFFERENT SITES](https://github.com/dskeff/Db2-HOW-TO/blob/master/2018-09-26_171429.png)
Figure 2 - Each Db2 Server resident on different sites. In this scenario, the distance between sites is a relevant factor how to decide about what type of SYNC mode is appropriated. 

![CASE 3 / EACH DB2 SERVER RESIDENT ON DIFFERENT SITES (ONE OF THEM IS ON THE CLOUD)](https://github.com/dskeff/Db2-HOW-TO/blob/master/2018-09-26_171459.png)
Figure 3 - Each Db2 Server resident on different sites. One of them resides on-premises. The other one resides in a Cloud site. In this scenario, just like in CASE 2, the distance between sites is a relevant factor about to decide about what type of SYNC mode is appropriated. This is a typical case of Hybrid Cloud. Half of the infra-structure resides on-premises and the other part resides on Cloud.

![CASE 4 / EACH DB2 SERVER RESIDENT ON DIFFERENT SITES (THE BOTH OF THEM IS ON THE SAME OR DIFFERENT CLOUD FLAVOR)](https://github.com/dskeff/Db2-HOW-TO/blob/master/2018-09-26_171529.png)
Figure 4 - Each Db2 Server resident on different sites. One of them resides on-premises. The other one resides in a Cloud site. In this scenario, just like in CASE 2, the distance between sites is a relevant factor about to decide about what type of SYNC mode is appropriated. This is a typical case of Hybrid Cloud. Half of the infra-structure resides on-premises and the other part resides on Cloud.

# 3. Scenario Description

# 4. Configuration of HADR

# 5. Testing the HADR

# 6. Monitoring the HADR

# 7. Maintenance of HADR

# 8. References

# 9. About the Author