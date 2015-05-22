You can customize Phillip in detail via options `-p NAME=VALUE` and `-f NAME`.  
This page provides you the reference of available parameters and flags.

# Parameters

* `-p kb_max_distance=<FLOAT>`:  
    Sets the max-distance for compiling knowledge-base.
    
* `-p kb_thread_num=<INT>`:  
    Sets the number of parallelization threads for compiling knowledge-base.  
    The default value is 1.
    
* `-p path_out=<PATH>`:  
    Prints the solution hypotheses in XML-format to given path.
    This parameter is equal to the command option `-o <PATH>`.
    
* `-p path_lhs_out=<PATH>`:  
    Prints the latent-hypotheses-set in XML-format to given path.
    This parameter is equal to the command option `-o lhs=<PATH>`.
    
* `-p path_ilp_out=<PATH>`:  
    Prints the integer-linear-programming problem in XML-format to given path.
    This parameter is equal to the command option `-o ilp=<PATH>`.
    
* `-p path_sol_out=<PATH>`:  
    Prints the solution of the ILP problem in XML-format to given path.
    This parameter is equal to the command option `-o sol=<PATH>`.
        
* `-p max_depth=<INT>`:  
    Sets the max-depth in creation of latent-hypotheses-set.  
    You can control the size of search space via this parameter.
    
* `-p max_distance=<FLOAT>`:  
    Sets the max-distance in creation of latent-hypotheses-set.
    You can control the size of search space via this parameter.
    This parameter has the effect only on using `-c lhs=a*`.
    
* `-p default_obs_cost=<FLOAT>`:  
    Sets the default value of observation cost in Weighted Abduction.  
    This parameter has the effect only on using `-c ilp=weighted`.
    
* `-p gurobi_thread_num=<INT>`:  
    Sets the number of parallelization threads for Gurobi optimizer.  
    This parameter has the effect only on using `-c sol=gurobi`.

# Flags
* `-f activate_gurobi_log`:  
    Activate the debug log of Gurobi optimizer.  
    This parameter has the effect only on using `-c sol=gurobi`.