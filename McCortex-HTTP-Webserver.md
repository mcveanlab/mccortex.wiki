Python script `scripts/mccortex-server.py` starts a webserver which answers queries with JSON:

    usage: python mccortex-server.py <port> [mccortex args]

The script starts up McCortex and loads the graph and link files, which are stored in memory. It then starts listening on the given port for HTTP connections. Starting the server:

    ./scripts/mccortex-server.py 2306 -m 80G --coverages --edges -p NA12878.ctp.gz NA12878.ctx

You can then query the server about a kmer:

    curl localhost:2306/CAGTGGCCA

Response:

    { "key": "CAGTGGCCA", "colours": [15], "left": "T", "right": "T", "edges": "88", "links": [{"forward": false, "juncs": "A", "colours": [1]}] }

Or you can query the server for a random kmer:

     curl localhost:2306/random

Response:

    { "key": "CATCAGTGG", "colours": [1], "left": "GT", "right": "C", "edges": "c2", "links": [] }

## Response fields:
- `key` (string): the kmer key of the requested kmer
- `colours` (list): a list of coverage in each colour
- `left` (string): bases that prepend to the left of the kmer key to give another kmer in the graph
- `right` (string): bases that append to the right of the kmer key to give another kmer in the graph
- `edges` (string): two characters (per sample of edges if `--edges` given) in hexadecimal coding
- `links` (list): a list of links:
  * `forward` (boolean): if this link leaves to the right of the kmer
  * `juncs` (string): sequence of junction choices made by the link
  * `colours` (list): a list of link coverages in each colour

### Hexadecimal edge coding
Bases `{A,C,G,T}` are represented as `{1,2,4,8}` respectively. One character for the edges to the left, another for the edges to the right. Example: kmer `CAGTGGCCA` with edges `c3` (=> `0b 1100 0011`) means `{G,T}` to the left, `{A,C}` to the right:

    [G]CAGTGGCC __               __ AGTGGCCA[A]
                  \_ CAGTGGCCA _/
    [T]CAGTGGCC __/             \__ AGTGGCCA[T]

## Server options:
* `-C,--coverages`: if set then kmer/link coverages are counts, otherwise they are 0/1 values. Storing coverages requires more memory.
* `-E,--edges`: if set then `edges` is a list of edges in each sample, two characters per colour. Otherwise all sample edges are merged into colour 0. Storing sample rather than population edges increases memory.
* `-m,--memory <mem>`: how much memory for the server to use
* `-p,--paths <in.ctp.gz>`: links file to load

## Motivation
The idea is that the webserver can be used to aid visualisation, haplotyping and other third party applications of de Bruijn graphs and McCortex. Loading a human sample can take ~20 minutes, so loading up a server and being able to get instant answers to kmer queries is useful. 

