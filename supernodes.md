Pull out [[supernodes|supernode]] from a cortex graph (or several of them mushed together).

    usage: ctx31 supernodes [options] <in.ctx> [<in2.ctx> ...]
      Print supernodes with k-1 bases of overlap.
    
      Options:  --memory <M> Memory to use (e.g. 2GB)
                --out <out>  specify output [default: STDOUT]
                --graphviz   print in graphviz format
                --point      with --graphviz, print contigs as points

Plot a graph (small graphs only!) using [graphviz](http://www.graphviz.org):

    ctx31 supernodes --graphviz graph.ctx | dot -Tpdf > graph.pdf
