This guide describes how to get Spark running on an EC2 cluster. It assumes you have already configured your EC2 cluster and you have Mesos and Spark built on your machine.

- Download Mesos using the instructions on the [[Mesos wiki|http://github.com/mesos/mesos/wiki]].
- Launch a Mesos EC2 cluster following the [[EC2 guide on the Mesos wiki|http://github.com/mesos/mesos/wiki/EC2-Scripts]]. (Essentially, this involves signing up for EC2, setting some environment variables, and running a Python script.)
- Log into your EC2 cluster's master node using `mesos-ec2 -k <keypair> -i <key-file> login cluster-name`.
- Go into the `spark` directory in `root`'s home directory. 
- Optionally edit `conf/spark-env.sh` to add extra classes to `SPARK_CLASSPATH`. If you do this, you will also need to copy your classes to the same location to all nodes. You can use the script `~/mesos-ec2/copy-dir` to do this (give it the name of a directory to copy). After you've copied the classes, make sure you also copy `conf/spark-env.sh` to all the nodes by running `~/mesos-ec2/copy-dir /root/spark/conf`.
- Run either `spark-shell` or another Spark program, setting the Mesos master to use to `1@<ec2-master-node>:5050`. You can also find this master URL in the file `~/mesos-ec2/cluster-name` in newer versions of Mesos.
- Use the Mesos web UI at `http://<ec2-master-node>:8080` to view the status of your job.

Note that the Mesos EC2 machines may not come with the latest version of Spark. Before starting, you can run `git pull` to pull in `/root/spark` to pull in the latest version of Spark, and build it using `make`. You will also need to copy it to all the other nodes in the cluster using `~/mesos-ec2/copy-dir /root/spark`.