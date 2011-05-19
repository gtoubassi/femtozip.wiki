# Building SDCH Dictionaries

A FemtoZip model consists of a dictionary of common substrings, as well as Huffman trees used for symbol encoding.  The dictionary is suitable for use in [[SDCH|http://en.wikipedia.org/wiki/Shared_Dictionary_Compression_Over_HTTP]].  fzip can be used to compute an SDCH dictionary from sample web pages using the --dictonly command line option.

### Prerequisites

Before building an SDCH dictionary, [[build and install fzip|How to Build]].  Also [[install vcdiff|http://code.google.com/p/open-vcdiff]].

### 1. Get sample data

You will need several sample HTTP responses to build a representative dictionary.  Collect these responses as discrete files into a directory with no other files.  In this example we will build an SDCH dictionary for google search results pages based on a few sample pages (in practice you would want to use many more pages that are a representative sample of pages served by your site).

**NOTE:** For a string to be included in the sdch dictionary, it must occur in at least 2 separate http responses.  Strings will be selected for inclusion in the dictionary based partly on how many documents they occur in, so to generate an optimal dictionary you should use sample data that mirrors the actual traffic patterns of your site.  For example if your site has 3 kinds of pages (e.g. "/feed.php" is 50% of page views, "/profile.php" is 30% of page views, and "/photo.php" is 20%), you should include samples in the same proportion (e.g. 5 feed pages, 3 profile pages, 2 photo pages, or multiples thereof).  And again, because strings must occur in at least 2 http responses to be included, make sure to include at least 2 of any kind of page.


    mkdir -p /tmp/sdch-data/train
    curl -s -A 'Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10_6_7; en-US) AppleWebKit/534.16 (KHTML, like Gecko) Chrome/10.0.648.204 Safari/534.16' 'http://www.google.com/search?aq=0&sourceid=chrome&ie=UTF-8&q=san+francisco+giants' > /tmp/sdch-data/train/san-francisco-giants.html
    curl -s -A 'Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10_6_7; en-US) AppleWebKit/534.16 (KHTML, like Gecko) Chrome/10.0.648.204 Safari/534.16' 'http://www.google.com/search?aq=0&sourceid=chrome&ie=UTF-8&q=einstein' > /tmp/sdch-data/train/einstein.html
    curl -s -A 'Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10_6_7; en-US) AppleWebKit/534.16 (KHTML, like Gecko) Chrome/10.0.648.204 Safari/534.16' 'http://www.google.com/search?aq=0&sourceid=chrome&ie=UTF-8&q=entropic+gravity' > /tmp/sdch-data/train/entropic-gravity.html

We'll also want a few sample pages that are not used in training to confirm compression results vs raw gzip:

    mkdir /tmp/sdch-data/test
    curl -s -A 'Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10_6_7; en-US) AppleWebKit/534.16 (KHTML, like Gecko) Chrome/10.0.648.204 Safari/534.16' 'http://www.google.com/search?aq=0&sourceid=chrome&ie=UTF-8&q=earthquake' > /tmp/sdch-data/test/earthquake.html
    curl -s -A 'Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10_6_7; en-US) AppleWebKit/534.16 (KHTML, like Gecko) Chrome/10.0.648.204 Safari/534.16' 'http://www.google.com/search?aq=0&sourceid=chrome&ie=UTF-8&q=modernist+cuisine' > /tmp/sdch-data/test/modernist-cuisine.html
    curl -s -A 'Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10_6_7; en-US) AppleWebKit/534.16 (KHTML, like Gecko) Chrome/10.0.648.204 Safari/534.16' 'http://www.google.com/search?aq=0&sourceid=chrome&ie=UTF-8&q=roosevelt' > /tmp/sdch-data/test/roosevelt.html

### 2. Build the SDCH dictionary

By default, a dictionary is 64k.  To override the size, specify --maxdict parameter to fzip.  In this example we'll build a 128k dictionary.  To create the SDCH dictionary:

    fzip --model /tmp/sdch-data/dict --build --dictonly --maxdict 96000 /tmp/sdch-data/train

fzip may run for several minutes.

### 3. Test the dictionary

    vcdiff encode -dictionary /tmp/sdch-data/dict  < /tmp/sdch-data/test/roosevelt.html | gzip | wc -c

Confirm the file is decoded properly (if on Linux, use md5sum):

    vcdiff encode -dictionary /tmp/sdch-data/dict  < /tmp/sdch-data/test/roosevelt.html | gzip | gunzip -c | vcdiff decode -dictionary /tmp/sdch-data/dict | md5
    md5 /tmp/sdch-data/test/roosevelt.html

Compare compression rate to gzip:

    gzip < /tmp/sdch-data/test/roosevelt.html | wc -c
  