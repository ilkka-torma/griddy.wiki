A Griddy script file consists of a series of _commands_.
Each command is prefixed by the symbol `%`.
In general, whitespace is not significant except for separating tokens, so commands can span multiple lines.
The string `--` starts a comment that extends to the end of the line.

### Optional arguments

Some commands can take _optional arguments_ and _flags_ in addition to their positional arguments.
They can be inserted before or after any positional argument.

A flag is prefixed by `@`.
For example, many commands support the `@verbose` flag, which tells the command to print additional information.
An optional argument is given as `name = value`.

## Environment setup

All Griddy objects live on top of an infinite directed multigraph called the _topology_.
To specify the nodes of the topology, one gives a _dimension_ **d ≥ 1**, a finite set **R = {r1, ..., rk}** of _representative nodes_.
The nodes of the topology are **d+1**-tuples whose first **d** items are integers and the last one is from **R**.
For a fixed integer vector **(v1, ..., vd)**, the set of all nodes of the form **(v1, ..., vd; r)** for **r ∈ R** is called a _cell_.
If the set of representative nodes is not specified, it is assumed to contain a single unnamed node, and then nodes, cells and vectors can be used interchangeably.

The edges of the topology are specified by a set of _representative edges_ of the form **(0, ..., 0; ri) → (x1, ..., xd; rj)**.
This will induce an edge **(y1, ..., yd; ri) → (y1+x1, ..., yd+xd; rj)** in the topology for all integer vectors **(y1, ..., yd)**.
The representative edges can be given labels, which are copied to the respective edges of the topology.

One also needs to specify the _alphabet_, which is a finite set of colors.
Griddy objects are classes of colorings of the nodes of the topology, or transformations of such colorings.

***

```
%alphabet a1 a2 ... an
```
specifies the alphabet.
Each color can be any string of alphanumeric characters and underscores.

Distinct nodes can be given their own alphabets:
```
%alphabet {n1:[a11 a12 ... a1k_1] ... np:[ap1 ap2 ... apk_p]}
```
specifies that each node `ni` has the alphabet `ai1 ai2 ... aik_i`.

The integers modulo **m** can be defined with
```
%alphabet Zm
```
which also enables one to use the modulo-**m** binary operations `+`, `-` and `*` in expressions.

This command accepts the following optional arguments:
* `default=[a1 ... an]` gives a default alphabet to all nodes not listed in the main argument.
* `encoding=e` specifies the encoding of the symbols in SAT instances. The valid encodings are `unary` (one bit per symbol), `unary_minus_one` (the default; **n-1** bits for **n** symbols) and `test` (like `unary`, but with additional data used for internal tests).

***

```
%set_weights a1:w1 a2:w2 ... an:wn
```
specifies the weight of each symbol of the alphabet.
The weights can be arbitrary rational numbers.
If each symbol is an integer, its default weight is itself.

The weights are used only by the density-related commands.

***

```
%dim d
```
specifies the dimension, which must be a positive integer.
This command also sets the topology to the von Neumann neighborhood encoded in unary, using the symbols `Z` for **0**, `P` for **1** and `N` for **-1**.
For example, `%dim 3` results in the topology with edges `ZZP`, `ZZN`, `ZPZ`, `ZNZ`, `PZZ`, and `NZZ` with corresponding directions **(0,0,1)**, **(0,0,-1)**, **(0,1,0)**, **(0,-1,0)**, **(1,0,0)** and **(-1,0,0)**.

***

```
%nodes r1 r2 ... rk
```
specifies the set of representative nodes.
Each node is a list of strings of alphanumeric characters and underscores, separated by periods.
For example, `a`, `0`, `01_a`, `the_node`, `a.0` and `this.is.node.0` are valid names of nodes.
The periods organize the nodes into _tracks_, which can be nested.
The above node `this.is.node.0` belongs to the tracks `this`, `this.is`, and `this.is.node`.

The nodes can also be defined as the leaves of a tree structure.
```
%nodes {t1 ... tp}
```
specifies a set of tracks `t1 t2 ... tp`, and each track `ti` is either a single label `li`, or a label of a track `li:{ti1 ... tiq}` where the `tij` have the same syntax.
For example,
```
%nodes {blank left:{0 1 2} right:{sub1:{a b} sub2:{0 1}}}
```
defines the nodes `blank`, `left.0`, `left.1`, `left.2`, `right.sub1.a`, `right.sub1.b`, `right.sub2.0` and `right.sub2.1`.

***

```
%topology e1; e2; ... em
```
specifies the representative edges of the topology.
Each edge `ei` is specified as
```
label (0, ..., 0; ri) (x1, ..., xd; rj)
```
where `label` is an alphanumeric label, the `xi` are integers, and `ri` and `rj` are representative nodes.
If no representative nodes are given (as in the default environment), edges are specified using vectors as
```
label (0, ..., 0) (x1, ..., xd)
```

