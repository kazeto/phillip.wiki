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

Regarding logical operators, we support conjunction (^) and implication (=>) in the current release. When you write background knowledge, inconsistency operator (|) is also allowed.  
  
You can give extra information to each literal or operator by using the prefix ":":  

    ; X kills Y, then Y dies.
    (=> (^ (kill e1 :0.4) (nsubj e1 x :0.4) (dobj e1 y :0.4))
        (^ (die e2) (nsubj e2 y)))

Some score functions offer you to put extra information to each literal or operator. For example, when you use a score function of weighted abduction (`-c ilp=weighted`), you can specify weights of each literal in background axioms by giving extra information to each literal. For more details, see the description of each score function.  

# Observation

# Knowledge base file (*.lisp)

## Implication

## Mutual exclusion

## Unification postponement

# Configure file (*.conf)