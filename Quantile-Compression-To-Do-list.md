* Add command line tool (e.g. for brew/apt-get/yum).
* Improve decompression speed by using `usize` for `BitReader` instead of `u8`.
* Create benchmark datasets derived from real-world data for
  * columnar data compression,
  * noisy time series compression (stock prices), and
  * smooth time series compression.