The topology (and the dimension and set of representative nodes) can also be specified by
```
%topology keyword
```
where `keyword` is one of:
* `line` for the one-dimensional bi-infinite path with edge labels `lt` and `rt`;
* `grid`, `square` or `squaregrid` for the two-dimensional square grid with edge labels `up`, `dn`, `lt` and `rt` (the default topology);
* `king` or `kinggrid` for the two-dimensional king grid with and edge labels `E`, `NE`, `N`, `NW`, `W`, `SW`, `S` and `SE`;
* `triangle` or `trianglegrid` for the two-dimensional triangular grid with edge labels `E`, `NE`, `N`, `W`, `SW` and `S`; and
* `hex` or `hexgrid` for the two-dimensional hexagonal grid with representative nodes `0` and `1` and edge labels `up`, `dn`, `lt`, `rt`.

***

```
%save_environment name
```
saves the current environment (dimension, nodes, alphabet and topology) into the variable `name`.
It can later be loaded, or used as an argument in commands that expect several environments.

***

```
%load_environment name
```
loads the environment stored in `name` and makes it the current global environment.
If `name` is an SFT, the command loads the environment of that SFT instead.

## Defining objects

Griddy supports the definition of _subshifts of finite type_ (SFTs) and _cellular automata_ (CA) on full shifts, as well as automorphisms (symmetries) of grids.

***

```
%sft name formula
```
defines an SFT with the given name that contains all colorings that satisfy the given [first order formula](../wiki/First-order-formulas).
The formula must begin with an unrestricted universal quantifier.

```
%sft name p1; p2; ... pn
```
defines an SFT with the given name defined by forbidding the local patterns `pi`.
The SFT is the set of colorings in which none of the patterns `pi` occur anywhere (translated by any integer vector).
Each pattern is given as a whitespace-delimited list of specifications of the form
```
(x1, ..., xd; r) : aj
```
which defines that the pattern contains symbol `a` at node `(x1, ..., xd; r)`.
If no representative nodes exist, `;r` can be dropped.
A first order formula for the SFT is also automatically deduced.

This command accepts the following optional arguments:
* `onesided = [d1 ... dk]` sets the given dimensions as _one-sided_. This means that the set of cells is **M1 × M2 × ... × Md**, where each **Mi** is the natural numbers **N** if **i** is one of the listed dimensions, and the integers **Z** if not.

***

```
%polyomino_sft name label1 tile1; label2 tile2; ... labeln tilen
```
defines an SFT named `name` consisting of all exact tilings of the set of nodes by translates of the given tiles.
Each tile is a list of nodes: plain vectors `(x1, x2, ..., xd)` if there are no named representative nodes, and node vectors `(x1, x2, ..., xd; r)` if there are.
The tile is represented by the symbol `labeli` at the first vector in the list and the default symbol `0` on the remaining vectors.
The alphabet of each representative node `r` of the SFT consists of `0` and each `labeli` such that the first vector of `tilei` has representative node `r`.

For example, the two-dimensional SFT of _domino tilings_ can be defined as
```
%polyomino_sft domino
H (0,0) (1,0);
V (0,0) (0,1)
```
and it consists of all configurations **c** over **{0, H, V}** such that the sets **{(x,y), (x+1,y)}** where **c(x,y) = H** and **{(x,y), (x,y+1)}** where **c(x,y) = V** form a partition of **Z^2**.

This command accepts the following optional arguments:
* `null = N` uses the name `N` for the default symbol instead of `0`.
* `encoding = e` sets the encoding for the alphabet, with the same semantics as in `%alphabet`.
* `onesided = [d1 ... dk]` has the same semantics as in `%sft`.

***

```
%compute_forbidden_patterns name
```
computes a set of forbidden patterns for the SFT `name` and stores them for later use.

This command accepts the following optional arguments:
* `radius=r` specifies the size of the domain where we look for the patterns; the default is 0, i.e. we only use the support of the defining formula.
Choosing a large radius increases the time and memory usage, but may result in a smaller set of forbidden patterns.
* `filename=f` stores the patterns in the file `f.output`.

***

```
%load_forbidden_patterns name filename
```
loads the forbidden patterns from `filename.output` and assigns them to the SFT `name`.
This is convenient if the computation of the patterns takes a long time, so they don't have to be recomputed whenever one modifies and reruns a script.

***

