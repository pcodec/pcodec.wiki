* Evaluate memory usage in benchmarks
* Use the `num_traits` crate to simplify some of `NumberLike`, `Latent`, `FloatLike`.
* Write paper
* Replace some `set_len` usages with safer code
* Add JVM (JNI?) bindings
* Make features for subsets of functionality (compress, decompress, half)
* Reduce binary size, informed by `cargo bloat --release -p pco_cli --filter 'pco'`
* There are probably ways to improve the LZ delta compression algorithm
* Set up online python documentation generation