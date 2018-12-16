* SQS

With standard queues, SQS will deliver each message at least once, but cannot guarantee the delivery order. Because each message may be delivered more than once, your application should be idempotent by design.

* How long can a message stay in an SQS queue - 14 days

* SQS long polling vs short polling - In almost all cases, Amazon SQS long polling is preferable to short polling and results in higher performance and reduced cost in the majority of use cases.
* CodeDeploy
* ElasticBeanstalk

Elastic Beanstalk provides platforms for programming languages (Java, PHP, Python, Ruby, Go), web containers (Tomcat, Passenger, Puma) and Docker containers, with multiple configurations of each.

Where would you expect to Elastic Beanstalk configuration files like healthcheckurl.config, environmentvariables.config etc?  The .ebextensions folder

* API gateway supported protocols
* Where to store connect strings for RDS

* What is the size of one unit of read capacity

Writing to the database every six seconds, there are 10 writes/minute/vehicle. There are sixty vehicles in the fleet, so there are 600 writes/minute overall. 600/60 seconds = 10 writes/second.

Write capacity is writes per second

* appspec.yaml
* 
* AWS recommends that you use Multipart Upload for files larger than 100MB
* A well designed Sort key allows you to retrieve groups of related items and query based on a range of values, e.g. a range of dates. In this case, Order Date is the best choice as it will allow users to search based on a range of dates

* SQS FIFO queues offer FIFO (First-In-First-Out) delivery and exactly-once processing: The order in which messages are sent and received is strictly preserved and a message is delivered once and remains available until a consumer processes and deletes it; duplicates are not introduced into the queue.

* The largest file you can transfer to S3 using a PUT operation is 5GB.

* A read capacity unit is 4KB in size.

S3 - The minimum size of an object is 0 bytes (empty or 'touched' files are permitted) and the maximum size of an object is 5TB.


* DynamoDB read/write math
Your application needs 100 strongly consistent reads on items that are 9KB in size every second. How many units of read capacity units should you provision?

9KB rounds up to 12KB. 12KB/4KB=3 strongly consistent read capacity units each. 3*100=300 strongly consistent read capacity units.

Reducing page size for queries and running scans in parallel are both recommended approaches for making DynamoDB operations more efficient. DynamoDB uses eventually consistent reads by default and filtering the results will not improve efficiency

Frequent snapshots are not recommended, as they can result in performance degradation. Additionally, these snapshots will not capture users' unsaved data that lives in the instance's memory.

X-Ray works with Lambda, EC2, API Gateway, Elastic Beanstalk and ECS

As of Oct 2018 the maximum execution duration of a Lambda function has been increased from 300 seconds to 900 seconds (15 minutes)

Using the SNS JSON message generator, you can choose the appropriate endpoint types and edit the generated code to send different text to the different endpoint types.

Rolling with Additional Batch and Immutable both involve provisioning new servers to ensure capacity is not reduced. All At Once means the application will be offline for the duration of the update. Performing a Rolling Update without an additional batch of servers means a reduction in capacity.

Systems Manager Parameter Store provides secure storage for configuration data, connection strings, passwords and secrets management. None of the other options are secure.

ElastiCache is the best option for storing session state as it is scalable, highly available and can be accessed by multiple web servers. RDS is not optimal, but could be used for storing session state. Since you need to provide 2 answers it is the only other viable answer.

You need to configure a custom metric to handle application specific events and if you want to monitor at 10 second intervals, you need to use high-resolution metrics. Detailed monitoring reports metrics at 1 minute intervals.

You can enable API caching to cache your endpoint's responses, this reduces the number of calls made to your endpoint and improves the latency of requests to your API.

HTTP 429 = too many requests