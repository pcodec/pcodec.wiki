* Use the `num_traits` crate to simplify some of `Number`, `Latent`, `Float`.
* Reduce binary size, informed by `cargo bloat --release -p pco_cli --filter 'pco'`
* There are probably ways to improve the LZ77-ish delta lookback algorithm
* Reduce auto delta compression time, specifically when it tries Lookback delta on a subsample
* Add debug logging for the interesting choices made during compression and decompression
* Create better media formats (wrapping pco) for audio, image, maybe video. Maybe add a 2D delta encoding to Pco; the grid size would need to be provided by the user. Alternatively, keep 2D delta encoding in the wrapping crate.
* Improve unoptimized bin selection by choosing bins with approximately equal `bin_n * offset_bits` instead of approximately equal `bin_n`