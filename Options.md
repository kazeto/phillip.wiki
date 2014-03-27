# Common options

* `-m MODE`

    Set the execution mode. You can use following modes.

    * `-m inference`

        Perform inference.

    * `-m compile_kb`

        Compile knowledge-base.

* `-l PATH`

    Load a config file.
    A config file includes command options in each of lines.

* `-p NAME=VALUE`

    Set a parameter.
    To know available parameters, see this page.

* -f [name] : Set a flag.
* -v [int] : Set verbosity.

# Options for inference mode
* -c [type]=[name] : Set a component into Phillip. Phillip needs following 3 type components.
    * lhs : Components for making latent hypotheses sets.
    * ilp : Components for conversion latent hypotheses sets into ILP problems.
    * sol : Components for solving ILP problems.
* -k [path] : Set a filename of knowledge-base.
* -T [int] : Set timeout.