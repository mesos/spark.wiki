#  Running Spark on EC2 

To run Spark on EC2, you will need to download a release of Mesos and use an included script called `mesos-ec2` to launch a Mesos cluster. Once logged into this cluster, you will be able to run Spark jobs on it. 

The `mesos-ec2` script lets you manage multiple named clusters. You can launch a new cluster (telling the script its size and giving it a name), shutdown an existing cluster, or log into a cluster. Each cluster is identified by placing its machines into EC2 security groups whose names are derived from the name of the cluster. For example, a cluster named `johndoe-mesos` will contain a master node in a security group called `johndoe-mesos-master`, and a number of slave nodes in a security group called `johndoe-mesos-slaves`. The `mesos-ec2` script will create these security groups for you based on the cluster name you request. You can also use them to identify machines belonging to each cluster in the [[EC2 Console|https://console.aws.amazon.com/ec2]] or [[ElasticFox|http://developer.amazonwebservices.com/connect/entry.jspa?externalID=609]].

This guide describes how to get set up to run clusters (downloading Mesos and setting up an EC2 private key), how to launch clusters, how to run jobs on them, and how to shut them down.

##  Before You Start

  - Create an Amazon EC2 key pair for yourself. This can be done by logging into your Amazon Web Services account through the [[AWS console|http://aws.amazon.com/console/]], clicking Key Pairs on the left sidebar, and creating and downloading a key. Make sure that you set the permissions for the private key file to `600` (i.e. only you can read and write it) so that `ssh` will work: ```chmod -R go-rwx ~/.ssh```
  - Download the latest copy of Mesos from Github: ```git clone http://github.com/mesos/mesos.git  ```
  - Whenever you want to use the `mesos-ec2` script, set the environment variables `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` to your Amazon EC2 access key ID and secret access key. These can be obtained from the [[AWS homepage|http://aws.amazon.com/]] by clicking Account > Security Credentials > Access Credentials.

##  Launching a Cluster 

  - Go into the `mesos/ec2` directory in the release of Mesos you downloaded.
  - Run `./mesos-ec2 -k <keypair> -i <key-file> -s <num-slaves> launch <cluster-name>`, where :
	- `<keypair>` is the name of your EC2 key pair (that you gave it when you created it),
	- `<key-file>` is the private key file for your key pair, 
	- `<num-slaves>` is the number of slave nodes to launch (try 1 at first), 
	- `<cluster-name>` is the name to give to your cluster.
  - After everything launches, check that Mesos is up and sees all the slaves by going to the Mesos Web UI link printed at the end of the script (**http://<master-hostname>:8080**).


## Running Jobs 

  - Go into the `mesos/ec2` directory in the release of Mesos you downloaded.

  - Run `./mesos-ec2 -k <keypair> -i <key-file> login <cluster-name>` to SSH into the cluster, where `<keypair>` and `<key-file>` are as above. (This is just for convenience; you could also use Elasticfox or the EC2 console.)

  - Go into `mesos/frameworks/spark` to access the version of Spark built on your cluster.

  - Set Spark up to run your code, either by placing it in `src/examples` or by modifying the `Makefile` and `run` script to support an external directory, as described in the [[local setup instructions|setting up Spark locally]].
  - Copy your code (as well as Spark, if you rebuild it) to all the nodes. To do this, you can use the provided script `~/mesos-ec2/copy-dir`, which, given a directory path, RSYNCs it to all the slaves. If you've rebuilt Spark, use `copy-dir` on the `mesos/frameworks/spark` directory too.
  - Use Spark's `run` script to launch your job. To have the job run on Mesos, pass `1@$HOSTNAME:1111` as the "master" argument to `SparkContext`, where `$HOSTNAME` is the host name of your master node (you can use Bash's built-in variable called `$HOSTNAME` for this).
  - If your job needs to access large datasets, the fastest way to do that is to load them from Amazon S3 or an Amazon EBS device into an instance of the Hadoop Distributed File System (HDFS) on your nodes. The `mesos-ec2` script already sets up a HDFS instance for you. It's installed in `/root/hadoop-0.20.2`, and can be accessed using the `bin/hadoop` script in that directory. (NOTE: For now, HDFS only uses one disk per node, so it's not quite as fast as it should be; this will be fixed soon.) It is also possible to run a Spark job directly against a directory of files in S3 by passing a `%%s3://%%` URL to it, similar to how Hadoop gets run against S3.