```
%clopen name formula
```
defines a clopen set with the given name that contains all colorings that satisfy the given [first order formula](../wiki/First-order-formulas).
The formula must begin with an unrestricted universal quantifier, which is interpreted as the origin.
Support for clopen sets is very limited; should crash if you do unexpected things, but could also
give unexpected results. Checking emptiness of intersection of clopen and SFT is supposed to work, at least.

***

```
%sofic1D name sft_name
```
converts the one-dimensional SFT `sft_name` into a one-dimensional sofic shift and stores it as `name`.
Internally, these shifts are stored as labeled transition graphs.
The SFT should have its forbidden patterns computed.

***

```
%determinize name
```
converts the internal representation of a given one-dimensional sofic shift into an equivalent right-resolving one.
Many operations on sofic shifts expect their arguments to be right-resolving.

***

```
%minimize name
```
converts the internal representation (assumed to be transitive and right-resolving) of a given one-dimensional sofic shift into one with a minimal number of vertices.
This will likely speed up subsequent operations.
Even if the sofic shift is not transitive, the new representation will probably be smaller, but it is not guaranteed to be the smallest possible.

***

```
%trace name sft_name size spec
```
extracts a one-dimensional _trace_ of a multidimensional SFT `sft_name` and stores it as the one-dimensional sofic shift `name`.
The trace is a set of configurations extracted from local approximations and/or periodic subsets of the SFT; for example, one can extract all horizontal rows that occur in (0,5)-periodic configurations of a 2D SFT, or the central rows of all height-5 strips that do not violate its local rules.

The argument `size` gives the dimensions of the trace alphabet.
It is a list of integers `[s1 s2 ... sd]` of the same length as the SFT dimension.
The resulting sofic shift will have nodes of the form `i1.i2...id.n`, where each `ij` is between `0` and `sj-1`, and `n` is a node of the SFt.

The last argument `spec` gives the structure of the trace.
It is also a list of the same length as the SFT dimension.
Each element of the list must be one of the following.
* `dir`, denoting the direction of the trace. There must be exactly one `dir`, and typically the corresponding number in `size` is `1`.
* `[per p]`, where `p` is a positive integer. It denotes a periodic direction of period `p`.
* `[a b]`, where each of `a` and `b` is one of the following:
  - `[rad r]`, where `r` is a nonnegative integer. It denotes that the SFT rule is checked for `r` cells in the given direction beyond the `size` range.
  - `[uper t p]`, where `t` is a nonnegative integer `p` a positive integer. It denotes that the SFT rule is checked for `t+p` cells beyond the `size` range, and the configuration continues `p`-periodically.

For example, if one has a 3D SFT `A`, and wishes to extract the central part of shape `Z×{0,1}×{0}` of all `Z×Z×[-3,4]`-shaped configurations that follow the local rules of `A` and are 4-periodic in the y-direction, the right command is
```
%trace B A [1 2 1] [dir [per 4] [[rad 3] [rad 3]]]
```

This command accepts the following optional arguments:
* `extra_rad=r` uses `r` additional cells in each non-periodic direction when computing the vertices of the transition graph. Setting a small but positive `r` will typically result in a much smaller graph that is computed much faster, as the edges of the patterns are more constrained.

***

```
%intersection name name1 name2 ... namen
```
defines the SFT `name` as the intersection of the SFTs `namei`.
If the SFTs have identical environments, the semantics is exactly the set-theoretical intersection.
The environments are allowed to differ, as long as the first SFT `name1` contains all nodes of the other SFTs, and for any given node they have identical alphabets.
In this case the SFTs are implicitly extended to the environment of `name1` by adding unconstrained nodes.
The resulting SFT `name` will have the same environment as `name1`.

For example, consider the following script:
```
%nodes N1 N2
%alphabet {N1 : [0 1] N2 : [0 1 2]}
%sft X1 ACo o.N1 = 0 -> o.N2 = 0

%nodes N1
%alphabet [0 1]
%sft X2 Ao o = 0 -> (o.(0,1) != 0 & o.(1,0) != 0)

%intersection X3 X1 X2
```
We define a two-dimensional SFT `X1` with nodes `N1` and `N2` and different alphabets on them.
The constraint is that if a cell has a `0` in node `N1`, then it must have a `0` in node `N2` as well.
The SFT `X2` has only node `N1`, with the constraint that two `0`-symbols cannot be adjacent.
The intersection `X3` has two nodes and both constraints: `0` in `N1` implies `0` in `N2` of the same cell, and adjacent cells cannot both have `0` in `N1`.

All of the `namei` can also be one-dimensional sofic shifts, in which case `name` will be as well.

***

```
%union name name1 name2 ... namen
```
defines the one-dimensional sofic shift `name` as the union of the sofic shifts `namei`.
The sofic shifts should be compatible, i.e. defined on the same environment.

***

