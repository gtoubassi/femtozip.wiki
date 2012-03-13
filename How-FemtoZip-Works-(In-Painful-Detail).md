The following uses an example to walk through the entire FemtoZip process (building a model, compressing, and decompressing).  References will be made to the underlying C++ code.  Before reading you should complete the [[Quick Hands on Tutorial|Tutorial]], and read through [[How FemtoZip works]].  The driver code references below can be found in the `exampleCPlusPlus` function with fztests.cpp.

## Building a Model

In our example we seek to efficiently compress urls.  First we need to build a suitable model based a sample set of urls (our training documents).  In reality you would use a large number of urls (100's or 1000's), but for our example we will train on only three urls:

    http://espn.com
    http://www.google.com
    http://www.stanford.edu

Internally, the C++ library is presented with these documents via the `DocumentList` abstraction. The DocumentList class is a simple container abstraction that represents a collection of byte buffers. There are currently 2 interesting subclasses of DocumentList:  `CStringDocumentList` (an array of null terminated C strings held in memory), and `FileDocumentList` (an array of file paths whose contents are read on demand).  The following code builds a model for these three sample documents (see exampleCPlusPlus() in fztests.cpp):

    CStringDocumentList docs("http://espn.com",
                             "http://www.google.com",
                             "http://www.stanford.edu", NULL);

    CompressionModel *model = new FemtoZipCompressionModel();

    model->build(docs);

`model->build(docs)` does two things:

1. Builds a well chosen dictionary of common substrings seen in the sample documents

2. Builds a Huffman coding (really a set of codings) that are suitable for encoding the documents after they have undergone substring extraction.

### Building the Dictionary of Common Substrings


### Building the Huffman coding




## Compressing a document


## Decompressing a document
