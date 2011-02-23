Spark is a MapReduce-like cluster computing framework designed to support low-latency iterative jobs and interactive use from an interpreter. It is written in [[Scala|http://www.scala-lang.org]], a high-level language for the JVM, and exposes a clean language-integrated syntax that makes it easy to write parallel jobs. Spark runs on top of the [[Mesos|http://www.github.com/mesos/mesos]] cluster manager.

***Please note that Spark is still in alpha. The current version is only intended for early testing.***

# Downloading

You can obtain Spark in two ways: by downloading a tagged "release" from the [[downloads page|http://github.com/mesos/spark/downloads]], or by checking it out from the Git repository using `git clone git://github.com/mesos/spark.git`.

# Building

Spark requires [[Scala 2.8|http://www.scala-lang.org]].
In addition, to run Spark on a cluster, you will need to install [[Mesos|http://www.github.com/mesos/mesos]], using the instructions on the
[[Mesos wiki|http://www.github.com/mesos/mesos/wiki]]. However, if you just want to run Spark on a single machine (possibly using multiple cores),
you do not need Mesos.

To build and run Spark, you will need to have Scala's `bin` directory in your `PATH`,
or you will need to set the `SCALA_HOME` environment variable to point
to where you've installed Scala. Scala must be accessible through one
of these methods on Mesos slave nodes as well as on the master.

Once you have set up Scala, run `sbt/sbt compile` in the top-level Spark directory to build Spark. (Spark uses [[Simple Build Tool|http://code.google.com/p/simple-build-tool/]], which is bundled with it.)

# Testing the Build

Spark comes with a number of samples programs in the `examples` directory.
To run one of the samples, use `./run <class> <params>` in the top-level Spark directory
(the `run` script sets up the appropriate paths and launches that program).
For example, `./run spark.examples.SparkPi` will run a sample program that estimates Pi. Each of the
examples prints usage help if no params are given.

Note that all of the sample programs take a `<host>` parameter that is the Mesos master
to connect to. This can be a [[Mesos master URL|http://www.github.com/mesos/mesos/wiki]], or `local` to run locally with one
thread, or `local[N]` to run locally with N threads. You should start by using `local` for testing.

Finally, Spark can be used interactively from a modified version of the Scala interpreter that you can start through
`./spark-shell`. This is a great way to learn Spark.

# Where to Go from Here

* [[Spark Programming Guide]]
* [[Configuration]]
* [[Running Spark on Amazon EC2]]

# Other Resources

* [[Short introduction to Spark on Matei Zaharia's website|http://www.cs.berkeley.edu/~matei/spark]]
* [[Spark workshop paper describing the programming model|http://www.cs.berkeley.edu/~matei/papers/2010/hotcloud_spark.pdf]]

# Mailing List

To keep up with Spark development or get help, sign up for the [[spark-users mailing list|https://lists.eecs.berkeley.edu/sympa/subscribe/spark-users]] at Berkeley.
