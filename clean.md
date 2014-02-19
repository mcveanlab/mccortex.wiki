    usage: ctx31 clean [options] <in.ctx> [in2.ctx ...]
     Clean a cortex graph. Joins graphs first, if multiple inputs given
     Clips tips before doing supernode thresholding (when doing both [default]).
    
     Options:
      --memory <mem>         Memory to use
      --nkmers <hash-size>   Kmers in the hash table (e.g. 1G ~ 1 billion)
      --ncols <colour>       Number of samples in memory at once (speedup)
      --tips <L>             Clip tips shorter than <L> kmers
      --supernodes           Remove low coverage supernode. Additional options:
        --kdepth <C>         kmer depth: (depth*(R-Kmersize+1)/R); R = read length
        --threshold <T>      Cleaning threshold, remove supnodes where [coverage < T]
     Output:
      --out <out.ctx>        Save output graph file
      --covgs <out.csv>      Dump covg distribution before cleaning to a CSV file
      --len-before <out.csv> Write supernode length before cleaning
      --len-after <out.csv>  Write supernode length before cleaning
    
     Default: --tips 2*kmer_size --supernodes

Plot a [[supernode]] coverage histogram using R + ggplot2:

     R --vanilla --file=<CORTEX_PATH>/scripts/plot-covg-hist.R --args covg.csv covg.pdf

Plot a supernode length histogram:

    R --vanilla --file=<CORTEX_PATH>/scripts/plot-length-hist.R --args len.after.csv len.after.pdf

