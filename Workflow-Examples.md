## Graph Construction
Construct graphs for three samples (using 70GB ram):

    ctx31 build -m 70G -k 31 --sample NA12878 --seq input.fq.gz NA12878.ctx
    ctx31 build -m 70G -k 31 --sample Mickey --seq2 reads.1.fq.gz reads.2.fq.gz Mickey.ctx
    ctx31 build -m 70G -k 31 --sample Minnie --seq data.bam Minnie.ctx

Construct graph for the reference (hg19)

    ctx31 build -m 70G -k 31 --sample hg19 --seq hg19.fa.gz hg19.ctx

## Merging Graphs

Merge multiple graphs together. Graphs are kept as separate colours unless the --flatten option is used. To combine three graphs into refAndSamples.ctx:

    ctx31 join refAndSamples.ctx NA12878.ctx Mickey.ctx Minnie.ctx

## Error Cleaning
There are two options here depending on sequence coverage.

A) 'Clean' graphs to remove sequencing error (per sample, for high coverage samples)

    ctx31 clean NA12878.clean.ctx NA12878.ctx
    ctx31 clean Mickey.clean.ctx Mickey.ctx
    ctx31 clean Minnie.clean.ctx Minnie.ctx

...then merge graphs into file `refAndSamples.ctx`. Uses 80GB ram:

    ctx31 join -m 80G refAndSamples.clean.ctx hg19.ctx NA12878.clean.ctx Mickey.clean.ctx Minnie.clean.ctx

B) Alternatively merge uncleaned samples then clean on the population (multiple low depth samples). Uses 80GB ram:

    ctx31 join -m 80G refAndSamples.ctx hg19.ctx NA12878.clean.ctx Mickey.clean.ctx Minnie.clean.ctx
    ctx31 clean refAndSamples.clean refAndSamples.ctx

Now we have cortex graphs of the reference and our samples with sequencing error removed.

## Read Threading

Thread reads through the graph to assist in assembly, generating file `refAndSamples.ctp`:

    ctx31 thread -m 80G \
                 --col 0 --seq hg19.fa \
                 --col 1 --seq2 NA12878.1.fq NA12878.2.fq \
                 --col 2 --seq Mickey.bam \
                 --col 3 --seq Minnie.sam \
                 refAndSamples.ctp refAndSamples.ctx

## Merge Path Files

Similar to the `join` command, `pjoin` merges path files.

    ctx31 pjoin refAndNA12878.ctp ref.ctp NA12878.ctp

## Calling Variants

    ctx31 call -p refAndSamples.ctp refAndSamples.ctx denovo.bubbles.gz

Uses the graph and paths (`refAndSamples.ctx`, `refAndSamples.ctp`) to call variants that are saved to the file `denovo.bubbles.gz`

    ctx31 unique denovo.bubbles.gz denovo

Creates files `denovo.vcf` and `denovo.5pflank.fa`.  We then map the putative variant flanks. We can do this with [[stampy|http://www.well.ox.ac.uk/project-stampy]]:

    stampy.py -G hg19 hg19.fa  # create hg19.stidx
    stampy.py -g hg19 -H hg19  # create hg19.sthash
    stampy.py -g hg19 -h hg19 --inputformat=fasta -M denovo.5pflank.fa > denovo.5pflank.sam

or [[BWA|http://bio-bwa.sourceforge.net]]:

    bwa index hg19.fa
    bwa mem hg19.fa denovo.5pflank.fa > denovo.5pflank.sam

Then we align the alleles to the reference and generate a VCF

    ctx31 place denovo.vcf denovo.sam hg19.fa > denovo.placed.vcf

This generates a VCF of sites. Genotyping variants is not yet implemented.

## Pulling out contigs

Pull out contigs from an individual in a population.  Fills in low coverage gaps in sequence from the population if unconfounded.

    ctx31 contigs -p refAndSamples.ctp --colour 1 --ncontigs 1000 --print --out refAndSamples.contigs.fa refAndSamples.ctx

Specify how many contigs you want with `--ncontigs 1000`. De-duplicating contigs and validation is not implemented. 
