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
    (B (<=> (motorcycle x) (motorbike)))

In axiom, if terms begin with `*`, assuming equality between them is prohibited.
For in following example, the axiom `ax01` can be applied to `(^ (die e2) (nsubj e3 y))` with assuming `(= e2 e3)`, but the axiom `ax02` cannot:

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

    (B (unipp (foo + + + :2)))

In this example, to assume an unification between literals of `foo`, at least two equalities between their terms are needed.


# Configure file

# Output
Output is written in XML format.