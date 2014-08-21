Paths are added to kmers to help resolve areas of low complexity in the graph. This is done using read information and helps us assemble longer contigs when traversing the graph. 

General Rules:
--------------
1. Path information will always occur on a kmer immediately preceding a junction (i.e. in-degree greater than one)
2. Orientation of path (forward (F) or reverse (R)) is w.r.t. 'kmer key' (the lexically lower of a kmer and its reverse complement)
3. If a path starts at kmer A and ends at kmer B, there exists a path on kmer B that goes from B to A
