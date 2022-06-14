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

This policy goal is to maintain the utilization percentage between the lower and upper boundaries.

- **lower_bound**: The minimum utilization level percentage of your application's cores
- **upper_bound**: The maximum utilization level percentage of your application's cores
- **step_type**: Step size unit. Can be either "cores" for amount of cores or "percentage" for percentage of cores (from 0 to 1).
- **up_step_size**: Either The amount or percentage (based on step_type) of cores you want to add on scaling up operations.
- **down_step_size**: Either The amount or percentage (based on step_type) of cores you want to remove on scaling down operations.
- **evaluation_period**: Amount of consecutives timestamps to evaluate before making a scaling decision.
- **cooldown**: Amout of timestamps to wait until the next auto scaling decision.


#### Target Tracking

This policy goal is to maintain the utilization percentage close to the target value. It focus more on  
delivering QoS (Quality of Service) than saving costs. So, it scales up when the utilization surpasses  
the threshold, but is more tolerant to utilization levels below the target.

- **target_value**: Target utilization level of your application's cores
- **scale_in_threshold**: Percentage utilization tolerance below the target value.
- **vm_cores**: Amount of cores per VM.
- **cooldown**: 
  - **up**: Amout of timestamps to wait until the next scaling up decision.
  - **down**: Amout of timestamps to wait until the next scaling down decision.
