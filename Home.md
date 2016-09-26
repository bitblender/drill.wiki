# **Distributed-Drill installation guide**

This page explains how to setup Drill on a dev cluster which does not have any MapR component installed.

## **Installing MapR components (FS, DB etc)**

* Download the MapR installer from https://www.mapr.com/products/hadoop-download and run the setup script. 

* Open the URL provided by the setup script in a browser. Signup for a MapR account at _www.mapr.com/user_ . Select MAPR 5.2, Community version with a Free License. Select the _Custom Install_ option and don't select any component (not even Drill).

## **clush**

* Subsequent instructions will be using _clustershell (clush)_ to perform installation on the nodes in the cluster. Install clush if it is missing then edit the /etc/clustershell/groups file to include an alias for all the machines in your cluster, using the format shown below as an example:
all: 10.10.100.[11-14]

* You also need to setup ssh keys, on all the cluster nodes, for whatever(root or mapr) user you will run clush as. 

## **Installing Drill**

* In /etc/yum.repos.d/mapr_ecosystem.repo change _"baseurl = http://package.qa.lab/releases/ecosystem-5.x/redhat"_ to _"baseurl = http://package.mapr.com/releases/ecosystem-5.x/redat"_

* sudo clush -g all yum install -y mapr-drill.noarch

* clush -g all /opt/mapr/server/configure.sh -R

* sudo clush -g all service mapr-warden restart

* /opt/mapr/drill/drill-1.8.0/bin/drill-conf

## **Test your Drill setup**

0: jdbc:drill:> SELECT * FROM sys.drillbits;
+-------------------+------------+---------------+------------+----------+
|     hostname      | user_port  | control_port  | data_port  | current  |
+-------------------+------------+---------------+------------+----------+
| qa-node11.qa.lab  | 31010      | 31011         | 31012      | false    |
| qa-node13.qa.lab  | 31010      | 31011         | 31012      | false    |
| qa-node12.qa.lab  | 31010      | 31011         | 31012      | false    |
| qa-node14.qa.lab  | 31010      | 31011         | 31012      | true     |
+-------------------+------------+---------------+------------+----------+
4 rows selected (2.206 seconds)

0: jdbc:drill:> select * from cp.`employee.json` limit 3;
+--------------+------------------+-------------+------------+--------------+---------------------+---------
...
...
3 rows selected (1.483 seconds)

 