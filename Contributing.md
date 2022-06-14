This page discusses how you can extend the simulator with new features.

#### How to implement a new policy?

1. Create a new Rscript under [policies](https://github.com/ufcg-lsd/autoscaling-analyser/tree/main/src/policies) directory, like this: policy_name_policy.R
2. Create a function inside your Rscript with the same name as your file basename. This function will receive [a few arguments](https://github.com/ufcg-lsd/autoscaling-analyser/blob/d526a81e7adb17d912fc02291dd30381e75611c8/src/auto_scaling_algorithm.R#L49) you can use. This function must return the amount of new cores your policy decided to allocate.  
Here's an example:
```R
simple_scaling_policy <- function(system_utilization, policy_parameters, ...){
  new_cores <- policy_parameters$step_size

  return (new_cores)
}
```
3. Add your policy configuration under the [config file](https://github.com/ufcg-lsd/autoscaling-analyser/blob/main/config.yaml).  
All parameters are nested within your policy name parameter.  
Required parameters are:
    - src
    - func
    - min_cap
    - max_cap
4. Put your policy name on the [use](https://github.com/ufcg-lsd/autoscaling-analyser/blob/d526a81e7adb17d912fc02291dd30381e75611c8/config.yaml#L12) parameter to test it. 



