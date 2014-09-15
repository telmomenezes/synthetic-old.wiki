All the commands accepted by `synt`.

## compare

Compares two networks.

``` bash
$ synt compare -inet <network1> -inet2 <network2>
```

Optional parameters: `-undir`, `-bins`

## const

Check if generator weight is constant (random network generator)..

``` bash
$ synt const -prg <generator>
```

Optional parameters: `-undir`, `-sr`, `-nodes`, `-edges`


## convert

Converts network to a simple format.

``` bash
$ synt convert -inet <in_network> -onet <out_network>
```

Optional parameters: `-undir`

## detailfit

Computes fitness and detailed metrics for a set of generators.

``` bash
$ synt detailfit -inet <network> -dir <dir> -out <csv_file>
```

Optional parameters: `-undir`, `-sr`, `-bins`, `-runs`, `-mean`

## dists

Computes matrix of behavioral distances between a set of generators.

``` bash
$ synt dists -inet <network> -dir <dir> -out <csv_file>
```

Optional parameters: `-undir`, `-sr`

## evo

Evolve network generator.

``` bash
$ synt evo -inet <network> -odir <dir>
```

Optional parameters: `-undir`, `-gens`, `-sr`, `-bins`, `-tolerance`

## fit

Computes mean fitness for several runs of a generator.

``` bash
$ synt fit -inet <network> -prg <generator>
```

Optional parameters: `-undir`, `-sr`, `-bins`, `-runs`

## gen

Generates network.

``` bash
$ synt gen -prg <generator> -onet <network>
```

Optional parameters: `-undir`, `-nodes`, `-edges`, `-sr`

## netstats

Prints basic information about a network.

``` bash
$ synt netstats -inet <network>
```

Optional parameters: `-undir`

## prune

Simplify generator program.

``` bash
$ synt prune -inet <network> -prg <in_generator> -oprg <out_generator>
```

Optional parameters: `-undir`, `-sr`

## randgen

Create a random generator program.

``` bash
$ synt randgen -oprg <out_generator>
```

Optional parameters: `-undir`

## random

Generate random network with same number of nodes and edges as the reference network.

``` bash
$ synt random -inet <network> -odir <dir>
```

Optional parameters: `-undir`, `-bins`, `-runs`

## run

Run generator and produce detailed output files.

``` bash
$ synt run -prg <generator> -inet <network> -odir <dir>
```

Optional parameters: `-undir`, `-sr`, `-bins`, `-runs`

## Commons parameters

`-undir` The network is undirected.

`-gens <n>` Number of stable generations before search stops (default is 1000)

`-sr <n>` Sample ratio (default is 0.0006)

`-bins <n>` Distribution bins (default is 100)

`-tolerance <n>` Accepted fitness loss for shorter program (default is 0.1)

`-runs <n>` Number of runs per program (default is 30)

`-mean` Compute mean

`-nodes <n>` Number of nodes (default is 1000)

`-edges <n>` Number or edges (default is 10000)