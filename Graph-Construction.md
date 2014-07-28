    usage: ctx31 build [options] <out.ctx>
      Build a cortex graph.  
    
      Options:
        -m <mem>               Memory to use (e.g. 100G or 12M)
        -k <kmer>              Kmer size
        --asyncio <N>          Number of input threads
        --threads <N>          Number of processing threads
        --sample <name>        Sample name (required before any seq args)
        --seq <in.fa|fq|sam>   Load sequence data
        --seq2 <in1> <in2>     Load paired end sequence data
        --fq_threshold <qual>  Filter quality scores [default: 0 (off)]
        --fq_offset <offset>   FASTQ ASCII offset    [default: 0 (auto-detect)]
        --cut_hp <len>         Breaks reads at homopolymers >= <len> [default: off]
        --remove_pcr           Remove (or keep) PCR duplicate reads [default: keep]
        --keep_pcr             Don't do PCR duplicate removal
        --load_graph <in.ctx>  Load samples from a graph file (.ctx)
    
PCR duplicate removal works by ignoring read pairs (PE-only) if both reads start at the same k-mer as any previous read. Carried out per sample, not per file.

`--sample <name>` is required before sequence input can be loaded. Consecutive sequence options are loaded into the same colour.

`--load_graph` argument can have colours specifed e.g. in.ctx:0,6-8 will load samples 0,6,7,8.  Graphs are loaded into new colours.

Example:

       ctx31 build -k 31 -m 60G --fq_threshold 5 --cut_hp 8 \
                   --sample bob --seq bob.bam \
                   --sample dylan --remove_pcr --seq dylan.sam \
                                  --keep_pcr --fq_offset 33 \
                                  --seq2 dylan.1.fq.gz dylan.2.fq.gz \
                   bob.dylan.k31.ctx

See `ctx31 join` to combine .ctx files