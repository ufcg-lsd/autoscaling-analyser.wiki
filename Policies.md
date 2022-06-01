Policies decide how much resource will be (de)allocated at a given timestamp.  
There are two policies implemented on the simulator: 
[simple scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html)
and [target tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html).  
Both of them were developed based on the AWS documentation.
Both policies share the following config parameters:



#### Simple Scailng

- **Lower bound**: The minimum utilization level percentage of your application's cores
- **Upper bound**: The maximum utilization level percentage of your application's cores
- **Step size**: The amount of cores you want to add or remove on each auto scaling operation.

#### Target Tracking

