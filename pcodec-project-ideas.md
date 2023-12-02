* Evaluate memory usage in benchmarks
* Hack a Parquet that uses pco for comparison
* There are sometimes small patterns in the bins, and we don't take advantage of them. Could we add in the tiniest, littlest bit of LZ compression on top of the bins to improve compression ratio?
  * idea 0: add more ANS tokens that correspond to something like "use the bin from N nums ago" (possibly with run length)
  * idea 1: actually pass the tokens through a custom lightweight LZ codec
  * idea 2: just run length encoding
  * We might never need/want this; I'm not sure it's worth the extra complexity
* The current compression levels only cover a very narrow range of the runtime/compressed size tradeoff;
  * We could make low levels use some clever tricks to skip the full sort.
  * Could we get even better compression for higher levels, spending more compression time (but not more decompression time)?
* Remove some unsafe and panicky code paths. Probably(?) no memory errors or unexpected panics are reachable right now, but we're using them in more places than we should.