An experiment for this post https://databricks.com/blog/2017/05/31/transactional-writes-cloud-storage.html:
What is transactionality DBIO commit for spark:

I did couple testing scenarios to validate the DBIO

Testing example (spark version 2.2.0):

### scenario 1
`spark.range(10000).repartition(7).map { i =>`
  `if (i == 9999) { Thread.sleep(20000); throw new RuntimeException("oops!") }`
  `else i`
`}.write.mode("append").parquet("/test/edwin")`

Before the exception being triggered, do hadoop fs -ls /test/edwin/*/*
`drwxr-xr-x   - xx hdfs          0 2018-02-07 09:50 /test/edwin/_temporary/0/_temporary`
`drwxr-xr-x   - xx hdfs          0 2018-02-07 09:50 /test/edwin/_temporary/0/task_20180207095011_0001_m_000000`
`drwxr-xr-x   - xx hdfs          0 2018-02-07 09:50 /test/edwin/_temporary/0/task_20180207095011_0001_m_000002`
`drwxr-xr-x   - xx hdfs          0 2018-02-07 09:50 /test/edwin/_temporary/0/task_20180207095011_0001_m_000003`
`drwxr-xr-x   - xx hdfs          0 2018-02-07 09:50 /test/edwin/_temporary/0/task_20180207095011_0001_m_000004`
`drwxr-xr-x   - xx hdfs          0 2018-02-07 09:50 /test/edwin/_temporary/0/task_20180207095011_0001_m_000006`
`drwxr-xr-x   - xx hdfs          0 2018-02-07 09:50 /test/edwin/_temporary/0/task_20180207095012_0001_m_000001`

As you can see, the above temporary file (partition 1-6) had been saved under the temporary directory, after the 7th partition which will be triggered after 20 seconds, an exception will be thrown and the behavior for spark is that Spark will delete the temporary.

### scenario 2
Same code above, but do yarn application -kill on the job prior then the exception was being thrown.
The result is that the pre-generated partitions will be removed (Yarn application kill can be considered as gracefully shutdown the sparkcontext)

