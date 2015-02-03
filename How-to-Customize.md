ILP-based abduction consists of following 3 steps:

1. Creating a latent hypotheses set (LHS) from observation.
2. Convert a LHS into an ILP problem.
3. Optimize an ILP problem.

In Phillip, these steps are implemented as `phil::lhs::lhs_enumerator_t`, `phil::ilp::ilp_converter_t` and `phil::sol::ilp_solver_t`. Then you can customize Phillip by implementing a super-class of these class.  
For instance, if you want to use your score function, implement it as a super class of `phil::ilp::ilp_converter_t`. If you want to use other ILP solver, implement it as a super class of `phil::sol::ilp_solver_t`.

