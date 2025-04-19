* Use the `num_traits` crate to simplify some of `Number`, `Latent`, `Float`.
* Replace some `set_len` usages with safer code
* Reduce binary size, informed by `cargo bloat --release -p pco_cli --filter 'pco'`
* There are probably ways to improve the LZ77-ish delta lookback algorithm
* Set up online python documentation generation
* Reduce auto delta compression time, specifically when it tries Lookback delta on a subsample
* Add debug logging for the interesting choices made during compression and decompression
* Replace "scratch" memory buffers with a memory arena+allocator
* Create a better image format (wrapping pco). Maybe add a 2D delta encoding to Pco; the grid size would need to be provided by the user. Alternatively, keep 2D delta encoding in the wrapping crate.