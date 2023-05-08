A Diddy script file consists of a series of _commands_.
Each command is prefixed by the symbol `%`.
In general, whitespace is not significant except for separating tokens, so commands can span multiple lines.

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