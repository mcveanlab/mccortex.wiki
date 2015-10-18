Kmer size (`k`) is the only parameter of a [[de Bruijn graph]]. It specifies the number of bases stored in each node.

`CGGATGGTGA` with `k=9`:

    CGGATGGTG -> GGATGGTGA

`CGGATGGTGA` with `k=5`:

    CGGAT -> GGATG -> GATGG -> ATGGT -> TGGTG -> GGTGA

Choosing optimal kmer size must take in to account:
* read length
* depth
* error rate
* genome complexity

Higher kmer sizes make it easier to resolve repeats but harder to distinguish sequencing error.

Kmer size affects the [[kmer coverage]].