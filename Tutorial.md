# Tutorial

The following walks through generating sample data, building a model, and compressing/decompressing in comparison to gzip.  It is assumed that FemtoZip has been installed and the initial build was done in ~/femtozip (this is do the fzdatagen tool can be run, which is not installed into /usr/local/bin).  For more on building FemtoZip, see [[How to Build]].

### 1. Generate Sample Data

First we use fzdatagen to generate sample data.  fzdatagen generates example json serialized user records, with field values such as first name and last name following a English language character distribution statistics.  First run the tool and make sure it is generating data:

    % ~/femtozip/cpp/fzdatagen/src/fzdatagen --num 5
    {"first":"i ftaparrh","last":"hereecseherota","email":"patnsdaatlcih @cktret.com","gender":"m","bday":"1994-6-24"}
    {"first":"lbrdtar","last":"srroaori tsrg","email":"htch lnnh  @gmail.com","gender":"f","bday":"2000-7-19"}
    {"first":"oobn hebigm","last":"teedrcnt","email":"mthaarkduagli@nr r  ebr.edu","gender":"f","bday":"1980-6-21"}
    {"first":"ectlaoorntj","last":"idotnntmo","email":"nre ika@yahoo.com","gender":"m","bday":"1963-5-11"}
    {"first":"siooil","last":"eei erdl","email":"ett mat gee@emmihios rce.edu","gender":"f","bday":"1976-8-9"}

You can see the form of the data.  Each document is very similar to each other, with very little internal repetition/similarity.  This is ideal data for FemtoZip.  Imagine our luck!  Lets generate 1000 documents to sample for purposes of building a model, and then another 1000 that we will use for benchmarking vs gzip.  Note we don't want to generate a model using the same documents that we benchmark as that make result in unrealistic compression rates vs the common case.

    % mkdir -p /tmp/data/train
    % mkdir -p /tmp/data/benchmark
    % ~/femtozip/cpp/fzdatagen/src/fzdatagen --num 1000 /tmp/data/train
    % ~/femtozip/cpp/fzdatagen/src/fzdatagen --num 1000 /tmp/data/benchmark

The last argument causes fzdatagen to output each record in its own file within the specified directory.  Check out the data:

    % ls /tmp/data/train | head -5 
    1
    10
    100
    1000
    101
    % grep first /tmp/data/train/* | head -5
    /tmp/data/train/1:{"first":"i ftaparrh","last":"hereecseherota","email":"patnsdaatlcih @cktret.com","gender":"m","bday":"1994-6-24"}
    /tmp/data/train/10:{"first":"eehnenmaudefee","last":"r ola rorot","email":"suhteoi tt etd@yahoo.com","gender":"m","bday":"1968-5-18"}
    /tmp/data/train/100:{"first":"lr aehsna","last":"efthof trp","email":"hnhdianelse@hotmail.com","gender":"m","bday":"1991-1-5"}
    /tmp/data/train/1000:{"first":"poohitahcaie","last":" lteeirggi","email":"dpduoe@gmail.com","gender":"f","bday":"1988-2-23"}
    /tmp/data/train/101:{"first":"iudnherrtt","last":"fse slne","email":"roeddiotahri@a nrslkdssis.com","gender":"m","bday":"1962-6-8"}



