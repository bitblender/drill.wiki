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

0: jdbc:drill:> select * from cp.`employee.json` limit 3
. . . . . . . > ;
+--------------+------------------+-------------+------------+--------------+---------------------+-----------+----------------+-------------+------------------------+----------+----------------+------------------+-----------------+---------+--------------------+
| employee_id  |    full_name     | first_name  | last_name  | position_id  |   position_title    | store_id  | department_id  | birth_date  |       hire_date        |  salary  | supervisor_id  | education_level  | marital_status  | gender  |  management_role   |
+--------------+------------------+-------------+------------+--------------+---------------------+-----------+----------------+-------------+------------------------+----------+----------------+------------------+-----------------+---------+--------------------+
| 1            | Sheri Nowmer     | Sheri       | Nowmer     | 1            | President           | 0         | 1              | 1961-08-26  | 1994-12-01 00:00:00.0  | 80000.0  | 0              | Graduate Degree  | S               | F       | Senior Management  |
| 2            | Derrick Whelply  | Derrick     | Whelply    | 2            | VP Country Manager  | 0         | 1              | 1915-07-03  | 1994-12-01 00:00:00.0  | 40000.0  | 1              | Graduate Degree  | M               | M       | Senior Management  |
| 4            | Michael Spence   | Michael     | Spence     | 2            | VP Country Manager  | 0         | 1              | 1969-06-20  | 1998-01-01 00:00:00.0  | 40000.0  | 1              | Graduate Degree  | S               | M       | Senior Management  |
+--------------+------------------+-------------+------------+--------------+---------------------+-----------+----------------+-------------+------------------------+----------+----------------+------------------+-----------------+---------+--------------------+
3 rows selected (1.483 seconds)

 