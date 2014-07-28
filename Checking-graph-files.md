    usage: ctx31 check [options] <graph.ctx>
      Load a graph into memory along with any path files to check they are valid.
    
      Options:
       -m <mem>       Memory to use
       -n <kmers>     Number of hash table entries (e.g. 1G ~ 1 billion)
       -p <in.ctp>    Load paths
       --noedgecheck  Don't check kmer edges

Mostly used for debugging file corruption and bugs.
