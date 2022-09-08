Policies determine how many resources will be added or removed at a given timestamp. There are two policies implemented on the simulator: 
[AWS Simple Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html) and [AWS Target Tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html). Both of them were developed based on the AWS documentation. The policy used by the simulator must be settled by the parameter `use` in the configuration file.

After specifying which policy you will use, you need to configure the policy parameters. We will describe them here.

Every policy specified must have the following config parameters:

- **src**: Path to the file that holds the function's source code.
- **func**: The name of the function that implements the policy inside the source file.
- **min_cap**: Minimum allocated cores allowed.
- **max_cap**: Maximum allocated cores allowed.
- **cooldown**: Minimum number of seconds between two scaling actions. It may be different for up and down, in this case you must specify the following nested parameters.
  - **up**: Cooldown for scale-up.
  - **down**: Cooldown for scale-down.

## Simple Scailng

This policy aims to maintain the utilization percentage between the lower and upper boundaries.

- **lower_bound**: The minimum utilization level percentage allowed in the interval [0, 100].
- **upper_bound**: The maximum utilization level percentage allowed in the interval [0, 100].
- **step_type**: The step size unit. It can be either "cores" or "percentage". If "cores", the step size must be specified in a number of cores. If "percentage", it must be specified as a percentage that will be applied over the current number of cores (from 0 to 1).
- **up_step_size**: The amount or percentage (based on step_type) of cores you want to add on scaling up operations.
- **down_step_size**: The amount or percentage (based on step_type) of cores you want to remove on scaling down operations.
- **evaluation_period**: Number of consecutive periods that must be considered when evaluating a breach in the thresholds.

## Target Tracking

This policy aims to maintain the utilization percentage close to the target value. It focuses more on delivering QoS (Quality of Service) than on saving costs. So, it scales up when the utilization surpasses the threshold but is more tolerant to utilization levels below the target.

- **target_value**: Target utilization that must be kept over time.
- **scale_in_threshold**: Tolerance of scale down. For example, if the target is 50% and the tolerance is 10%, a scale-down action will only occur when the utilization goes below 45% (50% - 10% * 50%). The accepted interval is from 0 to 1.
- **vm_cores**: Number of vCPUs of an instance.