```
%product name sft1 sft2 ... sftn
```
defines the SFT `name` as the Cartesian product of the SFTs `sfti`.
The set of nodes of `name` is the disjoint union of the nodes of the components, arranged in tracks named by the integers `0 1 ... n`.

This command accepts the following optional arguments:
* `tracks=[t1 ... tn]` specifies custom names for the tracks.

***

```
%affine_automorphism name
```
defines a new affine automorphism of the current grid.
An affine automorphism consists of three components:
* A **d×d** integer matrix **A** with determinant ±1 that transforms the cells. The default is the identity matrix.
* For each representative node **r**, an integer vector **v_r** that moves nodes of that type. The default is the zero vector.
* A permutation **p** of the representative nodes. The default is the identity permutation.
The automorphism maps each node **(v; r)** to **(Av+v_r; p(r))**.
These components can be given as the respective optional arguments `matrix`, `shift` and `node_map`.
Two examples in dimension **d=2**, one with representative nodes (matrix only) and one without:

```
%affine_automorphism shear matrix=[[1 1] [0 1]]
%nodes a b
%affine_automorphism swap_with_above matrix=[[1 0] [0 1]] shift={a:(0,1) b:(0,-1)} node_map={a:b b:a}
```

Alternatively, one can give the optional argument `examples` specifying the images of one or more nodes.
These must determine the transformation unambiguously.
The above examples could also have been specified as follows:

```
%affine_automorphism shear examples={(0,0):(0,0) (1,0):(1,1) (0,1):(0,1)}
%nodes a b
%affine_automorphism swap_with_above examples={(0,0;a):(0,1;b) (0,1;b):(0,0;a) (1,0;a):(1,1;b) (0,1;a):(0,2;b)}
```

***

```
%transform name aut sft
```
applies the affine automorphism `aut` to the SFT `sft` and saves the resulting SFT into `name`.

***

```
%closure_under_autos name sft aut1 ... autn
```
computes the intersection of the SFT `sft` under the group generated by the affine automorphisms `auti` and saves it to `name`.
The group of transformations must be finite.

***

```
%block_map name r1; r2; ...; rk
```
specifies a block map with a given name on the full shift with one rule per node on the codomain side.
`%CA` is an alias for this command, which suggests (but does not require) that we are defining a cellular automaton (a block map with equal domain and codomain).
Each rule `ri` has the form
```
r v expr
```
where `r` is a representative node, `v` is a variable name denoting a cell on the domain side, and `expr` is an [expression evaluating to a symbol](../wiki/First-order-formulas) specifying the content of the node `r` in the image.
If no representative nodes exist, `r` should be dropped.
The expression may be a literal symbol, a node, an `if then else` or `switch` statement evaluating to a symbol, or (if the alphabet supports them) an arithmetic expression of such.
If the expression contains a switch statement in which no case evaluates to true, then no image exists in such a situation (the block map is _partial_).

As an example, the following command defines a CA on **{0,1}^(Z^2)** in which each node retains its value if its north neighbor is **0**, and becomes the sum of itself and its east and west neighbors otherwise.
```
%alphabet Z2
%CA f o if o.up = 0 then o else o.lt + o + o.rt
```

This command accepts the following optional arguments:
* `domain=env_name` specifies the environment of the domain of the block map. It should have been saved previously with `%save_environment`. If the domain is not specified, the current environment is used.
* `codomain=env_name` specifies the codomain with the same semantics.

***

```
%compose name bm1 bm2 ... bmn
```
defines a block map with the given name as a composition of other block maps: `name(x) = bmn( ... bm2(bm1(x)) ... )` for all `x`.

***

```
%relation name bm
```
computes the "graph" or relation defining the block map `bm`, which is an SFT, and stores it to `name`.
If the block map has domain **D** and codomain **C**, then the relation is the subset **{ (x, bm(x)) : x ∈ D}** of the Cartesian product **D × C**.
The two tracks are named `0` and `1`.

This command accepts the following optional arguments:
* `tracks=[a b]` specifies custom names for the tracks.

***

```
%preimage name bm sft
```
computes the preimage of the SFT `sft` under the block map `bm`, which is an SFT, and stores it into `name`.


***

```
%fixed_points name ca
```
computes the set of fixed points of the CA `ca`, which is an SFT, and stores it into `name`.

***

```
%spacetime_diagram ca name
```
computes the SFT consisting of spacetime diagrams of the CA `ca` and gives it the label `name`.
By default, if the CA is **d**-dimensional, the diagram SFT is **(d+1)**-dimensional, and the "time axis" is the last axis and one-sided.
The representative nodes retain their names.

This command accepts the following optional arguments:
* `time_axis = i` specifies that the time axis is inserted right after dimension **i** of the CA.
* `@twosided` specifies that the time axis should be two-sided.

