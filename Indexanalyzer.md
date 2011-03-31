# IndexAnalyzer

As part of the pure java implementation of FemtoZip, IndexAnalyzer is a tool that is used to benchmark FemtoZip's effectiveness compressing a specific Lucene Search Index.  The following assumes you have already [[build FemtoZip|How to Build]], and that you have an index located at ~/myindex.

### Prerequisites

1. You have already [[built FemtoZip|How to Build]].
2. You have a lucene index, for example at ~/myindex
3. You know how many documents are in the index.  We will assume 100,000, and pick 10% of that (10000) to build our model against.

### 1. Build a model of your index
    % cd java/femtozip
    % java -classpath bin:lib/lucene-core-2.4.1.jar org.toubassi.femtozip.lucene.IndexAnalyzer --buildmodel --modelpath ~/index.fzm --numsamples 10000 ~/myindex

This will create a FemtoZip compression model for each stored field in the index.  10000 documents are sampled for purposes of model building, and the resulting models are stored in the newly created ~/index.fzm/ (specified by --modelpath).

### 2. Benchmark it




