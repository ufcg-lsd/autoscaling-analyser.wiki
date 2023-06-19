Input files are supposed to be stored in the ``/data`` directory. The file has to be in CSV format and be composed of two columns: timestamp and Cores. Every line of the Cores column is filled with floating numbers, representing the number of cores used by a given application in each timestamp. The timestamp unit is milliseconds.

| timestamp   | Cores     | InstanceType |
|:------------|:----------| ------------ |
| 1617228000  | 12.22     | t2.medium    |
| 1617228060  | 10.10     | t2.medium    |
| 1617228120  | 8.64      | t2.medium    |
| ...         | ...       | ...          | 

If your trace doesn't fit this format, you can create your function to convert it. The implementation of this function must be in the [data processing file](https://github.com/ufcg-lsd/autoscaling-analyser/blob/main/src/data_processing.R). There are some functions already implemented that might guide you. We will describe two of them here.

## Function `process_util_data`

This function is adequate when your scaling strategy is considering the **Average Utilization** to make decisions. It expects a CSV input file with the following columns: timestamp, InstanceType, and Average. Each line in this file represents an instance/VM in some infrastructure, the column Average is the average CPU utilization of the last minute at the given timestamp.

To convert the data for the expected format, this function will collect the number of vCPUs of each instance type and calculate the number of used cores: `Used = # vCPUs * Average`. For each timestamp, each instance's used cores will be summed to result in the number of used cores at the given timestamp, thus resulting in the `Cores` column described above.

## Function `process_util_data_max`

This function is equivalent to the previous one, but is adequate when your scaling strategy is considering the **Max Utilization** to make decisions.