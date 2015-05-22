# User-defined Components

ILP-based abduction consists of following 3 steps:

1. Creating a latent hypotheses set (LHS) from observation.
2. Convert a LHS into an ILP problem.
3. Optimize an ILP problem.

In Phillip, these steps are implemented as `phil::lhs_enumerator_t`, `phil::ilp_converter_t` and `phil::ilp_solver_t`. Then you can customize Phillip by implementing a super-class of these class.

For instance, if you want to use your score function, implement it as a super class of `phil::ilp_converter_t`. If you want to use other ILP solver, implement it as a super class of `phil::ilp_solver_t`.

These classes are defined in `src/interface.h`. Moreover, the built-in super-classes of these are defined in `src/lhs/lhs_enumerator.h`, `src/ilp/ilp_converter.h` and `src/sol/ilp_solver.h`.



## LHS-enumerator

LHS-enumerator is a component to create a LHS from observation.

To define your LHS-enumerator, define a super class of `phil::lhs_enumerator` and implement following methods of it:

1. `pg::proof_graph_t* phil::lhs_enumerator_t::execute() const`
    Generates latent hypotheses set from an input and returns it.
    Here, you can access to an input via `this->phillip()->get_input()`.
    
2. `bool phil::phillip_component_interface_t::is_available(std::list<std::string> *disp) const`
    Returns whether this component is available.
    Please define the condition which must be satisfied to use this component here.
    
3. `std::string phil::phillip_component_interface_t::repr() const`
    Returns the name of this component.
    The name is used in `components` statement in XML output.

4. `lhs_enumerator_t* phil::lhs_enumerator_t::dupulicate(phillip_main_t *ptr) const`
    Generates a copy of this instance and returns it.

5. `bool phil::phillip_component_interface_t::do_keep_validity_on_timeout() const`
    Returns whether the validity of the solution is kept when execution of this component has timed out.


## ILP-converter

ILP-converter is a component to convert a latent hypotheses set into an ILP problem.

To define your ILP-converter, define a super class of `phil::ilp_converter` and implement following methods of it:

1. `ilp::ilp_problem_t* phil::ilp_converter_t::execute() const`
    Generates an ILP problem from a latent hypotheses set and returns it.
    Here, you can access to a latent hypotheses set via `this->phillip()->get_latent_hypothses_set()`.

2. `bool phil::phillip_component_interface_t::is_available(std::list<std::string> *disp) const`
    Please refer above.

3. `std::string phil::phillip_component_interface_t::repr() const`
    Please refer above.

4. `ilp_converter_t* phil::ilp_converter_t::dupulicate(phillip_main_t *ptr) const`
    Generates a copy of this instance and returns it.
    
We give an example in `examples/my_ilp/main.cpp`.


## ILP-solver

ILP-solver is a component to optimize an ILP problem.

To define your ILP-solver, define a super class of `phil::ilp_solver` and implement following methods of it:

1. `void phil::ilp_converter_t::execute(std::vector<ilp::ilp_solution_t>*) const`
    Computes the solutions of given ILP problem and pushes them to the vector of the argument.
    Here, you can access to a ILP problem via `this->phillip()->get_ilp_problem()`.

2. `bool phil::phillip_component_interface_t::is_available(std::list<std::string> *disp) const`
    Please refer above.

3. `std::string phil::phillip_component_interface_t::repr() const`
    Please refer above.

4. `ilp_solver_t* phil::ilp_solver_t::dupulicate(phillip_main_t *ptr) const`
    Generates a copy of this instance and returns it.
