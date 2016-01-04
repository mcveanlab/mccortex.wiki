The Kmer-key of a kmer is the lexically lowest value of a kmer and its reverse complement. For odd values of _k_, no kmer can match its reverse complement. McCortex only stores kmer-keys in the hash table. 

e.g. kmer-key: `AACGG`, reverse complement of kmer-key: `TTGCC`
