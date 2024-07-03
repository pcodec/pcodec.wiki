* Evaluate memory usage in benchmarks
* There are sometimes small patterns in the bins, and we don't take advantage of them. Could we add in the tiniest, littlest bit of LZ compression on top of the bins to improve compression ratio?
  * idea 0: add more ANS tokens that correspond to something like "use the bin from N nums ago" (possibly with run length)
  * idea 1: actually pass the tokens through a lightweight LZ codec
  * idea 2: just run length encoding
  * We might never need/want this; I'm not sure it's worth the extra complexity
* Use the `num_traits` crate to simplify some of `NumberLike`, `Latent`, `FloatLike`.
* Write paper
* Replace some `set_len` usages with safer code
* Make sure we use avx2, bmi1, bmi2 when available (and don't when they're not)