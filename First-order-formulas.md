In Griddy, shifts of finite type and cellular automata can be defined using first order (FO) logical formulas.
This page described their syntax and semantics.

## Variables

The variables of FO formulas can contain alphanumeric symbols and underscores, and they must begin with a letter.
They can hold nodes of the topology, _cells_ (meaning vectors of **Z^d**), symbols of the alphabet, truth values, or integers.

## Addressing

The construct `x.y` has several related but distinct meanings depending on the types of `x` and `y`.
In any case, `x` must be either a cell, a node, or a track of nodes in a cell.
For example, if the set of representative nodes is `[a b.0.0 b.0.1 b.1.0 b.1.1]`, then `b`, `b.0` and `b.1` are tracks; as shown, tracks can be nested.
* If `x` is a cell **(x1, x2, ..., xd)** and `y` is a representative node **r** or a track **T**, then `x.y` refers to the node **(x1, x2, ..., xd; r)** or the track of all nodes **(x1, x2, ..., xd; r)** for **r** in **T**.
* If `x` is a track **(x1, x2, ..., xd; T)** and `y` is a representative node or sub-track of **T**, then `x.y` is the corresponding node or sub-track of the same cell.
* If `x` is a node and `y` is a representative node **r**, then `x.y` refers to the node **(z1, z2, ..., zd; r)** in the same cell as `x`. This syntax can be used only if the representative nodes have no tracks.
* If `x` is a node and `y` is the label of an edge whose source is `x`, then `x.y` is the target node of that edge.
  If no such edge exists, Griddy gives an error.
  The existence of an edge with label `y` can be tested with `has x y`; a useful idiom is `has x y -> x.y = ...`.
* If `x` is a cell and `y` is the label of an edge, then `x.y` is a cell such that some edge with label `y` connects a node of `x` to a node of `x.y`.
  In case `x.y` does not exist, Griddy gives an error; in case several such cells exist, one of them is chosen in a consistent way.
* If `x` is a node, track or cell with coordinates **(x1, x2, ..., xd)** and `y` is a vector **(y1, y2, ..., yd)**, then `x.y` is the node, track or cell with coordinates **(x1+y1, x2+y2, ..., xd+yd)** and the same representative node(s) as `x`.
* If `x` is a node or track, then `x._` is the cell containing it.

## Node properties

The construct `x = y` also depends on the types of `x` and `y`.
If both are symbols of the alphabet, then `x = y` means that they are the same symbol.
If either is a node, it is replaced by the symbol it contains.
Thus, if `x` is a node and `a` a symbol, `x = a` means that node `x` has the symbol `a`, and if `y` is another node, then `x = y` means that they have the same symbol (but may be distinct nodes).

In either argument of `=` one can use the `if then else` and `switch` constructs (see below), as well as any binary operations that are defined for the alphabet.
These can be nested arbitrarily: for example, `a = 2*(if a.(0,1)=0 then a*a.(1,0) else 1)` is a valid expression.

The construct `x @ y` means that the nodes `x` and `y` are equal, i.e. the same node.

The construct `x ~ y` means that the nodes `x` and `y` are equal or adjacent, i.e. connected by a single edge or equal.

The construct `x ~~ y` means that the nodes `x` and `y` are (properly) adjacent, i.e. connected by a single edge but not equal.

The construct `x ~^a1-b1,a2-b2,...an-bn y` means that the graph distance of nodes `x` and `y` is within one of the ranges `ai,ai+1,...,bi`.
A singleton range `ai-ai` can be replaced by `ai`, and `ai-` denotes an infinite range `ai,ai+1,...`.
For example, the condition that the distance between `x` and `y` is either zero or at least 3 can be expressed as `x ~^0,3- y`.

The variants `x != y`, `x !@ y` and `x !~ y` are logical negations of the above.

## Logical connectives

Griddy supports the following logical connectives, listed in order of precedence:
* Negation: `! p` is true iff `p` is false.
* Conjunction: `p & q` is true iff both `p` and `q` are true.
* Disjunction: `p | q` is true iff `p` or `q` is true.
* Equivalence: `p <-> q` is true iff `p` and `q` are both true or both false.
* Implication: `p -> q` is true iff `p` is false or `q` is true.

The construct `if p then q else r` evaluates to `q` if `p` is true, and to `r` if `p` is false.
The construct `switch p1 : q1; p2 : q2; ... pn : qn` enforces at least one of the `pi` to be true, and evaluates to the first `qi` such that `pi` is true.

Parentheses `()` can be used for grouping.

## Quantification

Griddy has four kinds of logical quantifiers: existential and universal node quantifiers `E` and `A`, and existential and universal cell quantifiers `EC` and `AC`.
The scope of a quantifier extends as far to the right as possible: to the end of the formula or up to a right parenthesis that matches to the left of the quantifier.

