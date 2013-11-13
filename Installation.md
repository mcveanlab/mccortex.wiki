To download and compile:

    git clone https://github.com/noporpoise/ninja-cortex
    cd ninja-cortex
    make

This generates an executable `ctx31` in `ninja-cortex/bin/`.  Running `make` for the first time requires internet access to fetch some dependencies.  First compilation can take some time. 

The command `ctx31` handles kmer sizes 3-31. To compile for larger values of `k` (kmer-size), e.g. ctx63 to handle 33-63:

    make MAXK=63

Valid MAXK values are 31+32n where n is >= 0.

Updating
--------

To get the latest version, run in the ninja-cortex directory:

    git pull origin master
    cd libs && make update && cd .. && make

