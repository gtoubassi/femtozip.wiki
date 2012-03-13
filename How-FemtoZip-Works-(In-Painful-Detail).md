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

The dictionary is built within `CompressionModel::buildDictionaryIfUnspecified` (CompressionModel is the base class of FemtoZipCompressionModel).  It in turn relies on `DictionaryOptimizer`.  DictionaryOptimizer takes all of the sample documents and concatenates them into a single buffer (in this case: "http://espn.comhttp://www.google.comhttp://www.stanford.edu"), and then generates a suffix array and longest common prefix table (lcp).  You can read more about these data structures [here](http://www.cs.dartmouth.edu/~doug/sarray/).  In short, for a string "S" of length N, the suffix array "SA" is an integer array of length N in which each entry SA[i] is interpreted as a substring of S starting at SA[i].  SA is sorted alphabetically.  The lcp is also an integer array of length N such that lcp[i] represents the number of leading characters SA[i] has with SA[i-1].  For our example data, the full suffix array, lcp, and associated string:

     i  SA   lcp
     0  59   0   
     1  11   0   .comhttp://www.google.comhttp://www.stanford.edu
     2  32  15   .comhttp://www.stanford.edu
     3  55   1   .edu
     4  25   1   .google.comhttp://www.stanford.edu
     5  46   1   .stanford.edu
     6   5   0   //espn.comhttp://www.google.comhttp://www.stanford.edu
     7  20   2   //www.google.comhttp://www.stanford.edu
     8  41   6   //www.stanford.edu
     9   6   1   /espn.comhttp://www.google.comhttp://www.stanford.edu
    10  21   1   /www.google.comhttp://www.stanford.edu
    11  42   5   /www.stanford.edu
    12   4   0   ://espn.comhttp://www.google.comhttp://www.stanford.edu
    13  19   3   ://www.google.comhttp://www.stanford.edu
    14  40   7   ://www.stanford.edu
    15  49   0   anford.edu
    16  12   0   comhttp://www.google.comhttp://www.stanford.edu
    17  33  14   comhttp://www.stanford.edu
    18  54   0   d.edu
    19  57   1   du
    20  31   0   e.comhttp://www.stanford.edu
    21  56   1   edu
    22   7   1   espn.comhttp://www.google.comhttp://www.stanford.edu
    23  51   0   ford.edu
    24  29   0   gle.comhttp://www.stanford.edu
    25  26   1   google.comhttp://www.stanford.edu
    26   0   0   http://espn.comhttp://www.google.comhttp://www.stanford.edu
    27  15   7   http://www.google.comhttp://www.stanford.edu
    28  36  11   http://www.stanford.edu
    29  30   0   le.comhttp://www.stanford.edu
    30  14   0   mhttp://www.google.comhttp://www.stanford.edu
    31  35  12   mhttp://www.stanford.edu
    32  10   0   n.comhttp://www.google.comhttp://www.stanford.edu
    33  50   1   nford.edu
    34  28   0   ogle.comhttp://www.stanford.edu
    35  13   1   omhttp://www.google.comhttp://www.stanford.edu
    36  34  13   omhttp://www.stanford.edu
    37  27   1   oogle.comhttp://www.stanford.edu
    38  52   1   ord.edu
    39   3   0   p://espn.comhttp://www.google.comhttp://www.stanford.edu
    40  18   4   p://www.google.comhttp://www.stanford.edu
    41  39   8   p://www.stanford.edu
    42   9   1   pn.comhttp://www.google.comhttp://www.stanford.edu
    43  53   0   rd.edu
    44   8   0   spn.comhttp://www.google.comhttp://www.stanford.edu
    45  47   1   stanford.edu
    46  48   0   tanford.edu
    47   2   1   tp://espn.comhttp://www.google.comhttp://www.stanford.edu
    48  17   5   tp://www.google.comhttp://www.stanford.edu
    49  38   9   tp://www.stanford.edu
    50   1   1   ttp://espn.comhttp://www.google.comhttp://www.stanford.edu
    51  16   6   ttp://www.google.comhttp://www.stanford.edu
    52  37  10   ttp://www.stanford.edu
    53  58   0   u
    54  24   0   w.google.comhttp://www.stanford.edu
    55  45   2   w.stanford.edu
    56  23   1   ww.google.comhttp://www.stanford.edu
    57  44   3   ww.stanford.edu
    58  22   2   www.google.comhttp://www.stanford.edu
    59  43   4   www.stanford.edu



### Building the Huffman coding




## Compressing a document


## Decompressing a document