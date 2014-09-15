# Tutorial

To get started with synthetic, we will show you how to create a network using a known generator and then re-discovering the generator from that network. Of course, you can apply synthetic directly to a real network you wish to analyse, in which case you would skip the initial steps.

## Defining a generator

A generator is a simple program in a Lisp-like language. We will define a simple preferential attachment generator, where the probability of connection between two vertices is proportional to the in-degree of the target. Variables in the synthetic generator language are identified by a `$` sign. The in-degree of the target is given by `$targInDeg`.

Using your favourite editor, simply create a text file called "pa.gen". To this text file, add the follwoing single line:

`$targInDeg`

## Generating a network

You can now use the `gen` command to generate a network according to the rules specified in the previous generator.

`$ synt gen -prg pa.gen -onet pa.net`


