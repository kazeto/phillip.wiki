System requirement
----
Phillip works under Linux, Mac OS X, or Windows.  
Before installing Phillip, the following softwares / libraries should be installed.

- C++ compiler supporting C++11
- Python 2.7
- ILP solver ([Gurobi Optimizer ver.5.X](http://www.gurobi.com/) or [LPSolve 5.5.X](http://lpsolve.sourceforge.net/5.5/))


Installation
----
### Linux, Max OS X
1. Get a clone of Phillip from Github
    - If you have installed git, execute the command `$ git clone https://github.com/kazeto/phillip.git`.
2. Move to the directory where Phillip is installed.
3. Execute the command `$ python tools/configure.py`. It creates a makefile on the current directory.
4. Configure environment variables.
    - If you use LPSolve, add the path of the header directory of LP-Solve to `CPLUS_INCLUDE_PATH`.
    - If you use Gurobi Optimizer;
        - Add the path of directory of Gurobi Optimizer to `GUROBI_HOME`.
        - Add `$GUROBI_HOME/include` to `CPLUS_INCLUDE_PATH`.
        - Add `$GUROBI_HOME/lib` to `LIBRARY_PATH` and `LD_LIBRARY_PATH`.
5. Execute the command `$ make`. Then Phillip is compiled as `./bin/phil`.
6. (Optional) Execute the command `$ make test` for a test run.

### Windows
Under construction...

