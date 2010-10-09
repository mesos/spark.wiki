#  Running Spark on EC2 

To run Spark on EC2, you will need to download a release of Mesos and use an included script called ''mesos-ec2'' to launch a Mesos cluster. Once logged into this cluster, you will be able to run Spark jobs on it. 

The ''mesos-ec2'' script lets you manage multiple named clusters. You can launch a new cluster (telling the script its size and giving it a name), shutdown an existing cluster, or log into a cluster. Each cluster is identified by placing its machines into EC2 security groups whose names are derived from the name of the cluster. For example, a cluster named ''johndoe-mesos'' will contain a master node in a security group called ''johndoe-mesos-master'', and a number of slave nodes in a security group called ''johndoe-mesos-slaves''. The ''mesos-ec2'' script will create these security groups for you based on the cluster name you request. You can also use them to identify machines belonging to each cluster in the [[EC2 Console|https://console.aws.amazon.com/ec2]] or [[ElasticFox|http://developer.amazonwebservices.com/connect/entry.jspa?externalID=609]].

This guide describes how to get set up to run clusters (downloading Mesos and setting up an EC2 private key), how to launch clusters, how to run jobs on them, and how to shut them down.

##  Before You Start

  - Create an Amazon EC2 key pair for yourself. This can be done by logging into your Amazon Web Services account through the [[AWS console|http://aws.amazon.com/console/]], clicking Key Pairs on the left sidebar, and creating and downloading a key. Make sure that you set the permissions for the private key file to ''600'' (i.e. only you can read and write it) so that ''ssh'' will work: ```chmod -R go-rwx ~/.ssh```
  - Download the latest copy of Mesos from Github: ''git clone http://github.com/mesos/mesos.git  ''
  - Whenever you want to use the ''mesos-ec2'' script, set the environment variables ''AWS_ACCESS_KEY_ID'' and ''AWS_SECRET_ACCESS_KEY'' to your Amazon EC2 access key ID and secret access key. These can be obtained from the [[http://aws.amazon.com/|AWS homepage]] by clicking Account > Security Credentials > Access Credentials.

##  Launching a Cluster 

  - Go into the ''mesos/ec2'' directory in the release of Mesos you downloaded.
  - Run ''./mesos-ec2 -k <keypair> -i <key-file> -s <num-slaves> launch <cluster-name>'', where :
	- ''<keypair>'' is the name of your EC2 key pair (that you gave it when you created it),
	- ''<key-file>'' is the private key file for your key pair, 
	- ''<num-slaves>'' is the number of slave nodes to launch (try 1 at first), 
	- ''<cluster-name>'' is the name to give to your cluster.
  - After everything launches, check that Mesos is up and sees all the slaves by going to the Mesos Web UI link printed at the end of the script (''%%http://<master-hostname>:8080%%'').
