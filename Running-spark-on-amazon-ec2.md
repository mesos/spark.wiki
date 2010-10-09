#  Running Spark on EC2 

This guide describes how to get Spark running on an EC2 cluster. It assumes you have already configured your EC2 cluster and you have Mesos and Spark built on your machine.

##  Before You Start

  - Build Mesos **with java support enabled**. You can find some instructions [[on the Mesos wiki|http://github.com/mesos/mesos/wiki]].
  - Build Spark using the instructions [[on the Spark wiki|http://github.com/mesos/spark/wiki]]
  - Set up your environment to run a Mesos EC2 cluster 

##  Run an example

- Make sure the environment variable `MESOS_HOME` is defined and points to your local copy of Mesos.
-  Bring up an EC2 cluster running Mesos. Detailed instructions are available on the [[Mesos wiki|http://github.com/mesos/mesos/wiki/EC2-Scripts]]
- Find the IP address of the master. This is printed at the end of the messages during the launch of the cluster, or available by running the command ``` mesos-ec2 -k <keypair> -i <key-file>  get-master <cluster-name>```
- You can run an example job by using the command in your Spark copy: ```./run SparkPi 1@<master_ip>```