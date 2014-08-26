In the simplest of terms: a run of kmers in the de Bruijn graph.

> *Supernode definition*: A maximal run of de Bruijn nodes (kmers) where all nodes must have in-degree and out-degree exactly 1, with the exception of in-degree of the first node and out-degree of the last node (they may have any number). Additionally, a supernode must not visit a kmer more than once.

When a supernode is a cycle, it always starts at the lowest kmer.

You can pull supernodes out of a graph with the `ctx31 supernodes` command. 
