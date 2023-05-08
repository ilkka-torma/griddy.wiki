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
The edges of the topology are specified by a set of _representative edges_ of the form **(0, ..., 0, ri) → (x1, ..., xd, rj)**.
This will induce an edge **(y1, ..., yd, ri) → (y1+x1, ..., yd+xd, rj)** in the topology for all integer vectors **(y1, ..., yd)**.
The representative edges can be given labels, which are copied to the respective edges of the topology.

One also needs to specify the _alphabet_, which is a finite set of colors.
Diddy objects are classes of colorings of the nodes of the topology, or transformations of such colorings.

### `%alphabet`

```
%alphabet a1 a2 ... an
```
specifies the alphabet.
Each color can be an integer or a string of alphanumeric characters and underscores.

### `%set_weights`

```
%set_weights a1 w1; a2 w2; ... an wn
```
specifies the weight of each symbol of the alphabet.
The weights can be arbitrary rational numbers.
If each symbol is an integer, its default weight is itself.

The weights are used only by the density-related commands.

### `%dim`

```
%dim d
```
specifies the dimension, which must be a positive integer.

### `%nodes`

```
%nodes r1 r2 ... rk
```
specifies the set of representative nodes.
Each node can be an integer or a string of alphanumeric characters and underscores.

### `%topology`

```
%topology e1; e2; ... em
```
specifies the representative edges of the topology.
Each edge `ei` is specified as
```
label : (0, ..., 0, ri) (x1, ..., xd, rj)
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

### `%sft`

```
%sft name formula
```
defines an SFT with the given name that contains all colorings that satisfy the given first order formula.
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

### `%compute_forbidden_patterns`

```
%compute_forbidden_patterns name radius
```
computes a set of forbidden patterns for the SFT `name` and stores them for later use.
The number `radius` specifies the size of the domain where we look for the patterns; it should be large enough to contain every variable of the FO formula of the SFT.
Choosing a large radius increases the time and memory usage, but may result in a smaller set of forbidden patterns.

### `%wang`

```
%wang name 