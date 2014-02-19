In the simplest of terms: a run of kmers in the de Bruijn graph.

> *Supernode definition*: A maximal run of kmers where all kmers must have in-degree and out-degree exactly 1, with the exception of in-degree of the first kmer and out-degree of the last kmer (they may have any number). Additionally, a supernode must not visit a kmer more than once.

You can pull supernodes out of a graph with the [[supernodes]] command. 
