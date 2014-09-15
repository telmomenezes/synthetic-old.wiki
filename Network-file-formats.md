# Networks file formats

Synthetic currently supports 3 network formats: simple, GML and MITAB25. Your input network must be generated or converted to one of these formats for synthetic to be able to read it. Synthetic uses the file extension to determine the network format:

* **simple:** `.txt, .edges, .snap`
* **GML:** `.gml`
* ** MITAB25:** `.mitab`

## Simple

The simple format in a nutshell:

* Text file
* Each line represents and edge
* An edge is defined by the identifiers for the origin and target nodes, separated by a tab character
* Node identifiers are simply character strings. They could be numbers of labels.

## GML

http://en.wikipedia.org/wiki/Graph_Modelling_Language