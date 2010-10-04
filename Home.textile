Spark is a cluster computing framework that supports iterative jobs and interactive use from an interpreter using a MapReduce-like programing model. It is written in [[Scala|http://www.scala-lang.org]], a high-level language for the JVM, and supports a clean language-integrated syntax that makes it easy to writes parallel jobs. It runs on top of the [[Mesos|http://www.github.com/mesos/mesos]] cluster manager.

*Please note that Spark is still in alpha. The current version is only intended for early testing.*

# Downloading Spark

You can obtain Spark in two ways: by downloading a tagged "release" from [[the downloads page|http://github.com/mesos/spark/downloads]], or by checking it out directly from the Git repository. For the latter, use the following Git command:

```text
git clone git@github.com:mesos/spark.git
```

# Building

Spark requires [[http://www.scala-lang.org|Scala 2.8]].
In addition, to run Spark on a cluster, you will need to install [[Mesos|http://www.github.com/mesos/mesos]], using the instructions on the
[[Mesos wiki|http://www.github.com/mesos/mesos/wiki]]. However, if you just want to run Spark on a single machine (possibly using multiple cores),
you do not need to install Mesos.

To build and run Spark, you will need to have Scala's `bin` directory in your `$PATH`,
or you will need to set the `SCALA_HOME` environment variable to point
to where you've installed Scala. Scala must be accessible through one
of these methods on Mesos slave nodes as well as on the master.

Once you have set up Scala, run `make` in the top-level Spark directory to build Spark.

*Tip:* If you are building Spark and examples repeatedly, `export USE_FSC=1`
to have the Makefile use the fsc compiler daemon instead of scalac.

# Testing the Build

Spark comes with a number of samples programs in `src/examples`.
To run one of the samples, use `./run <class> <params>` in the top-level Spark directory
(the `run` script sets up the appropriate paths and launches that program).
For example, `./run SparkLR` will run the Logistic Regression example. Each of the
sample programs prints usage help if no params are given.

Note that all of the sample programs take a `<host>` parameter that is the Mesos master
to connect to. This can be a Mesos URL, or `local` to run locally with one
thread, or `local[N]` to run locally with N threads. You should start by using `local` for testing.

Finally, Spark can be used interactively from a modified version of the Scala interpreter that you can start through
`./spark-shell`. This is a good way to learn Spark.

# Where to Go from Here

* [[Spark Programming Guide|Programming Guide]]
* [[Configuration]]
* [[Running Spark on Amazon EC2]]

# Other Resources

* [[Short introduction to Spark on Matei Zaharia's website|http://www.cs.berkeley.edu/~matei/spark]]
* [[Spark workshop paper describing the programming model|http://www.cs.berkeley.edu/~matei/papers/2010/hotcloud_spark.pdf]]