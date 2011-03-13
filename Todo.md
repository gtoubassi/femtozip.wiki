* Thread safety.  Both of these are problems
  * OffsetNibbleHuffmanCompressionModel.encoder
  * OffsetNibbleHuffmanModel.state
* Java JNI interface to native
* Performance
  * PrefixHash dynamic memory is killing us on compression vs gzip (see Instruments.app)
  * stream overhead in BitInput/Output is notable.  No need for streams since outer layers assume buffer/length.
