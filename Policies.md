Policies decide how much resource will be (de)allocated at a given timestamp.  
There are two policies implemented on the simulator: 
[simple scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html)
and [target tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html).  
Both of them were developed based on the AWS documentation.  

They share the following config parameters:

- **src**: Policy source code filepath.
- **func**: Policy function name inside policy file.
- **min_cap**: Minimum allocated cores allowed.
- **max_cap**: Maximum allocated cores allowed.

#### Simple Scailng

- **lower_bound**: The minimum utilization level percentage of your application's cores
- **upper_bound**: The maximum utilization level percentage of your application's cores
- **step_type**: Step size unit. Can be either "cores" or "percentage"
- **Step size**: The amount of cores you want to add or remove on each auto scaling operation.
- ****:
- ****:
- ****:


#### Target Tracking

- ****:
- ****:
- ****:
- ****:
- ****:

