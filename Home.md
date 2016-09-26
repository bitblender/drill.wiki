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


## **Test your Drill setup**

* Start the sqlline cli by running /opt/mapr/drill/drill-1.8.0/bin/drill-conf

[mapr@qa-node11 ~]$ opt/apache-drill-1.9.0-SNAPSHOT/bin/drill-conf

apache drill 1.9.0-SNAPSHOT 

"a little sql for your nosql"

0: jdbc:drill:> 

### Test if your drillbits are running :

0: jdbc:drill:> _SELECT * FROM sys.drillbits;_

...

...

4 rows selected (2.206 seconds)

### Run a query that reads the _employee_ JSON file that comes with the installation :

0: jdbc:drill:> _SELECT * FROM cp.`employee.json` LIMIT 3;_

...

...

3 rows selected (1.483 seconds)

### Run a query against a file on the MapR FS :

To run this test first download a parquet file from [here](https://github.com/bitblender/parquet-samples). Then add the file to the MapR FS

* _hadoop fs -mkdir /tmp_
* _hadoop fs -put tmp.gz.parquet /tmp_
* _hadoop fs -ls /_

Then query it by running

* _SELECT * FROM dfs.tmp LIMIT 3;_
