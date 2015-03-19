# Input
Input must be written in S-expressions. Comments are allowed; put semi-colons (;) at the beginning of the line.
  
If you want to use the following characters in the logical forms, then escape them with backslash (\\):  

    ; (semicolon)
    ' (single quotation)

Write logical forms as S-expressions. Logical connectors (AND, OR, IMPLIES etc.) are represented as a function of S-expression. For example, john(x) can be expressed by `(john x)`. Therefore, john(x) ^ have(e1, x, y) ^ car(y) can be expressed by the following form:  

    ; John has a car
    (^ (john x) (have e1 x y) (car y))

Start arguments with a uppercase letter if you want to use constants. In the following example, `John` is a constant.

    ; John has a car
    (^ (have e1 John y) (car y))

You can give extra information to each literal or operator by using the prefix ":":  

    ; X kills Y, then Y dies.
    (=> (^ (kill e1 :0.4) (nsubj e1 x :0.4) (dobj e1 y :0.4))
        (^ (die e2) (nsubj e2 y)))

Some score functions offer you to put extra information to each literal or operator. For example, when you use a score function of weighted abduction (`-c ilp=weighted`), you can specify weights of each literal in background axioms by giving extra information to each literal. For more details, see the description of each score function.  


## Observation

We give observation through the function `O`.
Literals in the observation are given through the AND function `^`.

    ; John killed Tom.
    (O (name obs1) (^ (john x) (tom y) (kill e x y)))

Here, the function `name` is optional and specifies the name of the observation.

For application to some task, you can use the function `req`.
The arguments of `req` are literals whose existence you want to check. 

    ; John shot Tom and he was arrested.
    ; required: "he" refers "John".
    (O (name obs2) (req (= J h))
       (^ (john J) (tom T) (he h) (shoot e1 J T) (arrest e2 u h)))

In this example, we consider to apply abduction to coreference resolution.
The correctness of the solution can be evaluated by checking the existence of `(= J h)`.

When `req` is used, the existence of literals in `req` are checked and written in XML output.

```xml
    <requirements num="1">
    <requirement satisfied="yes">
        <or satisfied="yes">(= J h)</or>
    </requirement>
    </requirements>
```

Moreover, when `-P` option is used, Phillip infers the best solution which includes the literals given through `req`.
More specifically, `-P` option imposes the very high penalty on the objective function in ILP for not fulfilling the requirements.

## Knowledge base

We give background knowledges through the function `B`.

### Implication

We give background axioms through the function `=>`:

    ; John is male.
    (B (=> (john x) (male x)))
    ; X kills Y, then Y die.
    (B (=> (^ (kill e1) (nsubj e1 x) (dobj e1 y)) (^ (die e2) (nsubj e2 y))))

The `name` function is also allowed.
The name is used in an output file and its visualization.

    (B (name ax01) (=> (john x) (male x)))

Moreover, you can use the `<=>` function instead of `=>`.
Paraphrasal axioms can be applied forward-chaining.

    ; motorcycle and motorbike are paraphrasal.
    (B (<=> (motorcycle x) (motorbike x)))

In axiom, if terms begin with `*`, assuming equality between them is prohibited.
For in following example, the axiom `ax01` can be applied to `(^ (die e2) (nsubj e3 y))` with assuming `(= e2 e3)`, but the axiom `ax02` is not applicable:

    (B (name ax01) (=> (^ (kill e1) (nsubj e1 x) (dobj e1 y)) (^ (die e2) (nsubj e2 y))))
    (B (name ax02) (=> (^ (kill e1) (nsubj e1 x) (dobj e1 y)) (^ (die *e2) (nsubj *e2 y))))

This function is used to prevent excessive application of backward-chaining.

### Mutual exclusion
We give mutual exclusions through the `xor` function:

    (B (xor (cat x) (dog x)))

This example means that `dog` literal and `cat` literal which share a term cannot coexist.

### Unification postponement
Unification postponement is the function to prevent excessive unification assumption.
This is defined through the `unipp` function:

    (B (unipp (nsubj * .)))

This example means that it is restricted to assume an unification between literals of `nsubj` (e.g. `(nsubj e1 x)` and `(nsubj e2 y)`) if the latent hypotheses set does not include the equality of second arguments of those literals (e.g. `(= e1 e2)`).
In other words, this example restrict that `(= e1 e2)` is led by only an unification of `nsubj`.

In a definition of unification postponement, you can use following three kinds of term, `*`, `+` and `.`. To assume an unification, equality between terms which correspond with `*` and at least N equality between terms which correspond with `+` are needed. N is 1 in default and can be customized via the optional argument.

    (B (unipp (foo + + +) :2))

