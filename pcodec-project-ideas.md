* Evaluate memory usage in benchmarks
* Create real-world benchmark datasets
* Hack a Parquet that uses pco for comparison
* There are sometimes small patterns in the bins, and we don't take advantage of them. Could we add in the tiniest, littlest bit of LZ compression on top of the bins to improve compression ratio?
  * idea 0: add more ANS tokens that correspond to something like "use the bin from N nums ago" (possibly with run length)
  * idea 1: actually pass the tokens through a custom lightweight LZ codec
  * We might never need/want this; I'm not sure it's worth the extra complexity
* Make a better unoptimized bin selection algorithm