***

```
%restrict_codomain ca env_name
```
Restricts block map `ca` to a partial CA, by changing its codomain alphabet to that of environment `env_name`.
For now, ONLY post inverse checking works (or is supposed to work) correctly for partial block maps.

## Basic properties of objects

```
%info name1 ... namen
```
prints some information about the given named objects (configurations, SFTs, sofic shifts and/or block maps).
If no names are given, it prints information about the current global environment instead.

This command accepts the following optional arguments:
* `@verbose` prints more detailed information.

***

```
%show_conf name
```
displays the structure and contents of the configuration `name`.

This command accepts the following optional arguments:
* `@hide_contents` only shows the structure of the configuration (e.g. its dimension and periods, if it is fully periodic).

***

```
%show_parsed name
```
displays the parsed first order formula of the SFT `name`.

***

```
%show_formula name
```
displays the compiled first order formula of the SFT `name`.

***

```
%show_forbidden_patterns name
```
displays the list of forbidden patterns of the SFT `name`, if one has been defined or computed.

***

```
%show_graph name
```
displays the internal transition graph of the sofic shift `name`.

## Comparing objects

```
%empty name
```
checks whether the given SFT or one-dimensional sofic shift is empty, by either proving that it is or finding a periodic configuration.
For two- and higher-dimensional SFTs, this is a partial operation that is not guaranteed to terminate.
More specifically, it will not terminate when `name` is a nonempty aperiodic SFT.

This command accepts the following optional arguments:
* `expect = x` is used in internal tests to verify the correct return value.
* `conf_name = conf` saves the (periodic) configuration of the SFT into a variable, if one is found.
* `@verbose` prints additional information during the computation.

***

```
%equal name1 name2
```
checks whether the given SFTs, one-dimensional sofic shifts or block maps are equal.
On SFTs, this is a partial operation that is not guaranteed to terminate.
If the sofic shifts are transitive and their presentations have been minimized, this operation is reasonably fast; otherwise it may take a long time.
In particular, if either of the sofic shifts is not transitive, determinizing or minimizing before the comparison may not result in an overall speedup.

This command accepts the following optional arguments:
* `method = M` specifies the class of configurations used to separate SFTs. The default is `periodic`, but `recognizable` (eventually periodic in each cardinal direction) is also supported.
* `expect = x` is used in internal tests to verify the correct return value.
* `@verbose` prints additional information during the computation.

***

```
%contain name1 name2
```
checks whether one SFT or sofic shift (name1) contains another (name2).
In the case of SFTs, it also displays a separating configuration if one is found.
This is a partial operation that is not guaranteed to terminate.

If `name2` is a configuration, the command instead checks whether it is in the SFT `name1`.

This command accepts the same optional arguments as `%equal`, plus the following:
* `conf_name = name` saves the separating configuration to the variable `name`, if one is found.

***

```
%compare_sft_pairs
```
compares all pairs of previously defined SFTs for containment and displays the results.

This command accepts the following optional arguments:
* `method = M`, used as in `%equal`.

***

```
%compare_sft_pairs_equality
```
compares all pairs of previously defined SFTs for equality and displays the results.

This command accepts the following optional arguments:
* `method = M`, used as in `%equal`.

***

```
%compute_CA_ball radius ca1 ca2 ... can
```
computes all compositions of length at most `radius` of the given list of cellular automata, and checks which of them are equal.
It displays the number of distinct compositions of each length.

This command accepts the following optional arguments:
* `filename = outfile` writes a list of unique compositions of CA into `outfile`.

## Dynamical and combinatorial properties

```
%has_post_inverse ca
```
Checks whether the block map `ca` has post-inverse/retraction from its image, i.e. whether another block map of a certain radius
can map every configuration in the image to some preimage. Note that for cellular automata on surjunctive groups, existence of a
post-inverse is equivalent to injectivity.

This command accepts the following optional arguments:
* `radius = r` specifies that we look for a post-inverse of radius **r**.
By default, radius 1 is considered.

`%has_retraction` is an alias for this command.

***

```
%minimum_density name p1 p2 ... p(d-1)
```
computes the minimum density of the SFT `name` restricted to configurations that are `pi`-periodic for each `i`, and displays a minimum-density configuration as well.
The SFT should have its forbidden patterns computed.
The given period vectors should span a **(d-1)**-dimensional subspace of **R^d**.