In this example, to assume an unification between literals of `foo`, at least two equalities between their terms are needed.


# Configure file

# Output
Output is written in XML format.

## Configure

All kinds of output from Phillip include the common header.
This header contains the configure on inference,
such as the version, the parameters, the flags and the outline of the knowledge base used.

- `version`
    Provides the version of Phillip.
- `components`
    Provides the name of components used.
    The attribute `lhs` corresponds to an enumerator of latent hypotheses set.
    The attribute `ilp` corresponds to a converter from latent hypotheses set into ILP problems.
    The attribute `sol` corresponds to an ILP solver.
- `knowledge_base`
    Provides the outline of the knowledge base used.
- `params`
    Provides the parameters used.


## Latent hypotheses set

Using the option `-p path_lhs_out=<PATH>`, you can get the detail of the latent hypotheses set.
Its elements are as follows:

- `latent-hypotheses-set`
    The root.
    `name` corresponds the name of the observation.
    `time` means the time which is spent on enumeration of a latent hypotheses set.
    `timeout` means whether the enumeration have been interrupted by timeout.
- `nodes`
    Contains the information of nodes in the latent hypotheses set.
    `num` means the number of nodes.
    - `node`
        Provides information of each node.
        `index` means the node's ID number.
	`depth` means the node's inference chain depth.
        The depth of an observed literal is 0.
        The depth of an equality or a required literal is -1.
        `master` means the index of the master hypernode,
	which is the head of the edge hypothesizing the node.
        This value of observed literal of equality or required literal is -1.
- `axioms`
    Provides the all axioms which have been used on enumeration of a latent hypotheses set.
    `num` means the number of axioms used.
    - `axiom`
        Provides information of each node.
        `id` means the axiom's ID number.
        `name` corresponds the axiom's name.
- `edges`
    Provides the all edges in a latent hypotheses set.
    `num` means the number of edges.
    - `edge`
        Provides information of each edge.
        `id` means the edge's ID number.
        `type` means the type of the edge.
        `tail` means the index of the hypernode which corresponds to the edge's tail.
        `head` means the index of the hypernode which corresponds to the edge's head.
        `axiom` means the ID number of axiom which used in this edge.
        If the edge does not use any axiom (e.g. an unification edge), this value is -1.
        `conds` means conditions which this edge needs to satisfy.
- `substitutions`
    Provides clusters of unifiable variables in a latent hypotheses set.
    - `cluster`
        Provides information of an unifiable variables cluster.
        `id` means the cluster's ID number.
- `mutual_exclusive_nodes`
    Provides mutual exclusions between two nodes.
    `num` means the number of mutual exclusive nodes pairs in the latent hypotheses set.
    - `xor`
        Provides information of mutual exclusion between two nodes.
        `node1` and `node2` mean the ID numbers of target nodes.
        `subs` means the conditions on equalities for this mutual exclusion.
	Namely, this mutual exclusiveness will be activated only when these equalities are satisfied.
- `mutual_exclusive_edges`
    Provides mutual exclusions between two edges.
    `num` means the number of mutual exclusive edges pairs in the latent hypotheses set.
    - `xor`
        Provides information of mutual exclusion between two edges.
        `node1` and `node2` mean the ID numbers of target edges.

## Integer Linear Programming problem

Using the option `-p path_ilp_out=<PATH>`, you can get the detail of the ILP problem.
Its elements are as follows:

- `ilp`
    The root.
    `name` generally corresponds to given observation.
    `maximize` means whether this problem maximize the objective function, or minimize it.
    `time` means the time which is spent on the conversion to ILP problem.
    `timeout` means whether the conversion have been interrupted by timeout.
- `variables`
    Provides information of all ILP variables.
    `num` means the number of ILP variables.
    - `variable`
        Provides information of an ILP variable.
	`index` corresponds the ID number of the variable.
	`name` means the variable's name.
	`coefficient` means the coefficient assigned to the variable in the objective function.
	If this variable is a constant, `fixed` attribute is added, which provides the fixed value.
	For example, since an observed literal must be included in the solution hypothesis,
	the variable corresponding to it has fixed value 1.
- `constraints`
    Provides information of all ILP constraints.
    `num` means the number of ILP constraints.
    - `constraint`
	`index` corresponds the ID number of the constraint.
	`name` means the constraint's name.


## Solution in Integer Linear Programming

Using the option `-p path_sol_out=<PATH>`, you can get the detail of the solution in ILP.


## Proof graph

After inference, Phillip outputs the solution hypothesis to stdout.
Moreover, using the option `-p path_out=<PATH>`, Phillip outputs it to give file path.