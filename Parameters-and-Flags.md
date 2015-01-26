You can customize Phillip in detail via options `-p NAME=VALUE` and `-f NAME`.  
This page provides you the reference of available parameters and flags.

# Parameters
* `-p kb_thread_num=<INT>`:  
    Set the number of parallelization threads for compiling knowledge-base.  
    The default value is 1.
* `-p max_depth=<INT>`:  
    Set the max-depth in creation of latent-hypotheses-set.  
    You can control the size of search space via this parameter.
* `-p max_distance=<FLOAT>`:  
    Set the max-distance in creation of latent-hypotheses-set.
    You can control the size of search space via this parameter.
* `-p gurobi_thread_num=<INT>`:  
    Set the number of parallelization threads for Gurobi optimizer.  
    This parameter has the effect only on using `-c sol=gurobi`.

# Flags
Under construction...