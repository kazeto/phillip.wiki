# User-defined Components

ILP-based abduction consists of following 3 steps:

1. Creating a latent hypotheses set (LHS) from observation.
2. Convert a LHS into an ILP problem.
3. Optimize an ILP problem.

In Phillip, these steps are implemented as `phil::lhs_enumerator_t`, `phil::ilp_converter_t` and `phil::ilp_solver_t`. Then you can customize Phillip by implementing a super-class of these class.

For instance, if you want to use your score function, implement it as a super-class of `phil::ilp_converter_t`. If you want to use other ILP solver, implement it as a super class of `phil::ilp_solver_t`.

These classes are defined in `src/interface.h`. Moreover, the built-in super-classes of these are defined in `src/lhs/lhs_enumerator.h`, `src/ilp/ilp_converter.h` and `src/sol/ilp_solver.h`.

## LHS-enumerator

LHS-enumerator is a component to create a LHS from observation.

## ILP-converter

ILP-converter is a component to convert a latent hypotheses set into an ILP problem.
It's input is a latent hypotheses set as `phil::pg::proof_graph_t` and it's output is an ILP problem as `phil::ilp::ilp_problem_t`.

We give an example in `examples/my_ilp/main.cpp`.

## ILP-solver

ILP-solver is a component to optimize an ILP problem.