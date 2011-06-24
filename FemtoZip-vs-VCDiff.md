# FemtoZip vs VCDiff

FemtoZip is in many ways spiritually similar to vcdiff (http://code.google.com/p/open-vcdiff/).  In both cases the goal is to achieve improved compression ratios via a precomputed shared dictionary which is used by both the compressor and decompressor.  Some differences:

* vcdiff is designed to work well with very large dictionaries (100's of kb or more) while FemtoZip has a maximum dictionary size of 64k.

* Because it is optimized for large dictionaries, the vcdiff compressor only recognizes large repetitions in the document.  For example by default the vcdiff compressor will discard matches less than 32 bytes (meaning repetitions in the content of less than 32 bytes are not compressed).  FemtoZip compresses matches of 4 bytes or more which is closer to gzip's behavior (which is 3 bytes).

* For the above reason vcdiff is intended to be used in conjunction with gzip, not as a replacement.  FemtoZip is intended as a replacement for gzip.

* The vcdiff dictionary is just a dictionary of substrings while the FemtoZip dictionary is both substrings and a huffman coding tree, which means with FemtoZip you get an optimally computed huffman coding tree but it is stored in the dictionary out of band vs adding to the file size of the compressed document (as is the case in gzip).  With vcdiff+gzip you will either use no huffman coding, default (and almost certainly suboptimal) huffman coding tree, or a tailored huffman tree which has to be stored in the compressed document.  You also pay the cpu cost for gzip to attempt to encode using a custom computed huffman tree vs the default huffman tree to decide which is better.

* vcdiff does not include a way to compute a dictionary based on sample data, while FemtoZip does.  In fact FemtoZip can be used to compute vcdiff dictionaries of any size (even above the 64k limit of the FemtoZip compressor) for use in other applications like [[SDCH compression|SDCH]].