Every FO formula used in a command must begin with an unrestricted universal quantifier.
For example, if `A x p` is used to define an SFT, then the local rule specifies that `p` should hold whenever `x` is substituted by any node of the topology.

Other quantifiers must be _restricted_.
The syntax for a restricted existential node quantifier is `E x [s] p`, where `x` is a new node variable, `s` is a _finite set of nodes_ (see below), and `p` an FO formula.
The semantics is that `x` is quantified over the set `s`.
For example, `E x [y:1] x=a` means that there exists a node `y` within distance 1 from the previously defined node `x` that holds the symbol `a`.
The universal node quantifier has the analogous semantics.

### Finite sets of nodes

Finite sets of nodes can have the following forms.
First, a _set literal_ is `{n1 n2 ... nk}` (alternatively `{n1, n2, ..., nk}`), where each `ni` is a node.

The _neighborhood_ `N n` contains node `n` and all nodes adjacent to it.
The _ball_ `B r n` contains all nodes within distance `r` from `n` in the path metric, and has the shorthand `n:r`.
The _sphere_ `S r n` contains all nodes at distance exactly `r` from `n`.
If applied to a set, such as in `B 2 {n1, n2, n3}`, these mean the union of individual balls around each node in the set.

Neighborhoods, balls and spheres can be modified by `o` (to exclude `n` itself), `p` (to exclude nodes that are lexicographically less than `n`) and/or `n` (to exclude nodes that are lexicographically greater than `n`). For example, `Bpo 2 n` contains nodes that are within distance 2 of `n` and lexicographically strictly greater than it. The modifiers `p` and `n` are useful when one wants to place a restriction on all pairs of nodes at certain distance.

Sets can be combined: `s1 * s2` is intersection, `s1 + s2` is union, `s1 - s2` is set difference, and `s1 <> s2` is symmetric difference.

## Local substitutions

The construct `subst n1 := v1 n2 := v2 ... nk := vk in p`, where each `ni` is a node and each `vi` is a symbol, is a local substitution.
It evaluates the formula `p` in a context where the value of each node `ni` has been replaced by `vi`.
It can be read as "if `ni` had the value `vi`, then `p` would hold".
Local substitutions can be nested, with the innermost substitution overriding an outer one whenever they disagree.

## Numbers

Griddy supports counting, basic integer arithmetic and numeric comparison.
A _numeric formula_ is a formula that evaluates to an integer instead of a truth value.
An integer literal is a numeric formula, and `dist a b` is a numeric formula evaluating to the graph distance between the nodes `a` and `b`.
Sometimes the parser mistakes an integer literal as an element of the alphabet; in this case one can prepend `#` to the literal to force parsing as a number.

The construct `#[F1 F2 ... Fn]`, where each `Fi` is a formula, counts the number of true formulas in the list.
For example, `#[a=1 b=1 c=1 d=1]` counts the number of nodes among `a b c d` that have the symbol `1`.
The _counting quantifier_ `#x[...] F` counts the number of choices for the node `x` in the specified set for which the formula `F` is true.
The syntax for the restriction is the same as with the logical quantifiers.
If `n` is a node, then `#n` is the number corresponding to a symbol at that node.
It also forces the symbol to actually be a number; for example, if the alphabet of `n` is `0 1 3 a b`, then using `#n` restricts it to the subset `0 1 3`.

If `k` and `n` are numeric formulas, then so are `k + n` and `k * n` with the obvious semantics, as is `abs k`, the absolute value of `k`.

Numerical formulas can be compared using `==` for equality, `/=` for inequality, and `<=`, `<`, `>=`, `>` for ordering.

## Local definitions

The construct `let v := p in q` is a local definition of an auxiliary variable `v`.
It evaluates to the expression `q` in which every occurrence of `v` has been replaced by `p`.
The formula `p` can refer to any variables whose scope includes the local definition.
The result `q` can be either a logical formula, a numeric formula or a node expression.

If `q` is a logical formula, then `v` can also be a _predicate_ `f a1 a2 ... an` with `n` arguments.
The predicate can be called in `q` as `f x1 x2 ... xn` where each `xi` is a variable, literal or subformula.

Local definitions can be nested: the constructs
```
let v1 := p1; v2 := p2; ...; vn := pn in q
let v1 := p1 in let v2 := p2 in ... let vn := pn in q
```
have exactly the same meaning.

For example, the expression `let x := o.rt in x=1 | x=2` means that the node `o.rt` has value either `1` or `2`.
The expression `let f a b := a = b | a.rt = b in f o 0 & f o.up 1` means the following: one of the nodes `o` and `o.rt` has value `0`, and one of the nodes `o.up` and `o.up.rt` has value `1`.