This command accepts the following optional arguments:
* `threads = k` runs the computation on `k` threads.
* `chunk_size = c` specifies the number of data items sent to/from the threads at a time.
* `mode = M` uses computation mode `M`. The supported modes are `Q` (uses **O(n^2)** space), `S` (uses **O(n^(3/2))** space), and `L` (uses **O(n)** space, but does not display the configuration). The **n** here is the size of an intermediate finite automaton, which is somewhat difficult to predict.
* `@verbose` prints additional information along the computation.
* `print_freq_pop = n` and `print_freq_cyc = n` control the frequency of printing info if `@verbose` is used.
* `expect = x`, used for internal testing.
* `conf_name = name` saves a minimum-density periodic configuration to the variable `name` instead of displaying it. This option cannot be used with mode `L`.

***

```
%density_lower_bound name v1 v2 ... vn; c1 c2 ... cm
```
computes a lower bound for the density of a configuration in the SFT `name`.
It performs an automated discharging argument, in which charge is transferred along the vectors `vi` based on the contents of the neighborhood `{c1, c2, ..., cm}`.
The discharging argument is represented as a solution to a linear program, which is fed to an LP solver (see [Stolee 2014](https://arxiv.org/abs/1409.5922)).
If there are no representative nodes, then the `vi` and `ci` should be vectors.
It is possible to give multiple vectors-neighborhood pairs, essentially forcing the solver to implement a sum of multiple independent discharge functions.
The syntax for this is
```
%density_lower_bound name v11 v12 ... v1n_1; c11 c12 ... c1m_1; ... ; vk1 vk2 ... vkn_k; ck1 ck2 ... ckm_k
```

In the case that there are representative nodes, each vectors-neighborhood pair should be preceded by a representative node:
```
%density_lower_bound name
r1 v11 v12 ... v1n_1; c11 c12 ... c1m_1;
r2 v21 v22 ... v2n_2; c21 c22 ... c2m_2;
 ... 
rk vk1 vk2 ... vkn_k; ck1 ck2 ... ckm_k
```
Here the `vi` and `ci` should be nodes of the topology, i.e. vectors `(x1, ..., xd; r)`.

This command accepts a lot of optional arguments.
First, `solver = s` specifies the LP solver. The available solvers are:
* `CBC`, the [precompiled cbc solver of PuLP 3](https://coin-or.github.io/pulp/technical/solvers.html#pulp.apis.PULP_CBC_CMD) using the simplex method; this is the default;
* `GLPK`, the [GNU Linear Programming Kit](https://www.gnu.org/software/glpk/) solver using the simplex method;
* `HiGHS_ipx`, the [HiGHS solver](https://highs.dev/) using the interior point method;
* `HiGHS_simplex`, the HiGHS solver using the simplex method;
* `SCIP`, the [SCIP optimization suite](https://www.scipopt.org/) using whichever default solver one has installed for it; and
* `SoPlex_exact`, the [SoPlex solver](https://soplex.zib.de/) using exact rational arithmetic.

The solvers need to be installed separately of Griddy. In particular, SoPlex needs to be compiled with GMP support (see [instructions](https://soplex.zib.de/doc/html/EXACT.php)) and visible in PATH. Any solver supported by [PuLP](https://coin-or.github.io/pulp/index.html) can be added by modifying the `SOLVER_DICTS` parameter in `src/griddy/density_linear_program.py`.
* `symmetries = [a1 a2 ... an]` specifies that the rules should by invariant under the given affine automorphisms. They must generate a finite group.
* `radius = r` uses an additional radius to determine the validity of local patterns.
* `@show_rules` displays the computed discharging rules at the end of the computation.
* `load_rules = f` loads the discharging rules from `f.output` instead of computing them. This is useful for resuming a killed simplification process, possibly with different parameters.
* `save_rules = f` saves the computed rules into the file `f.output`. This also happens after each round of simplification.
* `refine = n` iteratively refines the discharging rules by extending the neighborhoods of `n` rules by a single node at a time. Each time the lower bound improves, it is checked for exactness by searching for a periodic configuration with the same density. If one is found, the process stops.
* `known_lb = q1` and `known_ub = q2` state that the rational numbers `q1` and `q2` are known lower and upper bounds for the minimum density, respectively. This allows `refine` to skip some unnecessary computations.
* `forb_radius = r` sets the radius for computing forbidden patterns for auxiliary SFTs with `refine`. The default is 0, but we recommend a positive value, such as 3 or 4.
* `extra_threads = n` sets the number of additional threads used for `refine` computations. The default is 0.
* `extension_order = x` determines in which order new nodes are added to neighborhoods of rules with `refine`. The default is `topology`, a breadth-first order based on the edges of the SFT's topology. Other options are `env_topology` (breadth-first order of the environment's topology), `[topology e]` (breadth-first order of the topology of saved environment `e`), and `hypercube` (order of cells by max-norm).
* `opt_conf = name` saves the optimum-density configuration found by the `refine` process into the variable `name`.
* `@simplify` attempts to iteratively simplify the rules, decreasing their number and neighborhood size. For each existing rule, a set of new rules with smaller neighborhoods is added, after which we attempt to remove as many of the original rules as possible.
* `simp_mode = mode` sets the simplification mode. `minimize` is the default: we set up a linear program that tries to minimize the contribution of the original rules. `recompute` will instead remove the original rules and check if the same lower bound can be reached without them. If `recompute` fails, we switch to `minimize` and try again.
* `max_split = n` specifies the maximum number of rules to split during each round of simplification. The default is no limit. If the LP solver fails during simplification, consider setting this to a finite value to decrease the number of variables; the tradeoff is that the number of iterations will increase.
* `max_split_simp = n` and `max_split_trim = n` specify separate values for simplification and trimming steps.
* `num_split = n` specifies the maximum number of pieces each rule is split into during simplification. The default is no limit. If the LP solver fails during simplification, consider setting this to a finite value to decrease the number of variables; the tradeoff is that the number of iterations will increase and the simplification may not be optimal.
* `@minimize_all`, when used with `simp_mode = minimize`, attempts to minimize the sum of _all_ rules instead of just the original ones. This may speed up the computations.
* `@trim_rules` attempts to decrease the number of rules after each simplification round. This is more relevant with `simp_mode = minimize`.
* `@trim_final_rules` attempts to only trim the number of rules after simplification.
* `trim_mode = mode` sets the trim mode, with the same options as in `simp_mode`.
* `@rationalize` attempts to convert the final rules into rational numbers and verifies the result, eliminating floating-point inaccuracies.
* `@rationalize_intermediates` attempts to rationalize at each step of simplification.
* `forbid_excess = name` produces the SFT in which the computed rules produce no excess charge in any node, and saves it to the variable `name`. This SFT is empty if and only if the computed bound is tight. This option should only be used with `@rationalize` due to floating-point inaccuracies.
* `@check_intermediates` checks the validity of the rules after each round of simplification.
* `save_constr = f` saves the initial constraints into the file `f.output`.
* `load_constr = f` loads the initial constraints from `f.output`. This is useful for experimenting with the simplification options.
* `@verbose` prints additional information along the computation.
* `print_freq = n` controls the frequency of printing info if `@verbose` is used.
* `expect = x`, used for internal testing.

Note that this command has a very large number of options. Some of them can make the computations much more time- and memory-efficient (even transform an infeasible problem into a feasible one), while others have the opposite effect, and it is difficult to predict which one will happen. A positive `radius` is always recommended when feasible (expect if one knows it would make no difference), as is `@verbose` and a set of symmetries. For difficult problems we tentatively recommend the following options:

1. To compute an inexact floating-point bound, use `solver=HiGHS_ipx`.
2. To compute an exact rational bound, use `solver=SoPlex_exact`. If SoPlex is not available, use `solver=HiGHS_ipx` and `@rationalize`. If rationalization fails, just try again and/or add `solver=HiGHS_simplex`. Use `save_constr=FILENAME` on the first run and `load_constr=FILENAME` on subsequent runs to avoid recomputing the constraints.
3. To compute an exact rational bound and a simplified rule, use `solver=SoPlex_exact @simplify @trim_rules @minimize_all max_split=150 save_constr=FILENAME1 save_rules=FILENAME2`. If SoPlex is not available, replace it with `solver=HiGHS_ipx @rationalize_intermediates`. To restart a killed computation, add `load_constr=FILENAME1 load_rules=FILENAME2`. If the HiGHS solver is not available, you can try `@add_singletons` instead.
4. With `refine = n`, the process can be started _ex nihilo_, with each rule having an empty neighborhood. Computation processes iteratively towards finding the optimum density or exhausting available memory, whichever happens first.

***

```
%entropy_upper_bound name s1 s2 ... sd
```
computes an upper bound for the topological entropy of SFT `name` by counting locally valid patterns of shape **s1 × s2 × ... × sd**.

This command accepts the following optional arguments:
* `radius = r` uses an additional radius to determine the validity of local patterns.
* `method = deduce` (the default) calls the SAT solver to directly enumerate patterns, while `method = recursive` recursively splits the pattern and counts the two halves separately. The latter is currently slower.

***

```
%entropy_lower_bound name p1 p2 ... pd; s1 s2 ... sd
```
computes a lower bound for the topological entropy of the SFT `name` by enumerating patterns of shape **p1·s1 × p2·s2 × ... × pd·sd** that have a **p1 × p2 × ... × pd**-periodic border.

***

```
%find_periodic_conf name sft_name v1 v2 ... v(d-1)
```
attempts to find a configuration in the SFT `sft_name` that is `vi`-periodic for each `i` and save it to the variable `name`.
If no such configuration exists, a message stating this is printed and the variable is untouched; given unlimited memory, this command always terminates.
The number of period vectors should be one less than the dimension, and they should be linearly independent.
The SFT should have its forbidden patterns computed.

This command accepts the following optional arguments:
* `@verbose` prints additional information along the computation.
* `print_freq = n` sets the frequency of printing said additional information.
* `threads = n` uses `n` parallel processes (the default is one).
* `chunk_size = n` sets the amount of data sent between processes at a time (the default is 200).
* `expect = x` is used for internal tests.

***

```
%find_automatic_conf name sft_name
```
attempts to find an automatic configuration (a generalization of automatic sequences) in the SFT `sft_name` and save it to the variable `name`.
This is done by iteratively constructing the lexicographically minimal configuration of the SFT and simultaneously learning its automatic structure using either a modification of Gold's DFA synthesis algorithm or Angluin's L\* algorithm.
The SFT should be one-sided for each axis.
The command easily gets stuck when the SFT has long-range dependencies (the process that constructs the minimal configuration keeps backtracking because of an earlier bad choice).

This command accepts the following optional arguments:
* `mode = gold` uses Gold's algorithm, while `mode = angluin` uses Angluin's algorithm. Gold's algorithm is the default and seems to work better in practice.
* `arity = [a1 .. ad]` specifies that the configuration should be automatic for the base **ai** for each axis **i**. The default is 2 for each axis.
* `extra_rad = r` specifies the additional radius that the algorithm should use in finding the configuration. Increasing this radius might prevent the algorithm from getting stuck.
* `buffer_rad = r` specifies the number of extra rows the algorithms should construct in the pattern before feeding its contents to the DFA inference algorithm.
* `backtrack_depth = d` specifies the maximum depth to which Gold's algorithm should backtrack; the default is 0, and increasing it beyond 1 makes the algorithm very slow.
* `max_lookahead = m` specifies a maximum for the lookahead used to construct the pattern from which the algorithms learn. If this is not set and the SFT is even moderately complex, you may run out of memory. A conservative choice is 40.
* `@verbose` prints status messages during the search.
* `print_freq = n` prints a status message after every **n** rounds of searching (with `@verbose`).

## Visualization

Griddy includes a visualization tool for locally valid patterns in SFTs.
It uses the Pygame library.
The arrow keys can be used to pan the pattern, **a** and **z** zoom, and **s** and **x** change the size of the nodes.
The left mouse button is used to set the symbol of a node, which in turn is specified by the number keys: **1** and **2** for the first two symbols of the alphabet, **9** for unused, and **0** for unknown.
The spacebar causes Griddy to attempt to fix some symbols for the unknown nodes that result in a locally valid pattern.

***

```
%tiler name
```
starts the visualizer on the given SFT or one-dimensional sofic shift `name` in a new window.
Execution of the script resumes when the user closes the window.

This command accepts the following optional arguments:
* `x_size=a` and `y_size=b` specify the size of the grid. The default is 10-by-10.
* `@x_periodic` and `@y_periodic` specify that the grid should wrap around in the x- or y-direction.
* `node_offsets = {n1:[x1 y1] ... nk:[xk yk]}` speficies the offsets of the nodes. The coordinates should be rational and between 0 and 1. You must specify the offsets of *every* node if you provide this argument (for structured nodes, use the dot notation and list all bottom level nodes). The built-in topologies specify their own default offsets.
* `gridmoves = [[x1 y1] [x2 y2]]` specifies vectors corresponding to the x- and y-axes of the topology.
* `pictures = {n1:[f11 ... fip_i] ... nk:[fk1 ... fkp_k]}` specifies image files to be used in place of the names of the alphabet symbols (given per node).
* `topology = env_name` sets the topology that is used to draw the edges. By default, the topology of the shift space `name` is used. If specified, `env_name` should have been previously saved with `%save_environment`.
* `initial = name` initially fills the grid with the contents of the configuration `name`.
* `hidden = [n1 n2 ... nk]` hides the nodes `ni` from view. These nodes will be deleted behind the scenes when their cells become empty, and reinserted in unknown state when other nodes are added to the cell. (This can be used to remove some clutter, or to investigate sofic projections.)

## Assorted

```
%tile_box name side
```
attempts to tile a **side^d**-shaped box with periodic boundary conditions.

***

```
%keep_tiling name
```
attempts to tile **side^d**-shaped boxes with periodic boundary conditions for successively larger values of **side**.

This command accepts the following optional arguments:
* `min = side` starts tiling from a box of shape `side^d`.
* `@verbose` prints additional information along the computation.