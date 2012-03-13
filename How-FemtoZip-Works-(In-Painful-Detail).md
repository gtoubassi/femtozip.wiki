The following uses an example to walk through the entire FemtoZip process (building a model, compressing, and decompressing).  References will be made to the underlying C++ code.  Before reading you should complete the [[Quick Hands on Tutorial|Tutorial]], and read through [[How FemtoZip works]].

## Building a Model

In our example we seek to efficiently compress urls.  First we need to build a suitable model based a sample set of urls (our training documents).  In reality you would use a large number of urls (100's or 1000's), but for our example we will train on only three urls:

    http://espn.com
    http://www.google.com
    http://www.stanford.edu

Internally, the C++ library is presented with these documents via the ''DocumentList'' abstraction. The DocumentList class is a There are currently 2 interesting subclasses of DocumentList:  CStringDocumentList





## Compressing a document


## Decompressing a document
