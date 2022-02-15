* Add decompressor iterator or minibatch API.
* Add command line tool (e.g. for brew/apt-get/yum).
* Improve compression and decompression speed by using `usize` for `BitReader` and `BitWriter` instead of `u8`.
* Create benchmark datasets derived from real-world data for
  * columnar data compression,
  * noisy time series compression (stock prices), and
  * smooth time series compression.