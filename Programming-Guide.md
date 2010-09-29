Spark is a framework designed to support low-latency interactive and iterative MapReduce-like computations on clusters.

At a high level, every Spark application consists of a *driver program* that runs the user's ''main'' function and executes various *parallel operations* on a cluster. The main abstraction Spark provides is a *distributed dataset*, which is a collection of elements partitioned across the nodes of the cluster that can be operated on in parallel. Distributed datasets are created by starting with a file in the Hadoop file system (HDFS) or an existing collection in the driver program and possibly transforming it. Users may also ask Spark to *cache* a dataset in memory, allowing it to be reused efficiently across parallel operations. Finally, distributed datasets automatically recover from node failures.

A second abstraction in Spark is *shared variables* that can be used in parallel operations. By default, when Spark runs a function in parallel as a set of tasks on different nodes, it ships a copy of each variable used in the function to each task. Sometimes, a variable needs to be shared across tasks, or between tasks and the driver program. Spark supports two types of shared variables:

* Broadcast variables: If a large read-only object is used in multiple tasks or multiple parallel operations, it can be "broadcast" so that it does not need to be shipped separately with each task. Each node will only fetch the broadcast variable once.
* Accumulators: These are variables that are only "added" to through an associative operation inside parallel operations. They are useful for implementing counters and sums.

This guide shows each of these concepts and walk through some example programs. The guide assumes that some familiarity with Scala, especially with the syntax for closures. Note that Spark can also be run interactively through a modified Scala interpreter (`spark-shell`). The easiest way to learn it might be to follow along and try some of the examples!

# Initializing Spark

The first thing a Spark program must do is to create a `SparkContext` object, which tells Spark how to access a cluster. This requires two parameters: a Mesos master name (or a special name to run in local mode), and a name for the job (to display in the Mesos UI). You can create a SparkContext by importing `spark.SparkContext` and using `new SparkContext(master, jobName)`.

The master name can in one of three formats:

<table>
<tr><th>Master Name</th><th>Meaning</th></tr>
<tr><td> local </td><td> Run Spark locally with one worker thread (i.e. no parallelism at all). </td></tr>
<tr><td> local[K] </td><td> Run Spark locally with K worker threads (which should be set to the number of cores on your machine). </td></tr>
<tr><td> 1@HOST:PORT </td><td> Connect Spark to the given Mesos master to run on a cluster. The host parameter is the hostname of the Mesos master. The port must be whichever one the master is configured to use, which is 5050 by default. The "1@" is always required (it's a process ID internal to Mesos). </td></tr>
</table>