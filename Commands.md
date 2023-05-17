A Diddy script file consists of a series of _commands_.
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

All Diddy objects live on top of an infinite directed multigraph called the _topology_.
To specify the nodes of the topology, one gives a _dimension_ **d ≥ 1**, a finite set **R = {r1, ..., rk}** of _representative nodes_.
The nodes of the topology are **d+1**-tuples whose first **d** items are integers and the last one is from **R**.
For a fixed integer vector **(v1, ..., vd)**, the set of all nodes of the form **(v1, ..., vd, r)** for **r ∈ R** is called a _cell_.

The edges of the topology are specified by a set of _representative edges_ of the form **(0, ..., 0, ri) → (x1, ..., xd, rj)**.
This will induce an edge **(y1, ..., yd, ri) → (y1+x1, ..., yd+xd, rj)** in the topology for all integer vectors **(y1, ..., yd)**.
The representative edges can be given labels, which are copied to the respective edges of the topology.

One also needs to specify the _alphabet_, which is a finite set of colors.
Diddy objects are classes of colorings of the nodes of the topology, or transformations of such colorings.

***

```
%alphabet a1 a2 ... an
```
specifies the alphabet.
Each color can be an integer or a string of alphanumeric characters and underscores.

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

***

```
%nodes r1 r2 ... rk
```
specifies the set of representative nodes.
Each node can be an integer or a string of alphanumeric characters and underscores.

***

```
%topology e1; e2; ... em
```
specifies the representative edges of the topology.
Each edge `ei` is specified as
```
label (0, ..., 0, ri) (x1, ..., xd, rj)
```
where `label` is an alphanumeric label, the `xi` are integers, and `ri` and `rj` are representative nodes.

The topology (and the dimension and set of representative nodes) can also be specified by
```
%topology keyword
```
where `keyword` is one of:
* `grid`, `square` or `squaregrid` for the two-dimensional square grid with representative node `0` and edge labels `up`, `dn`, `lt` and `rt`;
* `king` or `kinggrid` for the two-dimensional king grid with representative node `0` and edge labels `E`, `NE`, `N`, `NW`, `W`, `SW`, `S` and `SE`;
* `triangle` or `trianglegrid` for the two-dimensional triangular grid with representative node `0` and edge labels `E`, `NE`, `N`, `W`, `SW` and `S`; and
* `hex` or `hexgrid` for the two-dimensional hexagonal grid with representative nodes `0` and `1` and edge labels `up`, `dn`, `lt`, `rt`.

## Defining objects

Diddy supports the definition of _subshifts of finite type_ (SFTs) and _cellular automata_ (CA) on full shifts.

***

```
%sft name formula
```
defines an SFT with the given name that contains all colorings that satisfy the given [first order formula](../First-order-formulas).
The formula must begin with an unrestricted universal quantifier.

```
%sft name p1; p2; ... pn
```
defines an SFT with the given name defined by forbidding the local patterns `pi`.
The SFT is the set of colorings in which none of the patterns `pi` occur anywhere (translated by any integer vector).
Each pattern is given as a whitespace-delimited list of specifications of the form
```
(x1, ..., xd, r) : aj
```
which defines that the pattern contains symbol `a` at node `(x1, ..., xd, r)`.
A first order formula for the SFT is also automatically deduced.

This command accepts the following optional arguments:
* `onesided = [d1 ... dk]` sets the given dimensions as _one-sided_. This means that the set of cells is **M1 × M2 × ... × Md**, where each **Mi** is the natural numbers **N** if **i** is one of the listed dimensions, and the integers **Z** if not.

***

```
%compute_forbidden_patterns name radius
```
computes a set of forbidden patterns for the SFT `name` and stores them for later use.
The number `radius` specifies the size of the domain where we look for the patterns; it should be large enough to contain every variable of the FO formula of the SFT.
Choosing a large radius increases the time and memory usage, but may result in a smaller set of forbidden patterns.

***

```
%CA name t1; t2; ... tn
```
specifies a cellular automaton with a given name on the full shift as a list of transitions.
Each transition `ti` has the form
```
r a formula
```
where `r` is a representative node, `a` is a symbol of the alphabet, and `formula` is a [first order formula](../First-order-formulas) specifying the condition for the node `r` to assume the symbol `a` on the next time step.
It should begin with an unrestricted universal quantifier.
For each node, all but one symbol should be given a formula.
It is the user's responsibility to make sure that the transitions do not overlap.

