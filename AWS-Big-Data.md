## Kinesis


+ **Firehose** is a streaming service in real-time, in other words, we can have our Kinesis Data Stream connected to our Firehose and from it a connection to other services. It can use a lambda function, all the data are going to be transformed according to our necessities. Moreover,  it can resolve S3, redshift, ElasticSearch, and Splunk.

The next is an example of an architecture that uses Firehose
<img src="https://docs.aws.amazon.com/es_es/firehose/latest/dev/images/fh-flow-s3.png" />

So... we are going to have the data, using firehose we will have the feed for other services.

*We can use its function at the Kinesis service and in the option Kinesis Firehose delivery streams*

+ **Elastic Search** a cluster