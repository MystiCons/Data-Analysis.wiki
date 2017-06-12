# The purpose of this page
* A documentation for configuring a hadoop cluster
* This "guide" doesn't take a stand on whats best way to implement a hadoop cluster, this only a documentation on how we got it to work on our systems.
	

## About the setup
* This hadoop cluster environment has three nodes; 1 master and 2 slaves.
* All nodes are running on ubuntu 16.04 LTS
## Required software
* Hadoop
* SSH
* Java
## Prerequisites
### Installing java
To install Java on Ubuntu use the command 
``sudo apt-get install default-jre``.
To verify your java installation use ``java -version``

![](http://i.imgur.com/ZTxRTwo.png)
### Installing SSH
To install SSH on Ubuntu use command `apt-get install ssh`.
To view the status of ssh, use `service ssh status`

## Creating Hadoop cluster
In this implementation of Hadood cluster we used the latest Hadoop version Hadoop 2.7.3.
To make the implementation of cluster easier, we created a user called Hadoop for every node, and installed the hadoop software to the same location on computers. 

First we configured the **/ect/hosts file** on every node with the IP address of each system followed by their hostn names.

![](http://i.imgur.com/3R2gKN1.png)

We used key based ssh login so that the nodes can communicate with each other without password. On master server we used `ssh-keygen -t rsa ` to create ssh key. Then copied it to other nodes with command `ssh-copy-id -i ~/.ssh/id_rsa.pub [computer_name_here]`

To get this work we had to make a change on **/etc/ssh/sshd.config** file and `permitrootlogin yes`

To configure Hadoop server we made the following configurations on Hadoop configurationg files. 
* **[core-site.xml](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/core-site.xml)**. Use the masters hostname on the propery called fs.defaultFS. 
* **[hdfs-site.xml](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/hdfs-site.xml)**. Add the correct path to the location of name- and datanode. 
* **[mapred-site.xml configurations](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/mapred-site.xml)** 
* **[hadoop-env.sh](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/hadoop-env.sh)**.  Set the JAVA_HOME and HADOOP_CONF_DIR as per your system configuration.

### Hadoop on Slave Servers
We used secury copy to export hadoop files to slave-nodes. Go to your hadoop installation location and copy the files to first slave by `scp -r hadoop slave1aleksi:/opt/hadoop` command and to the second slave by `scp -r hadoop hadoop-slave2niko:/opt/hadoop`.
### Hadoop master configurations
* create a file called **[masters](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/masters)** and add the masters hostname.
* create a file called **[slaves](https://github.com/MystiCons/Data-Analysis/blob/master/hadoop/slaves)** and add the slaves hostnames.




