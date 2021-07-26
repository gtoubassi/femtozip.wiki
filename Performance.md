# Performance

Note as of 7/2021, if you are optimizing for performance you may consider [Zstd](https://github.com/facebook/) as it is optimized for speed, and supports [dictionary compression](https://github.com/facebook/zstd#dictionary-compression-how-to).  It does not appear to be as effective at dictionary compression of small payloads as FemtoZip (see [Tutorial](https://github.com/gtoubassi/femtozip/wiki/Tutorial#5-compare-to-zstds-dictionary-based-compression)).

As of 4/5/2011, performance of femtozip vs gzip/deflate and gzip/deflate+dictionary:

<table>
  <tr>
    <th>Algorithm</th>
    <th>Compression time (millis)</th>
    <th>Decompression time (millis)</th>
    <th>Compression ratio</th>
  </tr>
  <tr>
    <th>FemtoZip</th>
    <td>439</td>
    <td>57</td>
    <td>31.58%</td>
  </tr>
  <tr>
    <th>FemtoZip Level 3 (faster)</th>
    <td>240</td>
    <td>75</td>
    <td>32.92%</td>
  </tr>
  <tr>
    <th>FemtoZip No Dict*</th>
    <td>189</td>
    <td>116</td>
    <td>94.65%</td>
  </tr>
  <tr>
    <th>GZip</th>
    <td>340</td>
    <td>98</td>
    <td>92.92%</td>
  </tr>
  <tr>
    <th>GZip+Dict</th>
    <td>2998</td>
    <td>382</td>
    <td>53.08%</td>
  </tr>
  <tr>
    <th>Pure Java FemtoZip</th>
    <td>812</td>
    <td>263</td>
    <td>31.38%</td>
  </tr>
  <tr>
    <th>JNI FemtoZip</th>
    <td>659</td>
    <td>232</td>
    <td>31.58%</td>
  </tr>
</table>

* FemtoZip No Dict is simply femtozip with no dictionary, which although in practice should not occur, gives an idea how the core algorithm performs when compared with vanilla gzip (comparing FZ with GZ+Dict isn't great apples and apples because GZip+Dict has such poor performance on the compression side</td>


## Conclusions

* FemtoZip is faster on decompression.  This is attributed to the fact that windowing complexity is eliminated, and more importantly the fact that a huffman tree does not have to be computed on the fly (in fact gzip computes huffman trees 2 ways: custom and default, in order to compare storage tradeoffs since the cost of a custom tree impacts compression rate).
* Default FemtoZip is faster than GZip+Dict on compression, but slower than GZip.  The existance of a dictionary slows down compression because more matches need to be pursued.  This is to be expected but gives an idea of practical compression performance vs vanilla GZip.  FemtoZip No Dict shows what the core compression algorithm does without a dictionary for a more apples/apples comparison.  In this case FZ is faster.
* FemtoZip with a compressionLevel of 3 trades off very little compression ratio but outperforms GZip.
* The Java JNI interface needs a serious hosedown.  Right now lots of data copies are happening in between.  The performance should be much closer to raw FemtoZip then to pure Java.

## Methodology

Assuming your femtozip source clone is in ~/femtozip:

    % cd ~/femtozip/scripts
    % rm -rf data
    % ./perfGenData data
    % ./perfBuildModels data
    % ./perfRun data
    % rm -rf data
