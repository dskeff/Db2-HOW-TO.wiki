Direct Link: [How to Implement a Simple Disaster Recovery Strategy for Db2 (LUW) with HADR](https://github.com/dskeff/Db2-HOW-TO/wiki/How-to-Implement-a-Simple-Disaster-Recovery-Strategy-for-Db2-(LUW)-with-HADR)

# Agenda

1. Pre-requirements
2. Architecture Overview, Case Description and Considerations
3. Configuration of HADR
4. Testing the HADR
5. Monitoring the HADR
6. Maintenance of HADR
7. References
8. About the Author


# 1. Pre-requirements

This step-by-step guide assumes that you had installed previously any version of the Db2 V11.1 If you do not have performed this step please access the link below to get your own copy of Db2.

Download DB2 Fix Packs by version for DB2 for Linux, UNIX, and Windows<br/>https://www-01.ibm.com/support/docview.wss?uid=swg27007053

NOTE: And remember, if you do not acquire a regular license for the binary it will work for just 90 days. Do not forget to apply the right license to prevent future stop issues.


# 2. Architecture Overview, Case Description and Considerations

The IBM Db2 offer many kinds of features to cover high availability (HA) and/or disaster recovery (DR) scenarios. One of the more used is Db2 and HADR. Usually, this is the first choice in terms of DR option chosen by the DBAs. I believe it is because of the simplicity of its implementation. This versatile choice can be delivered in many different kinds of scenarios. The HADR permit today to you have more than one DR Db2 Server (maximum of three). So, If you have two or more sites you can use this interesting approach to build a strength DR strategy. Here I am going to be simple and will explore just one strategy among four scenarios that can be configured between just two sites. I am going to cover other HADR options and scenarios in the future of this "HOW TO" articles.

Bellow, I am going to share four simple scenarios that can be used to implement the knowledge shared here:<br/>

![CASE 1 / THE BOTH DB2 SERVERS AT THE SAME SITE](https://github.com/dskeff/Db2-HOW-TO/blob/master/2018-09-25_180017.png)
**Figure 1** - The both Db2 servers at the same site. It is absolutely an on-premises case (CASE 1).<br/><br/>

![CASE 2 / EACH DB2 SERVER RESIDENT ON DIFFERENT SITES](https://github.com/dskeff/Db2-HOW-TO/blob/master/2018-09-26_171429.png)
**Figure 2** - Each Db2 Server resident on different sites. In this scenario, the distance between sites is a relevant factor how to decide about what type of SYNC mode is appropriated (CASE 2).<br/><br/>

![CASE 3 / EACH DB2 SERVER RESIDENT ON DIFFERENT SITES (ONE OF THEM IS ON THE CLOUD)](https://github.com/dskeff/Db2-HOW-TO/blob/master/2018-09-26_171459.png)
**Figure 3** - Each Db2 Server resident on different sites. One of them resides on-premises. The other one resides in a Cloud site. In this scenario, just like in Figure 2, the distance between sites is a relevant factor about to decide about what type of SYNC mode is appropriated. This is a typical case of Hybrid Cloud. Half of the infra-structure resides on-premises and the other part resides on Cloud (CASE 3).<br/><br/>

![CASE 4 / EACH DB2 SERVER RESIDENT ON DIFFERENT SITES (THE BOTH OF THEM IS ON THE SAME OR DIFFERENT CLOUD FLAVOR)](https://github.com/dskeff/Db2-HOW-TO/blob/master/2018-09-26_171529.png)
**Figure 4** - Each Db2 Server resident on a different site. Both sites are Cloud sites. In this scenario, just like in Figure 2, the distance between sites is a relevant factor to decide about what type of SYNC mode is appropriated. This is a typical pure Cloud scenario. All of the infrastructures resides on Cloud at the same Cloud Player or in different Cloud Players (CASE 4).<br/><br/>


# 3. Configuration of HADR


# 4. Testing the HADR


# 5. Monitoring the HADR


# 6. Maintenance of HADR


# 7. References

IBM Knowlege Center (KC)
IBM TechNotes (TN)
IBM developerWorks (dW)
IBM Redbooks (RB)

# 8. About the Author

