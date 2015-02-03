# Common options

This article supports Phillip version of `phil.2.51`.  
`<PHILLIP>` in this article means the directory where Philip is installed.

* `-m MODE` :  
    Set the execution mode.  
    You must choose one among following modes:

    * `-m inference` :  
        A mode to perform inference.

    * `-m compile_kb` :  
        A mode to compile knowledge-base.

* `-h` :  
    Print a simple help.

* `-l PATH` :  
    Load a config file.  
    A config file includes command options in each of lines.
    `-l PATH` options can be used also in a config file.  
    You can see some examples in the directory `<PHILLIP>/conf/`

* `-p NAME=VALUE` :  
    Set a parameter.  
    To know available parameters, see [Parameters and Flags](https://github.com/kazeto/phillip/wiki/Parameters-and-Flags).

* `-f NAME` :  
    Set a flag.  
    To know available flags, see [Parameters and Flags](https://github.com/kazeto/phillip/wiki/Parameters-and-Flags).

* `-t INT` : 
    Set the number of threads for parallelization.  

* `-v INT` :  
    Set verbosity.  
    The value of verbosity must be from 0 to 5.

# Options for compiling knowledge-base

* `-k PATH` :  
    Set the prefix of path of compiled knowledge-base.

* `-d NAME`
    Set the distance-provider for pre-estimation of reachability.
    You can currently use one of the following.

    * `-d basic` :  
        The most basic distance-provider, which defines distance of each axiom as fixed number 1.0.
        Moreover, adding an option formatted in `:d<FLOAT>` to an implication axiom, you can define its distance as the floating point number.  
        For example, the distance of the following axiom is defined as 3.0.
        ```lisp
            (B (name foo) (=> (^ (p x) (q y)) (r x) :d3.0))
        ```

    * `-d cost` :  
        The distance-provider which define distance of each axiom as its cost in cost-based abduction.  
        In cost-based abduction, the optional parameter of an implication axiom is considered as the cost of the axiom.  
        For example, the cost of the following axiom is defined as 10.0.
        ```lisp
            (B (name foo) (=> (^ (p x) (q y)) (r x) :10.0))
        ```


# Options for inference mode

* `-c TYPE=NAME` :  
    Set a component into Phillip.  
    Phillip needs following 3 type components to perform inference.

    * ` -c lhs=NAME` :  
        Components for making latent hypotheses sets.

        * `-c lhs=depth` :  
            A component for generation based on Henry-like procedure.

        * `-c lhs=a*` :  
            A component for generation based on A* search.

    * `-c ilp=NAME` :  
        Components for conversion latent hypotheses sets into ILP problems.

        * `-c ilp=weighted` :  
            A Component for conversion based on Weighted Abduction.

        * `-c ilp=costed` :  
            A Component for conversion based on Cost-based Abduction.

    * `-c sol=NAME` :  
        Components for optimizing ILP problems.

        * `-c sol=gurobi` :  
            A component to optimize ILP problems with Gurobi optimizer 5.6.

        * `-c sol=lpsolve` :  
            A component to optimize ILP problems with LP-Solve.5.5.

* `-k PATH` :  
    Set the prefix of path of compiled knowledge-base.

* `-T INT` :  
    Set timeout of inference.