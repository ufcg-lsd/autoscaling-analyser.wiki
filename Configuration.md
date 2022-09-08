You can do all the necessary configurations for a simulation by editing the config.yaml file available in the root directory, or by creating a copy of it and passing its path as an argument during the execution. Below, we describe each parameter present in the file.

## Parameters Description
- **input_file**: The path of the input file. You can find more details about the Input [here](https://github.com/ufcg-lsd/autoscaling-analyser/wiki/Input).
- **output_file**: The path of the output file. You can find more details about the Output [here](https://github.com/ufcg-lsd/autoscaling-analyser/wiki/Output).
- **metrics**: True if you want to calculate metrics and False otherwise. The metrics implemented in the simulator are described [here](https://github.com/ufcg-lsd/autoscaling-analyser/wiki/Metrics).
- **metrics_output_file**: The path to a file were the metrics should be written if calculated.
- **initial allocated cores**: The amount of cores initially allocated for your application. If not specified, the simulator will consider the number of cores in the first line of the input file as this variable.
- **process_data_func**: If your input file format doesn’t match the expected input format, you can specify a function to convert your data into the desired format. The implementation of this function should go in the src/data_processing.R file. You should pass the name of this function here.
- **application_start_time**: Time needed for the application to be ready to receive requests. This must be specified as a closed interval. For each scale-up action, an integer number in the interval will be chosen uniformly and used as the start_time.
  - **min**: Minimum application start time.
  - **max**: Maximum application start time.
- **scheduling**: If your application has cron actions, you can specify them here by creating a nested field, as described below.
  - **task**: Each cron action is a different task. You can add as many task fields as needed and differentiate them by using names, for example, *task1* and *task2*.
    - **cronExpression**: The cron schedule expression, as settled in the application policies.
    - **scaleTargetCapacity**: The target capacity that will be set when the action executes.
    - **scaleMinCapacity**: The minimum capacity that will be set when the action executes.
    - **scaleMaxCapacity**: The maximum capacity that will be set when the action executes.
    - **scaleUpStepSize**: The up step-size that will be set when the action executes.
    - **scaleDownStepSize**: The down step-size that will be set when the action executes.
- **policies**: Each policy has different configuration parameters, which are discussed under the [Policies](https://github.com/ufcg-lsd/autoscaling-analyser/wiki/Policies) page.
  - **use**: Policy name you want to use for the simulation.
