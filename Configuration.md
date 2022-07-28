### Parameters Description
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
- **scheduling**: cron configuration if the application has it. If it does, the parameters are:
  - **task**: each cron configuration is a different task, and you should add a new one with a number representing the respective order, ex.: task1, task2.
    - **cronExpression**: the cron schedule expression as settled in the application policies.
    - **scaleTargetCapacity**: the target capacity settled in the application policies.
    - **scaleMinCapacity**: the minimum capacity settled in the application policies.
    - **scaleMaxCapacity**: the maximum capacity settled in the application policies.
    - **scaleUpStepSize**: the step size settled in the application policies when scaling up.
    - **scaleDownStepSize**: the step size settled in the application policies when scaling down.
- **policies**
  - **use**: Policy name you want to use for the simulation.
    
Each policy has different parameters on the config file, which is discussed
under the [policies](https://github.com/ufcg-lsd/autoscaling-analyser/wiki/Policies) page.
