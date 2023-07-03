Input files are supposed to be stored in the ``/data`` directory. 

The file has to be in CSV format and be composed of three columns: timestamp, Average and InstanceType.

- timestamp: Timestamp in unix format. Usually per minute
- InstanceType: AWS instance flavor type (e.g. t2.small, t2.medium, t2.large). The simulator will calculate the allocated cores in the application based on the amount of VCPUs this instance has
- Average: Average number of VCPUs utilized at this timestamp by the application

| timestamp   | Average   | InstanceType |
|:------------|:----------| ------------ |
| 1617228000  | 1.22      | t2.small     |
| 1617228060  | 3.10      | t2.medium    |
| 1617228120  | 5.64      | t2.large     |
| ...         | ...       | ...          | 

One way to calculate the average is using this formula:

average = sum ( VM cores * CPU utilization % )

or alternatively:

average = Number of VMs on cluster * Number of VCPUs per Vm * Average cluster's CPU utilization

Note that this approach only works on a cluster where all VMs have the same instance type.

If your trace doesn't fit this format, you can create your function to convert it. The implementation of this function must be in the [data processing file](https://github.com/ufcg-lsd/autoscaling-analyser/blob/main/src/data_processing.R). There are some functions already implemented that might guide you. We will describe two of them here.

## Function `process_average_cores`

This function is adequate when your scaling strategy is considering the **average cores utilization** to make decisions.
This function calculates the number of allocated cores by collecting the number of vCPUs of each instance type and
calculates the demanded cores by multiplying the amount of VCPUs by the average utilization.

## Function `process_maximum_cores`

This function is adequate when your scaling strategy is considering the **max cores utilization** to make decisions.

This function calculates the number of allocated cores by collecting the number of vCPUs of each instance type and
calculates the demanded cores by multiplying the amount of VCPUs by the maximum utilization.