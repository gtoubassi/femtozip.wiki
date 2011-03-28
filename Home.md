# FemtoZip

FemtoZip is a compression library in the spirit of DEFLATE (gzip) which is designed to compress very small documents (10's to 1000's of bytes) that follow a pattern.  It achieves this by building a model based on sampling representative documents, and then later uses that model for compression/decompression of other documents.  For illustrative purposes, two use cases where femtozip would outperform gzip:

	1. php or json serialized objects stored in memcached
	2. URLs stored in a free text search index such as lucene

* [[How to Build]]
* [[Quick Hands on Tutorial|Tutorial]]
* [[API Doc|API]]
* [[How FemtoZip works]]
* [[Performance]]
* [[Valgrind How To|Valgrind]]
* [[Todo]]




