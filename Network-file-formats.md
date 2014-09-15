Synthetic currently supports 3 network formats: simple, GML and MITAB25. Your input network must be generated or converted to one of these formats for synthetic to be able to read it. Synthetic uses the file extension to determine the network format:

* **simple:** `.txt, .edges, .snap`
* **GML:** `.gml`
* **MITAB25:** `.mitab`

## Simple

The simple format in a nutshell:

* Text file
* Each line represents and edge
* An edge is defined by the identifiers for the origin and target nodes, separated by a tab character
* Node identifiers are simply character strings. They could be numbers of labels.

Synthetic commands always use the simple format for output networks.

## GML

http://en.wikipedia.org/wiki/Graph_Modelling_Language

# MITAB25

https://code.google.com/p/psimi/wiki/PsimiTabFormat

Next: [Generator language](Generator language)