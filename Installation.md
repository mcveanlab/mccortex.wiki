To download and compile:

    git clone https://github.com/mcveanlab/mccortex
    cd mccortex
    make

This generates an executable `ctx31` in `mccortex/bin/`.  Running `make` for the first time requires internet access to fetch some dependencies.  First compilation can take some time. 

The command `ctx31` handles kmer sizes 3-31. To compile for larger values of `k` (kmer-size), e.g. ctx63 to handle 33-63:

    make MAXK=63

Valid MAXK values are 31+32n where n is >= 0. As a short hand to compile at multiple kmer values, you can run the script:

    ./scripts/multik-build.sh

Updating
--------

To get the latest version, run in the ninja-cortex directory:

    git pull origin master
    cd libs && make && cd .. && make

