Spark is a MapReduce-like cluster computing framework designed to support low-latency iterative jobs and interactive use from an interpreter. It is written in [[Scala|http://www.scala-lang.org]], a high-level language for the JVM, and exposes a clean language-integrated syntax that makes it easy to write parallel jobs. Spark runs on top of the [[Apache Mesos|http://incubator.apache.org/mesos/]] cluster manager.

# NOTE: THIS WIKI DOCUMENTS VERSION 0.5.x - FOR CURRENT DOCS SEE: http://spark-project.org/documentation.html

# Downloading

Get the latest Spark release from the Spark website: [[www.spark-project.org/downloads.html|http://www.spark-project.org/downloads.html]].

# Building

Spark requires [[Scala 2.9|http://www.scala-lang.org/]].
In addition, to run Spark on a cluster, you will need to install [[Mesos|http://incubator.apache.org/mesos/]], using the steps in
[[Running Spark on Mesos]]. However, if you just want to run Spark on a single machine (possibly using multiple cores),
you do not need Mesos.

To build and run Spark, you will need to have Scala's `bin` directory in your `PATH`,
or you will need to set the `SCALA_HOME` environment variable to point
to where you've installed Scala. Scala must be accessible through one
of these methods on Mesos slave nodes as well as on the master.

Spark uses [[Simple Build Tool|https://github.com/harrah/xsbt/wiki]], which is bundled with it. To compile the code, go into the top-level Spark directory and run

    sbt/sbt package

# Testing the Build

Spark comes with a number of sample programs in the `examples` directory.
To run one of the samples, use `./run <class> <params>` in the top-level Spark directory
(the `run` script sets up the appropriate paths and launches that program).
For example, `./run spark.examples.SparkPi` will run a sample program that estimates Pi. Each of the
examples prints usage help if no params are given.

Note that all of the sample programs take a `<host>` parameter that is the Mesos master
to connect to. This can be a [[Mesos master URL|http://www.github.com/mesos/mesos/wiki]], or `local` to run locally with one
thread, or `local[N]` to run locally with N threads. You should start by using `local` for testing.

Finally, Spark can be used interactively from a modified version of the Scala interpreter that you can start through
`./spark-shell`. This is a great way to learn Spark.

# A Note About Hadoop Versions

Spark uses the Hadoop core library to talk to HDFS and other Hadoop-supported
storage systems. Because the HDFS protocol has changed in different versions of
Hadoop, you must build Spark against the same version that your cluster runs.
You can change the version by setting the `HADOOP_VERSION` variable at the top
of `project/SparkBuild.scala`, then rebuilding Spark (`sbt/sbt clean package`).

# Where to Go from Here

* [[Spark Programming Guide]]: how to get started using Spark, and details on the API
* [[Running Spark on Amazon EC2]]: scripts that let you launch a cluster on EC2 in about 5 minutes
* [[Running Spark on Mesos]]: instructions on how to deploy to a private cluster
* [[Configuration]]
* [[Bagel Programming Guide]]: implementation of Google's Pregel on Spark
* [[Spark Debugger]]: experimental work on a debugger for Spark jobs
* [[Contributing to Spark]]

# Other Resources

* [[Spark Homepage|http://www.spark-project.org]]
* [AMPCamp](http://ampcamp.berkeley.edu/): All AMPCamp presentation videos are available online. Going through the videos and exercises is a great way to sharpen your Spark skills.
* [[Paper describing the programming model|http://www.cs.berkeley.edu/~matei/papers/2012/nsdi_spark.pdf]]
* [[Code Examples|http://spark-project.org/examples.html]] (more also available in the [examples subfolder](https://github.com/mesos/spark/tree/master/examples/src/main/scala/spark/examples) of the Spark codebase)
* [[Mailing List|http://groups.google.com/group/spark-users]]

# Community

To keep up with Spark development or get help, sign up for the [[spark-users mailing list|http://groups.google.com/group/spark-users]].

If you're in the San Francisco Bay Area, there's a regular [Spark meetup](http://www.meetup.com/spark-users/) every few weeks. Come by to meet the developers and other users.

If you'd like to contribute code to Spark, read [[how to contribute|Contributing to Spark]].