***

```
%compose_CA name ca1 ca2 ... can
```
defines a cellular automaton with the given name as a composition of other cellular automata.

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

## Basic properties of objects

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

## Comparing objects

```
%equal name1 name2
```
checks whether the given SFTs or cellular automata are equal.
On SFTs, this is a partial operation that is not guaranteed to terminate.

This command accepts the following optional arguments:
* `method = M` specifies the class of configurations used to separate SFTs. The default is `periodic`, but `recognizable` (eventually periodic in each cardinal direction) is also supported.
* `expect = x` is used in internal tests to verify the correct return value.

***

```
%contain name1 name2
```
checks whether one SFT contains another, and displays a separating periodic configuration if it does not.
This is a partial operation that is not guaranteed to terminate.

This command accepts the same optional arguments as `%equal`.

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
%compute_CA_ball radius outfile ca1 ca2 ... can
```
computes all compositions of length at most `radius` of the given list of cellular automata, and checks which of them are equal.
It displays the number of distinct compositions of each length, and writes the equality relations into `outfile`.

## Analysis of dynamical properties

```
%minimum_density name p1 p2 ... p(d-1)
```
computes the minimum density of the SFT `name` restricted to configurations that are `pi`-periodic for each `i`, and displays a minimum-density configuration as well.
The SFT should have forbidden patterns.
The given period vectors should span a **(d-1)**-dimensional subspace of **R^d**.

This command accepts the following optional arguments:
* `threads = k` runs the computation on `k` threads.
* `chunk_size = c` specifies the number of data items sent to/from the threads at a time.
* `mode = M` uses computation mode `M`. The supported modes are `Q` (uses **O(n^2)** space), `S` (uses **O(n^(3/2))** space), and `L` (uses **O(n)** space, but does not display the configuration). The **n** here is the size of an intermediate finite automaton, which is somewhat difficult to predict.
* `@verbose` prints additional information along the computation.
* `print_freq_pop = n` and `print_freq_cyc = n` control the frequency of printing info if `@verbose` is used.
* `expect = x`, used for internal testing.

***

```
%density_lower_bound name v1 v2 ... vn; c1 c2 ... cm
```
computes a lower bound for the density of a configuration in the SFT `name`.
It performs an automated discharging argument, in which charge is transferred along the vectors `vi` based on the contents of the neighborhood `{c1, c2, ..., cm}`.
The `vi` should be vectors of **Z^d** and the `ci` should be nodes of the topology.

This command accepts the following optional arguments:
* `@show_rules` displays the computed discharging rules at the end of the computation.
* `radius = r` uses an additional radius to determine the validity of local patterns.
* `@verbose` prints additional information along the computation.
* `print_freq = n` controls the frequency of printing info if `@verbose` is used.
* `expect = x`, used for internal testing.

***

```
%entropy_upper_bound name s1 s2 ... sd
```
computes an upper bound for the topological entropy of SFT `name` by counting locally valid patterns of shape **s1 × s2 × ... × sd**.

This command accepts the following optional arguments:
* `radius = r` uses an additional radius to determine the validity of local patterns.

***

```
%entropy_lower_bound name p1 p2 ... pd; s1 s2 ... sd
```
computes a lower bound for the topological entropy of the SFT `name` by gluing patterns of shape **p1·s1 × p2·s2 × ... × pd·sd** into a periodic configuration of periods **p1 × p2 × ... × pd**.

## Visualization

Diddy includes a visualization tool for locally valid patterns in SFTs.
It uses the Pygame library.
The arrow keys can be used to pan the pattern, **a** and **z** zoom, and **s** and **x** change the size of the nodes.
The left mouse button is used to set the symbol of a node, which in turn is specified by the number keys: **1** and **2** for the first two symbols of the alphabet, **9** for unused, and **0** for unknown.
The spacebar causes Diddy to attempt to fix some symbols for the unknown nodes that result in a locally valid pattern.

***

```
%tiler name
```
starts the visualizer in a new window.
Execution of the script resumes when the user closes the window.

***

```
%tile_box name side
```
attempts to tile a **side^d**-shaped box with periodic boundary conditions.

***

```
%keep_tiling name
```
attempts to tile **side^d**-shaped boxes with periodic boundary conditions for successively larger values of **side**.