The configuration file has the following parameters:

```
---
input_file: "data/input_data.csv"
output_file: "output/ouput_data.csv"
metrics_output_file: "output/output_metrics.csv"
metrics: True
initial_allocated_cores: 16
process_data_func: 'process_data'
application_start_time:
  min: 3
  max: 6
policies:
  use: "dummy_policy"
  dummy_policy:
    ...
```

- **input_file**: input file path.
- **output_file**: Output file path.
- **metrics_output_file**: Metrics Output file path.
- **metrics**: True if you want to calculate metrics and False otherwise.
- **Initial allocated cores**: the amount of cores initially available for your
application.
- **process_data_func**: Function inside data_processing.R to convert your
input file into a readable format for the simulator.
- **application_start_time**: duration until the VM has loaded the application and
is ready to go.
  - **min**: Minimum amount of timestamps for the application start time.
  - **max**: Maximum amount of timestamps for the application start time.
- **policies**
  - **use**: Policy name you want to use for the simulation.
    
Each policy has different parameters on the config file, which is discussed
under the [policies](https://github.com/ufcg-lsd/autoscaling-analyser/wiki/Policies) section.
