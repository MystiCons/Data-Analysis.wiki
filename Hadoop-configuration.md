# The purpose of this page
* A documentation of configuring our hadoop cluster
* This "guide" doesn't take a stand on whats best way to implement a hadoop cluster, this is just a documentation on how we got it to work on our systems.
	

## About the setup
* All nodes are running on ubuntu 16.04 LTS
* This hadoop cluster environment has three nodes; 1 master and 2 slaves.
```
192.168.51.179 master1julius
192.168.51.176 slave1aleksi
192.168.51.133 slave2niko
```
## Required software
* Hadoop
* SSH
* Java
## Prerequisites
### Installing java
We installed Java on Ubuntu with command 
``sudo apt-get install default-jre``.
To verify your java installation use ``java -version``

![](http://i.imgur.com/ZTxRTwo.png)
### Installing SSH
To install SSH on Ubuntu use command `apt-get install ssh`.
To view the status of ssh, use `service ssh status`

## Creating Hadoop cluster
In this implementation of Hadood cluster we used the latest stable Hadoop version Hadoop 2.7.3. Download Hadoop **[here](http://hadoop.apache.org/releases.html)**.
To make the implementation of cluster easier, we created a user called Hadoop for every node, and installed the hadoop software to the same location on computers. 

First we configured the **/ect/hosts file** on every node with the IP address of each system followed by their hostn names.

![](http://i.imgur.com/3R2gKN1.png)

We used key based ssh login so that the nodes can communicate with each other without password. On master server we used `ssh-keygen -t rsa ` to create ssh key. Then copied it to other nodes with command `ssh-copy-id -i ~/.ssh/id_rsa.pub [computer_name_here]`

To get this work we had to make a change on **/etc/ssh/sshd_config** file where we changed `permitrootlogin yes`

To configure Hadoop server we made the following configurations on Hadoop configurationg files. 
* **[core-site.xml](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/core-site.xml)**. Use the masters hostname on the propery called fs.defaultFS. 
* **[hdfs-site.xml](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/hdfs-site.xml)**. Add the correct path to the location of name- and datanode. 
* **[mapred-site.xml configurations](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/mapred-site.xml)** 
* **[hadoop-env.sh](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/hadoop-env.sh)**.  Set the JAVA_HOME and HADOOP_CONF_DIR as per your system configuration.
* **[yarn-site.xml](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/yarn-site.xml)**

### Hadoop on Slave Servers
We used secure copy to export hadoop files to slave-nodes. Go to your hadoop installation location and copy the files to first slave for example by `scp -r hadoop slave1aleksi:/opt/hadoop` command and to the second slave by `scp -r hadoop hadoop-slave2niko:/opt/hadoop`. 
### Hadoop master configurations
* create a file called **[masters](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/masters)** and add the masters hostname.
* create a file called **[slaves](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/slaves)** and add the slaves hostnames.

## Start services
* First go to your hadoop location and format the name node with the command `bin/hadoop namenode –format`
* Start all services with `./bin/start-all.sh` command. To stop services use `./bin/stop-all.sh`.
* However it is advisable to use `start-dfs.sh`, `stop-dfs.sh` and `start-yarn.sh`, `stop-yarn.sh` commands over `start-all.sh`. These commands start/stop HDFS and YARN daemons separately.

The command `jps` lists out all the hadoop daemons that are running. If everything is working correctly, one should be able to see the following daemons on master server.

![](http://i.imgur.com/XTdrOQo.png)

NodeManager and DataNode daemons should also be running on Hadoop slaves. If not, you're having a problem and should take a look at the possible causes below.



## Problems 
Yes, it's never this simple. It took us a while to get everything working properly. 
* The first problem  we faced, was that node managers weren't starting on slave nodes. It turned out the port node manager tried to use was already taken.
* When datanodes weren't starting, we removed the files in hdfs with the command `/opt/hadoop/hadoop/hadoopinfra/hdfs/datanode$ rm -r current/` and `/opt/hadoop/hadoop/hadoopinfra/hdfs/namenode$ rm -r current/`. 
* When the yarn web ui didn't show active slavenodes, we configured the following **[yarn-site.xml](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/yarn-site.xml)** file.
* When slavenodes showed up as unhealthy nodes in the the hadoop cluster web ui, we added following lines to the slaves' **yarn-site.xml**
```
<property>
  <name>yarn.nodemanager.disk-health-checker.max-disk-utilization-per-dis$
  <value>98.5</value>
</property>
```


* If you're facing permission denied errors, make sure the user has rights to the all needed directories. 
## Accessing Web user interfaces 
You can access the web ui's by entering [ip_address:port] to your browser.
HDFS web interface's port is by default 50700, so in our case the web address would be 192.168.51.179:50700.


![HDFS web ui](http://i.imgur.com/N2PnCey.png)


 Hadoop cluster web ui port is by default 8080. 

![Hadoop cluster](http://i.imgur.com/foMkOIP.png)

## Accessing HDFS
With our implementation, we could access the data from database from hdfs://master1julius:8020/(directory_here).
You can copy your files from your local computer to dfs by `hdfs./bin/hadoop fs -copyFromLocal /(local_file_path) /(dfs_directory)`


![](http://i.imgur.com/xXampq9.png)

 







