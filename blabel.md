## Overview

**blabel** is a software package for labelling blank nodes in RDF graphs in a canonical manner. The package will label blank nodes in a manner that preserves isomorphism and should be efficient for most real-world graphs. Options are provided to label blank nodes as blank nodes, or alternatively as IRIs, in the latter case effectively Skolemising them. 

Uses of the package include (but are not limited to):

1. Skolemising blank nodes in an RDF graph such that the Skolems correspond for isomorphic RDF graphs.
2. Computing a canonical hash/signature for an RDF graph.
3. Detecting isomorphic RDF graphs from a large set of graphs without requiring pairwise comparison.

## Paper

More details about the algorithm used are available from the following paper:

Aidan Hogan. "[Skolemising Blank Nodes while Preserving Isomorphism](http://aidanhogan.com/docs/skolems_blank_nodes_www.pdf)". In the Proceedings of the 24th International World Wide Web Conference (WWW), Florence, Italy, May 18–22, 2015.

The paper also provides details of performance experiments which show that it should be efficient in practice.

## Use

In the `cl.uchile.dcc.skolem.cli` package, a main method is included to skolemise an RDF graph. Help can be found by calling the method without arguments or by entering `-h` as an argument.

The package accepts RDF in N-triples format from disk (`-i [filename]`) or from standard in (`-i std`). 

The labelled RDF graph will be written to a file (`-o [filename]`) or to standard out (`-o std`) as N-Triples. Input and output formats can be GZipped (`-igz` and/or `-ogz` respectively). 

The labelling relies on a hashing function where a selection of such can be chosen from (`-s 0|1|2|3|4`, where 0 is `MD5`, 1 is `MURMUR3_128`, 2 is `SHA1`, 3 is `SHA256`, and 4 is `SHA512`). 

One can also chose to output blank nodes (`-b`) or IRIs (default) to replace the input blank nodes, as well as a prefix to prepend to the label (e.g., a well-known IRI prefix; `-p [prefix]`). The onus is on the user to make sure that the prefix is properly escaped as a blank node/IRI to ensure valid output.

There are two other options that are a little more complex to explain and relate to how the labels are scoped. An RDF graph can contain multiple blank node partitions with a partition for each connected set of blank nodes. By default, blank nodes are labelled uniquely for the input graph. But one can also choose to label uniquely per partition (`-upp`). Also, multiple isomorphic blank node partitions may exist in an RDF graph; by default these are distinguished, but one can choose to have these removed from the input (`-ddp`).

With respect to these last two options, consider the following RDF graph:

    _:a <p> _:b .
    _:b <p> _:c .
    _:c <p> _:a .
    _:x <p> _:y .  
    _:y <p> _:z .
    _:z <p> _:x .
    <u> <p> <v> .

